# Changelog

This repository is the `novmp` folder of [Fathom](https://github.com/EGKrb/Fathom), on its own. Its history
before this repository is in [Fathom's changelog](https://github.com/EGKrb/Fathom/blob/main/CHANGELOG.md).

## [1.1.2] - 2026-12-14

- **No more crash on a packed image** (issue #1, NoVmp and NoVmp32): the search for VM entries read unrelated bytes of the
  file for a section that has no data in it, could take them for a VM entry, and the disassembler then read a null pointer.
  The search now skips such sections; an address with no code in the file (a wrong `-vms`) is reported as an error.
- When no VM entry is found, NoVmp says so, and whether the image looks packed.
- `tests/packed_image_test.py`, run by the CI.

## [1.1.1] - 2026-12-04

The `novmp` folder of Fathom 1.12.1: the same code, the executables built from a path that names no user (they
held the builder's user folder in their messages and PDB path).

## [1.1.0] - 2026-12-03

The `novmp` folder of Fathom 1.12.0.

- **NoVmp32 lifts VMProtect 3.0.9 x86** (devirtualizeme32: three VMs chained by their native calls, 1054 VTIL instructions
  optimized to 247), with [vmpeel](https://github.com/EGKrb/vmpeel)'s fixes: the relocation load as `mov r32, 0` with a base
  relocation, the self-reference `lea r32, [own address]`, the rolling key updated in place, `lea vsp, [vsp ± n]` as a stack
  shift, 4-byte context slots, the deobfuscator's liveness keyed by extended register names, VTIL's bit vectors up to 64 bits.
- VTIL: 32-bit pointer distances compared modulo the pointer's size (about one NoVmp32 run in ten lost a memory trace, the x
  values coming from random hashes); `resize` of a left shift when zero-extending (VTIL-Core issue #84).
- `NOVMP_TRACE=1` lists the virtual instructions as they are translated.

## [1.0.0] - 2026-11-27

First release as a repository of its own: the `novmp` folder of Fathom 1.11.0 (commit `21b031bb`), with the VMProtect
version handling of the next Fathom release.

- NoVmp and VTIL for today's VTIL, the x86 port (`NoVmp32.exe`, `vtildump32.exe`), `-vipbase`.
- VMProtect 3.6 – 3.11 VM entries detected and reported (`NOVMP_DEBUG_VMENTER=1` dumps them); on x86 the relocation load must be an address of the image (a junk `mov edi, 0` was mistaken for it).
- New here: `tests/vmp_target.c` and `tests/protect_vmp_target.ps1` (test against the official VMProtect demo), GitHub Actions (x64 and x86 builds, emulator test, vtildump).
