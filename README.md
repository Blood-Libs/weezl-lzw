# `weezl_lzw` — Pure Blood Variable-Width LZW (GIF & TIFF) Codec

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/weezl-lzw/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/weezl-lzw/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/weezl-lzw@v0.1.0 --name weezl_lzw`
> **Docs & Benchmarks:** [blood-libs.github.io/weezl-lzw/](https://blood-libs.github.io/weezl-lzw/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Compression & Integrity

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 2.648 ms | 4.021 ms | **Blood 1.52× faster** |
| WASM32 `Oz` gz | 8.5 KiB | 15.4 KiB | -45% |
| Native ELF / RSS | 194.6 KiB / 2616 KiB | 339.6 KiB / 3164 KiB | -43% ELF |
| LLVM Tests | 33/33 passed (0.78s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, high-throughput **variable-width LZW** encoder and decoder in pure
**Blood `v0.0.26`** with full semantic parity against
[`image-rs/weezl`](https://github.com/image-rs/weezl) (`weezl 0.2.1`, 253M+
crates.io downloads, `MIT OR Apache-2.0`), supporting both **GIF (LSB-first)**
and **TIFF (MSB-first, standard & early-change)** streams.

## Capabilities & Scope

- **Bit Orders & Code Widths (`types.blood`):**
  - `BitOrder.Lsb` (GIF89a least-significant-bit-first) and `BitOrder.Msb`
    (TIFF 6.0 most-significant-bit-first).
  - Full `min_code_size` range `0..=12` (including standard `2..=8`, degenerate
    `0`/`1`, and `12`-bit non-wrapping edge cases).
  - Standard GIF code-width switching and TIFF early-change switching
    (`with_tiff_size_switch`).
- **High-Throughput Streaming Decoder (`decode.blood`):**
  - Flat `4096`-entry table storing 8-byte-packed `u64` suffix chunks +
    `prevs`/`firsts`/`depths` arrays (allocated once in `Decoder.new`, O(1)
    reset on `CLEAR` and `Decoder.reset`).
  - Branch-free 64-bit LSB/MSB bit refill, 6-code burst decoding, and 8-byte
    `store_u64_le_slice` word reconstruction (`reconstruct_fast` when output slack
    >= 8 bytes, exact `reconstruct_into` otherwise).
  - Handles `CLEAR`, `END` (`EOI`), deferred clear on full 4096-entry tables
    without overwriting base entries, KwKwK (`cScSc`), implicit reset (streams
    missing a leading `CLEAR`), `yield_on_full_buffer` (`libtiff` mode), and
    anti-bomb `max_output` (`decode_with_limit` / `DecodeConfig.with_max_output`).
- **Zero-Allocation Streaming Encoder (`encode.blood`):**
  - Flat `8192`-slot single-`u64` generation-stamped open-addressed hash table
    (`(generation: u32, key: u20, child: u12)`) with 64-bit Fibonacci hashing and
    O(1) dictionary clear on `CLEAR` and `Encoder.reset`.
  - Unrolled first-probe 8-bit fast path, 64-bit bit accumulator with 32-bit
    `store_u32_le/be_slice` fast flush, automatic `CLEAR` emission on table
    saturation, and resumable `InvalidCode` rejection on out-of-range symbols.
- **Proven Zero-Allocation Hot Paths (`@budget(max_heap_allocs: 0)`):**
  - Both `encode_bytes` / `encode_to_slice` and `decode_bytes` / `decode_to_slice`
    (plus `Encoder.reset` and `Decoder.reset`) perform **0 heap allocations**
    across LSB/GIF, MSB/TIFF, `with_tiff_size_switch`, and `yield_on_full_buffer`
    1-byte streaming.

## Installation

Add `weezl_lzw` to your `package.blood`:

```blood
Package {
    name: "my_app"
    src: "."
    deps: [
        Dep { name: "weezl_lzw", git: "https://github.com/Blood-Libs/weezl-lzw", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### One-Shot Encode & Decode (GIF LSB & TIFF Early-Change MSB)

```blood
let raw: [u8] = "Hello, world! LZW compression in pure Blood."

// GIF-style LSB-first (min_code_size = 8)
let gif_lzw: Vec<u8> = weezl_lzw.encode(.Lsb, 8u8, raw)?
let gif_out: Vec<u8> = weezl_lzw.decode(.Lsb, 8u8, gif_lzw.view_of())?

// TIFF-style MSB-first with early-change code-width switch
let tiff_lzw: Vec<u8> = weezl_lzw.encode_tiff(.Msb, 8u8, raw)?
let tiff_out: Vec<u8> = weezl_lzw.decode_tiff(.Msb, 8u8, tiff_lzw.view_of())?
```

### Zero-Allocation Streaming with Reusable `Encoder` & `Decoder`

```blood
let enc: weezl_lzw.Encoder = weezl_lzw.Encoder.new(.Lsb, 8u8)
let dec: weezl_lzw.Decoder = weezl_lzw.Decoder.new(.Lsb, 8u8)
let comp_buf: [u8; 256] = [0u8; 256]
let out_buf: [u8; 256] = [0u8; 256]

let clen: u64 = enc.encode_to_slice("Streaming LZW with zero heap allocs!", mut comp_buf)?
let dlen: u64 = dec.decode_to_slice(comp_buf[0u64..clen], mut out_buf)?

// O(1) reset without reallocating tables
enc.reset()
dec.reset()
```

### Anti-Bomb Bounded Decoding & `libtiff` Yield-on-Full

```blood
let dec: weezl_lzw.Decoder = weezl_lzw.DecodeConfig.with_tiff_size_switch(.Msb, 8u8)
    .with_yield_on_full_buffer(true)
    .with_max_output(1_048_576u64)
    .build()
```

## Parity & Coverage vs Upstream `weezl 0.2.1`

| Capability | Upstream `weezl 0.2.1` | `weezl_lzw` `v0.1.0` |
|---|---|---|
| `BitOrder::Lsb` (GIF) & `BitOrder::Msb` (TIFF) | Yes | Yes |
| `min_code_size` `0..=12` (incl. `0`, `1`, `2..=8`, `12`) | Yes | Yes |
| TIFF early-change (`with_tiff_size_switch`) | Yes | Yes |
| `yield_on_full_buffer` (`libtiff` mode) | Yes | Yes |
| Implicit reset (missing initial `CLEAR`) | Yes | Yes (configurable) |
| Deferred `CLEAR` on saturated 4096-entry table | Yes | Yes |
| KwKwK (`cScSc`) special case (direct + buffered spill) | Yes | Yes |
| Zero-allocation streaming `decode_bytes` | Yes | Yes (`@budget(max_heap_allocs: 0)`) |
| Zero-allocation streaming `encode_bytes` | No (`Tree` grows `Vec`s) | Yes (`@budget(max_heap_allocs: 0)`, O(1) clear) |
| Anti-bomb `max_output` bound (`OutputLimitExceeded`) | Manual loop | Built-in (`decode_with_limit` / `with_max_output`) |
| Fallible constructors (`try_new` -> `InvalidCodeSize`) | Panics only | Both `new` (`requires`) and `try_new` |
| `std::io` / `futures` async adapters (`IntoStream`/`IntoAsync`) | Optional features | Sans-IO core (`caps: []`, freestanding `wasm32`) |

## Known Limitations

- `weezl_lzw` is intentionally a pure sans-IO library (`caps: []`, `0 unsafe`,
  freestanding `wasm32-unknown-unknown`); blocking `std::io::Write` / async
  `futures` stream adapters are omitted so the crate carries zero OS or async
  runtime capabilities. Callers stream directly through `decode_bytes` /
  `encode_bytes` or `decode_into` / `encode_into`.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `weezl` 0.2.1 using identical fixtures, identical FNV-1a 64-bit output checksums (`9674476684090802235`), ABBA interleaving, and `5×` liveness gates. Full harness and all 330 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 305-weezl-lzw Benchmark Workload (GIF LSB & TIFF MSB/Early-Change LZW Encode + Decode)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 2.648 ms/call | 4.021 ms/call | **Blood 1.52× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2616 KiB | 3164 KiB | -17% |
| **Native ELF binary** (stripped release) | 194.6 KiB | 339.6 KiB | -43% |
| **Release build time** (cold) | 2.0s | 2.5s | 1.3× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 3.020 ms/call | 4.564 ms/call | **Blood 1.51× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 54.7 KiB / **16.6 KiB** | 61.1 KiB / 19.1 KiB | -13% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 16.1 KiB / **8.5 KiB** | 40.4 KiB / 15.4 KiB | -45% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=33 executed=33 passed=33 failed=0 skipped=0 refused=0` (0.78s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.52× faster natively** (`2.648 ms` vs `4.021 ms`) and **Blood is 1.51× faster in WASM32** (-45% `Oz` gz), with `0 unsafe`, `caps: []`, -43% native ELF, and -17% Peak RSS.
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

## Credits & License

- Licensed under the **MIT License** (see [`LICENSE`](LICENSE)).
- Upstream attribution and specification notes are documented in [`NOTICE.md`](NOTICE.md).
