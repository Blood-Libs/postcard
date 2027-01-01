# `postcard` — Pure Blood Postcard Binary Wire Format

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/postcard/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/postcard/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/postcard@v0.1.0`
> **Docs & Benchmarks:** [blood-libs.github.io/postcard/](https://blood-libs.github.io/postcard/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Web, HTTP & Wire Protocols

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.112 ms | 0.181 ms | **Blood 1.62× faster** |
| WASM32 `Oz` gz | 13.9 KiB | 11.4 KiB | +21% |
| Native ELF / RSS | 168.4 KiB / 1660 KiB | 311.1 KiB / 1912 KiB | -46% ELF |
| LLVM Tests | 31/31 passed (0.92s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Independent, clean-room implementation of the **Postcard binary wire format**, **COBS framing &
streaming accumulator**, **LEB128/ZigZag varints**, **CRC32 (IEEE & Castagnoli) envelopes**,
**zero-copy `Deserializer`**, and **Postcard Schema (`SchemaType` + `DynamicValue` + v3/v2 key
hashing)** in pure Blood `v0.0.26`.

- **Zero capabilities (`caps: []`)** — pure computation, no host I/O or syscalls.
- **Zero `unsafe`**, **zero FFI**, **zero external dependencies** (only `std`).
- **Freestanding `wasm32-unknown-unknown` compatible**, plus native LLVM and the Blood BIR VM.
- **Verified zero-allocation hot paths** (`@budget(max_heap_allocs: 0)` tests covering `Deserializer`,
  stack varint codecs, `cobs_encode_into`, `cobs_decode_in_place`, `CobsAccumulator.feed_raw`,
  `crc32_ieee`, `crc32c`, and `from_bytes_cobs_crc32_in_place`).

## Installation

```sh
blood pkg add github:Blood-Libs/postcard@v0.1.0
```

## Quick Start

### 1. Varints & ZigZag (`varint.blood`)

```blood
// Unsigned LEB128 varint (1-byte inline fast path, stack buffers `[u8; 3/5/10/19]`)
let bytes: Vec<u8> = postcard.encode_u32(300u32) // [0xAC, 0x02]
let (val, consumed) = postcard.decode_u32(bytes.view_of())?

// Signed ZigZag + LEB128 (`0 -> 0, -1 -> 1, 1 -> 2, -64 -> 127`)
let z: u64 = postcard.zigzag_encode_i64(-65i64)
let enc: Vec<u8> = postcard.encode_i64(-65i64) // [0x81, 0x01]
let (signed, _) = postcard.decode_i64(enc.view_of())?

// Full 128-bit support via built-in `U128` / `I128`
let big: Vec<u8> = postcard.encode_u128(postcard.U128.MAX) // 18x 0xFF + 0x03
let (got128, _) = postcard.decode_u128(big.view_of())?
```

### 2. Zero-Copy `Serializer` & `Deserializer` (`wire.blood`)

```blood
let ser: postcard.Serializer = postcard.Serializer.with_capacity(64u64)
ser.write_u16(0xA5C7u16)
ser.write_str("hello")
ser.write_f64(-32.005859375)
ser.write_char(0x1F980u32)? // '🦀'

// `@derive(Copy)` zero-allocation cursor over `[u8]`
let de: postcard.Deserializer = postcard.Deserializer.new(ser.as_bytes())
let id: u16 = de.read_u16()?
let text_utf8: [u8] = de.read_str_bytes()? // zero-copy validated UTF-8 slice (0 allocs)
let temp: f64 = de.read_f64()?
let crab: u32 = de.read_char()?
de.finish()?
```

### 3. Official Postcard Framing Envelopes (`framing.blood` & `cobs.blood`)

```blood
// Raw wire format + multi-message streaming
let raw: Vec<u8> = postcard.to_stdvec((42u32, "ok"))?
let (pair, rem) = postcard.take_from_bytes<(u32, str)>(raw.view_of())?

// COBS + 0x00 sentinel framing
let cobs_frame: Vec<u8> = postcard.to_stdvec_cobs("Hi!")? // [0x05, 0x03, 'H', 'i', '!', 0x00]
let text: str = postcard.from_bytes_cobs<str>(cobs_frame.view_of())?

// CRC32 (IEEE ISO-HDLC or Castagnoli CRC32C) + COBS+CRC32 envelopes
let checked: Vec<u8> = postcard.to_stdvec_crc32(0xCAFE_BABEu32)?
let ok_u32: u32 = postcard.from_bytes_crc32<u32>(checked.view_of())?

let full: Vec<u8> = postcard.to_stdvec_cobs_crc32("telemetry")?
let msg: str = postcard.from_bytes_cobs_crc32<str>(full.view_of())?
```

### 4. Streaming `CobsAccumulator` (Zero Alloc on Feed)

```blood
let acc: postcard.CobsAccumulator = postcard.CobsAccumulator.with_capacity(256u64)
let win: [u8] = incoming_chunk
while win.len() > 0u64 {
    match acc.feed_crc32<u64>(win, .Ieee) {
        .Consumed => break,
        .OverFull { consumed } => win = win[consumed..win.len()],
        .Error { consumed, .. } => win = win[consumed..win.len()],
        .Value { value, consumed } => {
            // process `value`
            win = win[consumed..win.len()]
        },
    }
}
```

### 5. Postcard Schema, `DynamicValue`, and Deterministic Key Hashing (`schema.blood`)

```blood
let ping_schema: postcard.SchemaType = postcard.SchemaType.struct_type("Ping", [
    postcard.SchemaField.new("seq", .U32),
    postcard.SchemaField.new("data", postcard.SchemaType.seq(.U8)),
])

// Byte-for-byte identical to `postcard-schema` v3 (`FNV-1a-128 + fold + fmix64`)
let key: [u8; 8] = postcard.compute_schema_key_v3(
    postcard.SchemaHashOptions.default(),
    [.Str("ping"), .Schema(ping_schema.clone())],
) // [0x94, 0xa1, 0x8b, 0x70, 0xc2, 0xaa, 0x4b, 0x3f]

let val: postcard.DynamicValue = .Struct([
    postcard.DynamicField.new("seq", .U32(7u32)),
    postcard.DynamicField.new("data", .Seq([.U8(1u8), .U8(2u8)])),
])
let encoded: Vec<u8> = postcard.encode_with_schema(ping_schema, val)?
let decoded: postcard.DynamicValue = postcard.decode_with_schema(ping_schema, encoded.view_of())?
```

## Architecture & Module Map

| File | Responsibility |
|---|---|
| `error.blood` | `PostcardError` (`Copy`, `Eq`, `Show`) covering wire, varint, UTF-8, COBS, CRC32, limits, and schema errors |
| `int128.blood` | Pure Blood 16-byte `Copy` `U128` and two's-complement `I128` (arithmetic, ordering, LE/BE bytes, base-10 `Show`) |
| `varint.blood` | Strict LEB128 varints (`u16/32/64/128`), branchless ZigZag (`i16/32/64/128`), O(1) `varint_len_*`, stack buffers, 1-byte fast paths |
| `cobs.blood` | SWAR/SIMD-assisted COBS encoder, zero-alloc `cobs_decode_in_place`, `cobs_take_frame_in_place`, and `CobsAccumulator` |
| `wire.blood` | `Serializer`, `@derive(Copy)` zero-copy `Deserializer`, `DecodeLimits`, `SizeCounter`, and `fixint` LE/BE helpers |
| `framing.blood` | `crc32_ieee`, slicing-by-4 `crc32c`, `Encode`/`Decode` traits + std impls, raw/COBS/CRC32/COBS+CRC32 envelopes, closure helpers |
| `schema.blood` | `SchemaType`, lossless `DynamicValue`, `encode_with_schema` / `decode_with_schema`, `postcard-schema` v3 & legacy v2 key hashing |

## Parity vs Upstream (`jamesmunns/postcard`)

Studied commit: `jamesmunns/postcard` @ `f5151307eb7af55e294eafbe279cd0d4e3434d0c`.

| Upstream Crate / Area | Status | Notes |
|---|---|---|
| `postcard-core` (varint, ZigZag, all wire primitives) | **Full Parity** | Exact max lengths (`3/5/10/19`), final-byte overflow rejection, non-canonical zero-pad acceptance, `f32`/`f64` bit-exact NaNs, strict `bool`/`Option`/`char`/UTF-8 |
| `postcard` (`to_stdvec`, `to_slice`, `from_bytes`, `take_from_bytes`, `fixint`, `Size`) | **Full Parity** | Typed `Encode`/`Decode` traits, `SizeCounter`, `fixint` LE/BE `u16..u128`/`i16..i128`, plus anti-OOM `DecodeLimits` |
| `postcard-cobs` (`encode`, `decode_in_place`, `take_frame`, `CobsAccumulator`) | **Full Parity** | Including `postcard 1.x` trailing empty-block compatibility and `#311` oversized-frame recovery; 0 heap allocs on feed and in-place decode |
| CRC32 framing (`crc32_ieee`, `crc32c`, COBS+CRC32 envelopes) | **Full Parity** | IEEE ISO-HDLC (`0xEDB88320`) + slicing-by-4 Castagnoli (`0x82F63B78`), 4-byte LE trailer, single-bit flip verified |
| `postcard-schema` (v3 key hashing) & `postcard-schema-legacy` (v2 keys) | **Full Parity** | Exact byte-for-byte match against all pinned v3 (`FNV-1a-128 + fold + fmix64`) and legacy v2 (`FNV-1a-64`) vectors |
| `postcard-dyn` (schema-driven dynamic encode/decode + `max_depth`/`max_zsts`) | **Full Parity+** | Lossless `DynamicValue` (supports full 128-bit ints, `OptSome(Unit)` without null coalescing, and arbitrary non-string map keys) |
| `postcard-derive` (proc-macro derive) | Not applicable | Blood uses explicit `Encode`/`Decode` trait impls, `to_stdvec_with` closures, or `SchemaType` descriptors |
| `postcard-schema-table` (interned wire schema table) | Deferred | Planned for a future minor release if wire schema exchange tables are needed |

## Known Limitations

- Blood `v0.0.26` does not include user-defined procedural derive macros for third-party traits, so
  custom structs/enums either implement `Encode`/`Decode` directly, use closure helpers
  (`to_stdvec_with`), or serialize dynamically via `SchemaType` + `DynamicValue`.
- `postcard-schema-table` (compact interned binary schema table exchange format) is not yet
  included in `v0.1.0`.

## Testing & Verification

```sh
blood check
blood test --engine vm
blood lint
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `serde` 1.0.228 using identical fixtures, identical FNV-1a 64-bit output checksums (`18286464359301068309`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 37-postcard Benchmark Workload (Postcard Wire Serialization + COBS Framing + Roundtrip Verification)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.112 ms/call | 0.181 ms/call | **Blood 1.62× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1660 KiB | 1912 KiB | -13% |
| **Native ELF binary** (stripped release) | 168.4 KiB | 311.1 KiB | -46% |
| **Release build time** (cold) | 1.4s | 3.7s | 2.6× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.230 ms/call | 0.248 ms/call | **Blood 1.08× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 49.6 KiB / **17.1 KiB** | 32.6 KiB / 12.9 KiB | +32% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 31.0 KiB / **13.9 KiB** | 25.3 KiB / 11.4 KiB | +21% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=31 executed=31 passed=31 failed=0 skipped=0 refused=0` (0.92s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.62× faster natively** (`0.112 ms` vs `0.181 ms`) and **Blood is 1.08× faster in WASM32** (+21% `Oz` gz), with `0 unsafe`, `caps: []`, -46% native ELF, and -13% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License & Attribution

Licensed under the **Apache License, Version 2.0** ([LICENSE](LICENSE)).
See [NOTICE.md](NOTICE.md) for full attribution to `jamesmunns/postcard` (Anthony James Munns and contributors).
