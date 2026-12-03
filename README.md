# fathom-novmp: NoVmp for x64 and x86, on Windows

[![CI](https://github.com/EGKrb/fathom-novmp/actions/workflows/ci.yml/badge.svg)](https://github.com/EGKrb/fathom-novmp/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-GPL--3.0%20%2F%20BSD--3--Clause-blue)](#licenses)

*English · [Français](README.fr.md)*

[NoVmp](https://github.com/can1357/NoVmp) by Can Bölük devirtualizes the virtual machines of **VMProtect 3.0 – 3.5** into optimized [VTIL](https://github.com/vtil-project/VTIL-Core) (the Virtual-machine Translation Intermediate Language). NoVmp itself only handles x64 programs; this version ports it to **x86** as well and builds it twice, `NoVmp.exe` (x64) and `NoVmp32.exe` (x86), each with its `vtildump` (`vtildump.exe`, `vtildump32.exe`), which prints VTIL routines as text.

This repository is the `novmp` folder of [Fathom](https://github.com/EGKrb/Fathom) (a debugger based on x64dbg), on its own. It is developed in Fathom, where the `novmp` command of ExtraCmds drives it on the debuggee; the executables work without Fathom too.

## Download

The [latest release](https://github.com/EGKrb/fathom-novmp/releases/latest) has `NoVmp.exe`, `vtildump.exe`, `NoVmp32.exe` and `vtildump32.exe` (they need only Windows and the Visual C++ runtime), and `SHA256SUMS`.

## Use

```
NoVmp.exe   unpacked64.exe                 // every VM entry found in the image
NoVmp.exe   unpacked64.exe -vms 0x729B81   // only these VM entries (RVAs of the VMEnter)
NoVmp32.exe unpacked32.exe -vipbase 0      // x86: the base the virtual instruction pointer is relative to
vtildump.exe vms\729b81.optimized.vtil     // a lifted routine as text
```

- NoVmp needs an **unpacked** image, with its sections at their virtual addresses (a dump of the running module). In Fathom, the `novmp` command reads the module **from memory** (as it is now, unpacked by the program itself) and writes such a file.
- NoVmp finds the VM entries (`jmp`/`call` to a `push imm; call` in another executable section), lifts each virtual machine to VTIL and optimizes it. The routines are saved in `vms\<rva>.premature.vtil` and `vms\<rva>.optimized.vtil`.
- x64 images (PE32+) go to `NoVmp.exe`, x86 images (PE32) to `NoVmp32.exe`.

In Fathom:

```
novmp                                 // the module of the selection (else cip)
novmp protected.exe                   // a module by name or address
novmp protected.exe, 0x729B81         // only these VM entries
novmp protected.exe, vipbase:0        // x86: -vipbase
```

## The x86 port

VTIL chooses its native architecture when it is compiled (`_M_IX86`): built as a 32-bit program, its native registers, stack pointer, pointer size and assembler are those of x86. NoVmp's own code assumed x64 throughout; [`vmprotect/native.hpp`](third_party/NoVmp/NoVmp/vmprotect/native.hpp) gathers what depends on the architecture, and the lifter uses it everywhere:

- the size of a native register (4 or 8 bytes) in the virtual stack: pushes and pops of the VM, the operand sizes of the handlers, `pushfd` / `pushfq`, the context saved at the VM entry (8 + 2 slots on x86 instead of 16 + 2);
- the native registers (`esp` / `rsp`, `eax` / `rax`...), the TEB (`fs:` / `gs:`), the PE headers (PE32 / PE32+);
- the references VMProtect makes to its own image: `mov r32, imm32` with the relocated address on x86 (x64 uses `lea` relative to `rip`), the `mov` of a relocated constant instead of `movabs`;
- the base of the virtual instruction pointer: VMProtect x64 adds 0x100000000 to it; for x86 the default is 0, and `-vipbase` sets another value;
- the emulator, which runs the decryption blocks of the VM natively to compute the next instruction pointer: x86 assembly in the 32-bit build (`emulator/emulator.cpp`), checked by [`tests/emulator_test.cpp`](tests/emulator_test.cpp) on random blocks (registers, 8 / 16-bit parts, flags);
- VTIL's x86 code generation in `basic_block` (`vemit` assembled with the x86 assembler).

The x86 port is built, its emulator tested, and it **lifts VMProtect 3.0.9 x86**: on the devirtualizeme32 sample its three VMs, chained by their native calls, give 1054 VTIL instructions optimized to 247, the same on every run (the fixes came from [vmpeel](https://github.com/EGKrb/vmpeel), listed in [`third_party/FATHOM.md`](third_party/FATHOM.md)). Against a program protected with the official **VMProtect 3.11 demo** ([`tests/vmp_target.c`](tests/vmp_target.c), unpacked first) NoVmp32 finds the VM entries. The x64 lifter behaves as before.

## VMProtect versions

NoVmp devirtualizes **VMProtect 3.0 – 3.5**. The VMs of **3.6 – 3.11** are different: the context is saved at the VM entry by a mix of `push r` and `mov [rsp + off], r` (not every register is pushed), the relocation delta is no longer loaded in the push block, and the self-reference is a `lea` of an absolute address rather than a `mov r, imm`. This NoVmp **detects a 3.6 – 3.11 VM entry and reports it clearly** (instead of asserting deep in the lifter on a wrong context). Lifting a 3.6 – 3.11 VM requires reworking the VM-entry parser, the context model and the handler analysis: work in progress. Set `NOVMP_DEBUG_VMENTER=1` to dump a VM entry's deobfuscated stream. A **genuine x86 fix** came out of this: on x86 the relocation load is a bare `mov r32, imm32`, so NoVmp now requires its immediate to be an address inside the image, where before a junk `mov edi, 0` could be mistaken for it.

## Building

`build.ps1` (Visual Studio 2022, CMake, Ninja, git) builds `build\NoVmp.exe` and `vtildump.exe` (64-bit), then `build32\NoVmp32.exe` and `vtildump32.exe` (32-bit; `-Arch x64` or `-Arch x86` builds only one), from [`third_party`](third_party/FATHOM.md). VTIL fetches Capstone and Keystone at the commits it pins, and linux-pe is fetched at NoVmp's commit (pinned SHA-256); the 32-bit build reuses the sources the 64-bit one fetched. `emulator_test.exe` is built with each.

```
powershell -ExecutionPolicy Bypass -File build.ps1
build\emulator_test.exe
build32\emulator_test.exe
build\vtildump.exe tests\vmprotect.vtil
```

## Changes to NoVmp and VTIL

See [`third_party/FATHOM.md`](third_party/FATHOM.md): NoVmp updated for today's VTIL, the x86 port, the VMProtect version handling.

## Test

`emulator_test` checks the native emulator of each build, and `vtildump` prints [`tests/vmprotect.vtil`](tests/vmprotect.vtil), a routine lifted from VMProtect (VTIL's sample, from [`tests/vmprotect.c`](tests/vmprotect.c)); the CI runs both, for x64 and x86. In Fathom, [`extracmds/tests/test_tools.py`](https://github.com/EGKrb/Fathom/blob/main/extracmds/tests/test_tools.py) also runs `novmp` in x64dbg and in x32dbg on a module read from memory.

No VMProtect-protected program is part of the tests: VMProtect is commercial, and a protected binary embeds its runtime. To test against VMProtect itself, [`tests/protect_vmp_target.ps1`](tests/protect_vmp_target.ps1) builds [`tests/vmp_target.c`](tests/vmp_target.c) (functions with known results, virtualized with the VMProtect SDK) and protects it with the official VMProtect demo; NoVmp then runs on the unpacked image.

## Licenses

GPL-3.0 ([`LICENSE`](LICENSE)). NoVmp: GPL-3.0 ([`third_party/NoVmp/LICENSE`](third_party/NoVmp/LICENSE)). VTIL: BSD-3-Clause ([`third_party/VTIL-Core/LICENSE.md`](third_party/VTIL-Core/LICENSE.md)). Linked into the executables: Capstone (BSD-3-Clause), Keystone (GPL-2.0, or its commercial license), linux-pe (MIT).
