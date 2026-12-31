# Changelog

All notable changes to `weezl_lzw` (`Blood-Libs/weezl-lzw`) are documented here.

## [0.1.0] - 2026-12-31

### Added
- **Core Types & Builders (`types.blood`):** `BitOrder` (`Lsb`, `Msb`),
  `LzwStatus` (`Ok`, `NoProgress`, `Done`), `LzwError` (`InvalidCode`,
  `OutputLimitExceeded`, `InvalidCodeSize`, `BufferOverflow`), `BufferResult`,
  `DecodeConfig` (`with_tiff_size_switch`, `with_yield_on_full_buffer`,
  `with_implicit_reset`, `with_max_output`), `EncodeConfig`, `MAX_CODESIZE`
  (`12`), and `MAX_ENTRIES` (`4096`).
- **High-Throughput Streaming LZW Decoder (`decode.blood`):**
  - 8-byte-packed `u64` streaming suffix table (`4096` entries), branch-free
    64-bit LSB/MSB bit refill, 6-code burst decoding, and branch-free 8-byte
    chunk reconstruction (`reconstruct_fast` / exact `reconstruct_into`).
  - Full `weezl 0.2.1` semantics: `min_code_size` `0..=12`, GIF LSB-first and
    TIFF MSB-first, TIFF early-change `with_tiff_size_switch`, deferred clear
    on saturated 4096-entry dictionaries, KwKwK (`cScSc`), implicit reset,
    `yield_on_full_buffer` (`libtiff` mode), O(1) `reset()`, anti-bomb
    `max_output` / `decode_with_limit`, and zero-allocation streaming
    `decode_bytes` / `decode_to_slice`.
- **High-Throughput Streaming LZW Encoder (`encode.blood`):**
  - Flat `8192`-slot single-`u64` generation-stamped open-addressed hash table
    with Fibonacci hashing, unrolled first-probe 8-bit fast path, O(1)
    dictionary reset on `CLEAR` and `reset()`, and 32-bit `store_u32_le/be_slice`
    flushing.
  - Full `weezl 0.2.1` semantics: `min_code_size` `0..=12`, GIF standard &
    TIFF early-change `with_tiff_size_switch`, automatic `CLEAR` emission on
    table saturation, resumable invalid-symbol rejection, and zero-allocation
    streaming `encode_bytes` / `encode_to_slice`.
- **Verification Suite:** 33 VM tests across `weezl_lzw_tests.blood` (25 unit,
  regression, and edge-case tests porting all upstream `weezl 0.2.1` tests) and
  `budget_property_tests.blood` (3 `@budget(max_heap_allocs: 0)` proofs across
  LSB/GIF, MSB/TIFF, early-change, and 1-byte `yield_on_full` streaming; 3
  `std.Tape` property suites; and 2 zero-trap fuzz suites).
