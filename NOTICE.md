# NOTICE

`weezl_lzw` (`Blood-Libs/weezl-lzw`) is an independent, clean-room pure Blood
implementation of variable-width LZW (GIF LSB-first and TIFF MSB-first)
compression and decompression.

## Upstream Reference & Specifications Studied

- **Rust Reference Crate:** `image-rs/weezl` (`weezl` `0.2.1`, 253M+ downloads on crates.io)
  - **Repository:** <https://github.com/image-rs/weezl>
  - **Crates.io `weezl 0.2.1` VCS SHA (`.cargo_vcs_info.json`):** `dd369670cdaefaa3f04f55cac547ca7c4c44ff6f`
  - **Original Authors / Copyright:** HeroicKatora (2020) and The image-rs Developers
  - **Original License:** Dual-licensed under `MIT OR Apache-2.0`
- **Format Specifications:**
  - CompuServe GIF89a Variable-Length-Code LZW compression (LSB-first bit packing, `CLEAR`/`EOI` markers, deferred clear on full 4096-entry tables).
  - Adobe TIFF 6.0 Section 13 LZW compression (MSB-first bit packing and early-change code-width switching).

## Semantics Implemented

- **Core Types & Configuration (`types.blood`):** `BitOrder` (`Lsb`/`Msb`),
  `LzwStatus` (`Ok`/`NoProgress`/`Done`), `LzwError` (`InvalidCode`,
  `OutputLimitExceeded`, `InvalidCodeSize`, `BufferOverflow`), `BufferResult`,
  `DecodeConfig`, and `EncodeConfig`.
- **Variable-Width LZW Decoder (`decode.blood`):** `Decoder` (`new`, `try_new`,
  `with_tiff_size_switch`, `try_with_tiff_size_switch`, `from_config`,
  `decode_bytes`, `decode_bytes_at`, `decode_to_slice`, `decode_into`, `decode`,
  `decode_with_limit`, `has_ended`, `restart`, `reset`) plus one-shot `decode`,
  `decode_tiff`, and `decode_with_limit`. Uses an 8-byte-packed `u64` streaming
  suffix table (`4096` entries), 6-code burst decoding, 64-bit LSB/MSB bit
  refill, O(1) dictionary reset, KwKwK (`cScSc`) reconstruction, deferred clear,
  implicit reset, `yield_on_full_buffer` (`libtiff` compatibility), and
  anti-bomb output bounds.
- **Variable-Width LZW Encoder (`encode.blood`):** `Encoder` (`new`, `try_new`,
  `with_tiff_size_switch`, `try_with_tiff_size_switch`, `from_config`,
  `encode_bytes`, `encode_bytes_at`, `encode_to_slice`, `encode_into`, `encode`,
  `finish`, `restart`, `has_ended`, `reset`) plus one-shot `encode` and
  `encode_tiff`. Uses a flat `8192`-slot single-`u64` generation-stamped
  open-addressed hash table with O(1) `CLEAR`/reset, 64-bit LSB/MSB accumulator
  with 32-bit fast flush, and resumable invalid-symbol error handling.

This repository contains no source code copied verbatim from the upstream Rust
crate; all Blood source files are original implementations written in Blood
`v0.0.26` and licensed under the MIT License (see `LICENSE`).
