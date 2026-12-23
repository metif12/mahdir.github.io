---
title: fcc
summary: A fast, plugin-able C compiler written in pure V, from preprocessor to COFF/ELF object writer.
problem: >-
  A C compiler is usually a monolith: every stage knows about every other
  stage, and adding a language or a target means forking the front end. fcc
  asks what happens if every stage is an extension behind a registry.
order: 3
status: in-progress
featured: false
stack:
  - V
  - C (gnu11)
  - x86-64
  - COFF/ELF
repo: https://github.com/metif12/fcc
tags:
  - compilers
  - systems
---

## Every stage is an extension

fcc is a C compiler (`-std=gnu11`) that compiles to x86-64 assembly and
assembles it in-process to COFF/ELF objects, with no external assembler and no
bundled `tcc` binary. Tokenizing, preprocessing, parsing, code generation,
assembly, object writing, linking and the command line itself are all
extensions behind a registry (`src/core`). The stock compiler ships as default
extensions (`src/ext`), and config or a plugin can disable, replace or extend
any of them without touching the core.

That is not a theoretical seam: Brainfuck, Bash and Blip ship as language
plugins, and any executable becomes an input plugin from config alone.

## The object bytes match GNU as

`fcc -S` writes AT&T assembly for whole translation units; `fcc -c` assembles
it in-process (`src/masm`, a two-pass x86-64 assembler including GAS's jump
relaxation) and writes a COFF or ELF object. The bytes match GNU `as`
instruction for instruction: 20 match, 0 differ in `tools/objtest`.

## Measured against oracles, not vibes

- 20 differential end-to-end programs: 20 of 20 match tcc (or gcc where tcc refuses).
- c-testsuite single-exec suite, 220 cases: 220 match, 0 differ.
- All 19 standard headers compile.
- chibicc's behavioural suite: 21 of 41, with the remaining failures
  characterised (host-ABI divergences, chibicc's private `__va_area__`) rather
  than papered over.

## Where it stands

It began as a pure-V replacement for the TinyCC that `vlang/v` uses as its
default C backend on Windows, and that remains a supported use. The goal now is
a compiler that is fast to build, fast to run, and fast to extend.
