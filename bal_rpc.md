# BAL (EIP-7928) JSON-RPC: per-client feedback

Graded against the canonical `execution-apis` spec (`main`, `b14c23c`):
`eth_getBlockAccessList` (`src/eth/block.yaml:245`), `debug_getRawBlockAccessList`
(`src/debug/getters.yaml:96`), schema `src/schemas/block-access-list.yaml`.

Spec in one line: flat array; per-account `additionalProperties:false` (no extra fields);
fields `index` (uint32 hex string), storage `key`/`value` (hash32, 32-byte padded),
balance/nonce `value` (uint256/uint64 compact), `code` (bytes/hex); `changes` is an array.

Consensus is correct on every client (`keccak256(RLP)==header hash`). All points below are JSON-RPC only.

## Compliance summary
- ethrex, erigon: conform to `eth_getBlockAccessList`. Only gap is the missing `debug_getRawBlockAccessList`.
- nethermind: right field names, wrong structure/types, plus a non-spec field and wrong method names.
- besu: every change field renamed, base64 code, wrapper. Fails the schema.
- reth: `alloy-eip7928` field names differ from spec names; wrong method names.
- geth: neither spec method implemented.

## geth
- Implement `eth_getBlockAccessList` and `debug_getRawBlockAccessList`. The spec defines both; geth exposes only the header hash plus the eth/71 wire.

## besu
- Field names violate the schema (`additionalProperties:false`). Rename to spec:
  `txIndex` to `index`, `postBalance` to `value`, `newValue` to `value`, `newNonce` to `value`, `newCode` to `code`, slot `slot` to `key`.
- `newCode` is base64 (`BlockAccessListResult.java:126`). Spec `bytes` is hex. Emit hex.
- Drop the `{accountChanges:[...]}` wrapper; the spec result is a flat array.
- `index` must be a hex string (uint32), not a JSON number.
- Balance is 32-byte padded; spec `uint256` is a compact quantity.
- Method name `eth_getBlockAccessList` is correct. Add `debug_getRawBlockAccessList`.

## nethermind
- `changes` is a JSON map keyed by index (`StorageChangesByIndexConverter.cs:39`). Spec is an array of `{index,value}`. Change to an array.
- Remove non-spec `codeHash` (`CodeChange.cs:11`); `additionalProperties:false` forbids it.
- Drop the `{accountChanges:[...]}` wrapper; use a flat array.
- Pad storage `key`/`value` to 32 bytes (spec `hash32`); currently compact.
- `index` must be a hex string, not a number.
- Method name: spec is a single `eth_getBlockAccessList(BlockNumberOrTagOrHash)`. Nethermind has `...ByNumber`/`...ByHash`. Add the unified method.
- `debug_getRawBlockAccessList` matches the spec. Good.

## ethrex
- `eth_getBlockAccessList` is spec-compliant (flat array, `index` hex string, `key`/`value` 32-byte, compact balance/nonce, hex code) in `crates/networking/rpc/eth/block_access_list.rs`.
- Add `debug_getRawBlockAccessList` (the only missing piece).

## erigon
- `eth_getBlockAccessList` is spec-compliant (`rpc/jsonrpc/eth_block_access_list.go:31`).
- Add `debug_getRawBlockAccessList`.
- Custom error `4445` for pre-Amsterdam; spec defines only `4444`/`-32001`. Align or document.

## reth
- Field names do not match the spec. reth uses `alloy-eip7928` (`blockAccessIndex`/`postBalance`/`newNonce`/`newCode`/`newValue`/`slot`); spec wants `index`/`value`/`value`/`code`/`value`/`key`. Fix the alloy serde or remap in the RPC layer; current output fails validation under `additionalProperties:false`.
- Method names: spec is `eth_getBlockAccessList` plus `debug_getRawBlockAccessList`. reth has `...ByBlockHash`/`...ByBlockNumber` and `eth_getBlockAccessListRaw` (wrong namespace and name). Rename.
- Pad storage `key`/`value` to 32 bytes (`hash32`); alloy U256 default is compact.
- Recomputes the BAL by replaying the block at call time (`crates/rpc/rpc-eth-api/src/helpers/bal.rs:19`). This adds latency and drift risk; prefer serving the stored BAL.
- Eth71 is not in the default-advertised version set (`ALL_VERSIONS` omits it), so the eth/71 wire BAL exchange (0x12/0x13) will not negotiate. Advertise Eth71 if wire serving is intended.

## Highest-confidence bugs (schema-breaking)
1. besu: base64 `newCode` plus all-renamed fields. Fails `block-access-list.yaml`.
2. nethermind: `changes` as a map plus non-spec `codeHash`. Fails the schema; also compact `hash32`.
3. reth: `blockAccessIndex`/`postBalance` field names plus wrong method names. Fails the schema.
4. geth: neither spec method implemented.
