# Changelog

This repository is the `novmp` folder of [Fathom](https://github.com/EGKrb/Fathom), on its own. Its history
before this repository is in [Fathom's changelog](https://github.com/EGKrb/Fathom/blob/main/CHANGELOG.md).

## [1.0.0] - 2026-11-27

First release as a repository of its own: the `novmp` folder of Fathom 1.11.0 (commit `21b031bb`), with the VMProtect
version handling of the next Fathom release.

- NoVmp and VTIL for today's VTIL, the x86 port (`NoVmp32.exe`, `vtildump32.exe`), `-vipbase`.
- VMProtect 3.6 – 3.11 VM entries detected and reported (`NOVMP_DEBUG_VMENTER=1` dumps them); on x86 the relocation load must be an address of the image (a junk `mov edi, 0` was mistaken for it).
- New here: `tests/vmp_target.c` and `tests/protect_vmp_target.ps1` (test against the official VMProtect demo), GitHub Actions (x64 and x86 builds, emulator test, vtildump).
