# A4OF Runtime Simulator — v0.5.0

## Release status

**Host-side research runtime — source release.** This release is suitable for local compilation and deterministic host-side tests. It is not installable on an Elektron Analog Four or Analog Keys.

## Included

- Configurable 32-bit address bus with RAM regions and MMIO callbacks.
- Big-endian 8/16/32-bit accessors and range, permission, overlap and alignment checks.
- Generic 74HC373 latch logic model; no claim is made about the instrument's board wiring.
- Fixed-capacity event FIFO.
- Deterministic monotonic scheduler with deadline, priority and stable insertion ordering.
- Fixed-capacity parameter registry with bounds and read-only metadata.
- C11 tests and CI builds with GCC and Clang using strict warnings as errors.

## Build from source

Requirements: a C11 compiler, GNU Make and (optionally) Clang.

```sh
cd research/a4of-runtime-simulator
make clean test
make clean test CC=clang
```

The GitHub Actions workflow runs the host test suite using both GCC and Clang.

## Explicit non-goals and limitations

- No ColdFire instruction-set emulation or MCF54415 startup implementation.
- No target firmware image, bootloader, board-support package or installer.
- No proprietary Elektron firmware, binaries, copied routines or extracted firmware payloads.
- No physical Analog Four MMIO map, verified panel wiring, FPGA configuration sequence, DDR timing or codec routing.
- Synthetic bus counters are not CPU cycle-accurate.
- Event and scheduler structures are single-context and not ISR/thread safe.
- No real hardware, flash, BDM/JTAG or analog circuitry is accessed.

Passing CI verifies only the host-side C test suite. It does not establish hardware compatibility or bootability.

## Repository layout

- `src/`: runtime implementation
- `include/a4of/`: public interfaces
- `tests/`: host-side tests
- `VALIDATION.md`: validation commands and scope
- `Makefile`: strict C11 host build

## License

The parent repository is published under the Unlicense. See the repository-level `LICENSE`.
