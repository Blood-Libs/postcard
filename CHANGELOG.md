# Changelog

All notable changes to `postcard` are documented in this file.

## [0.1.0] - 2026-12-30

### Added
- Pure Blood `v0.0.26` implementation (`caps: []`, zero `unsafe`, zero external dependencies,
  freestanding `wasm32-unknown-unknown` compatible) of the Postcard wire format and ecosystem.
- **128-bit integers (`int128.blood`):** 16-byte `Copy` `U128` and two's-complement `I128` with
  arithmetic, total ordering, LE/BE byte conversions, and base-10 `Show`.
- **Varint & ZigZag (`varint.blood`):** exact Postcard LEB128 (`u16` 3B, `u32` 5B, `u64` 10B,
  `u128` 19B) and branchless ZigZag (`i16`/`i32`/`i64`/`i128`) codecs with inline 1-byte fast paths,
  O(1) `varint_len_*`, stack-buffer encoders, and strict final-byte overflow validation.
- **COBS framing (`cobs.blood`):** SWAR/SIMD-assisted zero-scan `cobs_encode` / `cobs_encode_into` /
  `cobs_encode_with_sentinel`, zero-allocation `cobs_decode_in_place` / `cobs_decode_into` /
  `cobs_take_frame_in_place`, `cobs_max_encoding_len` / `cobs_max_frame_len`, and chunk-arbitrary
  `CobsAccumulator` with verified zero heap allocations during `feed_raw`.
- **Zero-copy wire codec (`wire.blood`):** reusable `Serializer`, `@derive(Copy)` zero-allocation
  `Deserializer` cursor, `DecodeLimits` anti-OOM guards, `SizeCounter`, and `fixint` LE/BE helpers.
- **CRC32 & Envelopes (`framing.blood`):** `crc32_ieee` (ISO-HDLC `0xEDB88320`), compile-time
  slicing-by-4 `crc32c` (Castagnoli `0x82F63B78`), `Encode`/`Decode` traits with standard type
  implementations, and full Postcard envelopes (`to_stdvec`, `from_bytes`, `from_bytes_exact`,
  `take_from_bytes`, `*_cobs`, `*_crc32`, `*_crc32c`, `*_cobs_crc32`, plus in-place variants and
  closure helpers).
- **Schema & DynamicValue (`schema.blood`):** complete `SchemaType` and lossless `DynamicValue`,
  schema-driven `encode_with_schema` / `decode_with_schema` / `take_with_schema` with `max_depth`
  and cumulative `max_zsts` protection, and byte-exact `postcard-schema` v3 (`FNV-1a-128 + fold +
  fmix64`) and legacy v2 (`FNV-1a-64`) key hashing.
- **Comprehensive verification suite:** 31 tests porting official vectors from `postcard-core`,
  `postcard`, `postcard-cobs`, `postcard-schema`, and `postcard-dyn`, `@budget(max_heap_allocs: 0)`
  zero-allocation proofs, exhaustive single-bit CRC32 flip checks, and `std.Tape` property/fuzz tests.
