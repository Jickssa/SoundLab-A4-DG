# A4OF Runtime Simulator — v0.5.0

**Release type:** source-only host research runtime.

## Included components

- Configurable 32-bit address bus with RAM-backed regions and MMIO callbacks.
- Big-endian 8/16/32-bit accesses with range, permission, overlap and alignment checks.
- Generic 74HC373 latch logic model, without an asserted Analog Four board wiring model.
- Fixed-capacity event FIFO.
- Deterministic monotonic scheduler with deadline, priority and stable insertion ordering.
- Fixed-capacity parameter registry with bounds and read-only metadata.
- C11 host tests and GCC/Clang CI with strict warnings treated as errors.

## Build and test

Requirements: C11 compiler and GNU Make. Clang is optional.

```sh
cd research/a4of-runtime-simulator
make clean test
make clean test CC=clang
```

The GitHub workflow `A4OF runtime tests` validates both GCC and Clang.

## Packaging

The repository workflow `A4OF source release` builds an archive from the tag and uploads:
- `a4of-runtime-simulator-source.tar.gz`
- `SHA256SUMS.txt`

The archive contains only source files, public headers, host tests, documentation and the repository's Unlicense text. The Actions artifact is retained for 90 days.

## Explicit scope limits

This release is **not** an Analog Four or Analog Keys firmware image, bootloader, installer, board-support package or ColdFire emulator. It contains no proprietary Elektron firmware, copied routines, binary dumps or extracted firmware payloads.

No physical Analog Four MMIO map, verified panel wiring, FPGA protocol, DDR timing, codec route or analog control mapping is implemented. Synthetic bus counters are not CPU cycle-accurate. Event and scheduler structures are single-context and not ISR/thread safe. No physical hardware, flash, BDM/JTAG or analog circuitry is accessed.

Passing CI verifies the host-side C test suite only. It does not establish hardware compatibility or bootability.

## Repository layout

- `src/`: runtime implementation
- `include/a4of/`: public interfaces
- `tests/`: host-side tests
- `VALIDATION.md`: validation scope
- `Makefile`: strict C11 host build

## License

The parent repository is published under the Unlicense. See `LICENSE`.
