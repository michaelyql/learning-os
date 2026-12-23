+++
title = "boot process"
date = "2026-12-23"
description = "boot process"
tags = [
    "os",
]
+++

# boot process


What address does the CPU start executing at from power up?
- cpu starts executing at fixed address, but the address depends on the chip model and architecture
- it is called the **reset vector** (where it begins executing from after reset)
- x86 first instruction is at `0xFFFFFFF0`, 16 bytes below top of 4GB address space. In real mode, this is formed by `CS base = 0xFFFF0000` plus `EIP = 0xFFF0`. In older 8086 systems, execution actually starts at `0xFFFF0` (i.e. `CS=0xF000, IP=0xFFF0`)
- ARM processors mostly start at `0x00000000`
- MIPS processor fetches the reset exception vector from virtual address `0xBFC00000`, which maps to physical address `0x1FC00000`
- RISC-V has no unified fixed reset vector, the start address is implementation-defined. some start at `0x00000000`, QEMU virt machine starts at `0x1000`

To determine the exact start address, you need to consult the specific chip's datasheet or reference manual.

---


16 bit mode

`0x7C00`
