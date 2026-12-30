# Third-Party Notices and Attribution

This package (`postcard`) is an independent, clean-room implementation of the **Postcard Wire
Format**, **COBS (Consistent Overhead Byte Stuffing)** framing and streaming accumulator,
**CRC32 (IEEE ISO-HDLC & Castagnoli)** framing envelopes, **Postcard Schema** (v3 & v2 key
hashing), and **DynamicValue** schema-driven serialization/deserialization written in pure Blood
`v0.0.26` (`caps: []`, zero `unsafe`, zero I/O, zero external dependencies, compatible with native
LLVM targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`).

## Upstream Reference Studied

### `jamesmunns/postcard`
- **Repository:** <https://github.com/jamesmunns/postcard>
- **Commit studied:** `f5151307eb7af55e294eafbe279cd0d4e3434d0c`
- **Original License:** Dual-licensed under Apache-2.0 OR MIT
- **Original Copyright:**
  - Copyright (c) 2019 Anthony James Munns
  - `jamesmunns/postcard` contributors

Wire-format rules, LEB128/ZigZag varint boundaries, COBS framing and `CobsAccumulator` state
machine semantics, `postcard-schema` v3 (128-bit FNV-1a + fold + `fmix64`) and legacy v2 (64-bit
FNV-1a) key hashing algorithms, `postcard-dyn` limits (`max_depth`, `max_zsts`, `max_input_len`),
and official conformance test vectors were studied from `jamesmunns/postcard` (`postcard`,
`postcard-core`, `postcard-cobs`, `postcard-schema`, `postcard-schema-legacy`, and `postcard-dyn`)
and re-implemented idiomatically in pure Blood.

## Specifications Implemented Clean-Room

- **Postcard Wire Format Specification** — `bool`, `u8`/`i8`, LEB128 varints (`u16`/`u32`/`u64`/`u128`),
  ZigZag-encoded signed varints (`i16`/`i32`/`i64`/`i128`), fixed-width LE/BE `fixint`, little-endian
  IEEE 754 `f32`/`f64`, UTF-8 length-prefixed single-scalar `char`, length-prefixed `str` and `bytes`,
  `Option`, `Unit`, `Tuple`, `Struct`, `Seq`, `Map`, and `varint(u32)`-discriminated `Enum`.
- **COBS (Consistent Overhead Byte Stuffing)** — Cheshire & Baker (1999) framing with `0x00`
  sentinel delimiter, in-place zero-allocation decoding, and chunk-arbitrary `CobsAccumulator`.
- **CRC32 Checksums** — ISO-HDLC / IEEE 802.3 (`0xEDB88320`) and Castagnoli (`0x82F63B78`) with
  4-byte little-endian framing envelopes (raw and COBS-wrapped).
- **Postcard Schema & Key Hashing** — `postcard-schema` v3 (FNV-1a-128 + fold + MurmurHash3
  `fmix64`) and legacy v2 (FNV-1a-64) deterministic schema key computation.
