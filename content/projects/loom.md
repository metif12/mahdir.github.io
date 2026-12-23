---
title: loom
summary: A Plan 9-inspired microkernel in V that boots on amd64 into a user-space shell with a working name space.
order: 3
status: in-progress
featured: true
stack:
  - V
  - amd64
  - Limine
  - 9P
  - QEMU
repo: https://github.com/metif12/loom
tags:
  - systems
  - architecture
---

## What it is

Loom is a Plan 9-inspired microkernel written in V. It boots on amd64 via
Limine into a user-space shell with a working Plan 9-style name space,
processes and a 9P server ecosystem, verified in QEMU on every change.

The kernel keeps only what has to be in ring 0. `/dev/cons` and `/dev/time`
are ordinary user processes served over 9P; the kernel keeps the UART and
clock primitives.

## The pieces

- A physical page allocator over the Limine memory map, with a size-class slab allocator on top.
- User address spaces: map, translate, range check, clone (fork) and destroy.
- GDT/TSS/IDT, trap frames, an `int 0x40` syscall gate, PIT preemption, an SMP scheduler, and rfork/exec/wait/pipe/stat/dup2/rights.
- Refcounted per-process name spaces (`RFNAMEG` copies).
- An open-file table, `/srv/9p`, an in-kernel 9P client and `/proc`.
- A VFS Tree/Chan/NameSpace/Mount layer with a `Dev` vtable, bind/unmount and readable directories.

## SMP, verified

The APs start through Limine's MP trampoline, each with its own TSS, GDT
entry, kernel stack and calibrated LAPIC timer. Both CPUs schedule the same
userland batch. Shared state is locked: the allocators, the V tables, the
process table and 9P connections (per-mount locks). A reschedule IPI wakes
idle CPUs, and a watchdog dumps all process state on an NMI if the system
hangs.

A boot runs a test program that exercises every syscall on both CPUs:
fork/exec/wait, per-process name spaces, files created and removed through a
user-space 9P server, the shell through the user-space console, and exact
memory reclamation (`pmm reclaim ok`).

## Where it stands

M1 boots and passes that suite. M2 is in progress: notes/events, shared
memory, a fair scheduler, union directories and a multi-file 9P server.
