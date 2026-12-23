---
title: RamzAra
summary: A pure-V TLS/PKI stack and OpenSSL replacement, packaged for VPM.
problem: >-
  TLS and certificate handling normally means linking OpenSSL. A pure-V stack
  has to match real implementations where it counts, and that means interop
  tests against them, not just unit tests.
order: 4
status: live
featured: false
stack:
  - V
  - TLS 1.3/1.2
  - DTLS 1.2
  - X.509
  - PKCS#12
repo: https://github.com/metif12/RamzAra
tags:
  - cryptography
  - systems
---

## A TLS stack with no C interop

RamzAra is pure-V TLS 1.3, TLS 1.2, DTLS 1.2, x509 PKI, PKCS#12, RSA and
SLH-DSA, plus a `ramzara` CLI. It is extracted from the V project and
maintained as a versioned VPM package: `v install metif12.ramzara`.

`-Wimpure-v` is clean: there is no C interop anywhere in module code.

## Interop is the test

Every behaviour is gated by tests, including live OpenSSL interop. That is the
only claim that matters for a TLS implementation: it has to agree with the
implementation the other side is actually running.

## What it deliberately is not

3DES/RC4/export ciphers, MD5/SHA-1 chains, TLS below 1.2, ARIA/Camellia/SEED,
Ed448, static-RSA KEX, GOST/SM, QUIC/ECH and CMS/S/MIME are out, recorded in
ROADMAP.md rather than left ambiguous.
