---
title: vllm-os
summary: A bare-metal LLM appliance in V: an OS image that boots straight into an OpenAI-compatible inference server.
problem: >-
  Serving a model normally means a general-purpose OS, a Python runtime and a
  stack of dependencies between the weights and the network. What if the image
  were the model server, with nothing else in it?
order: 5
status: in-progress
featured: false
stack:
  - V
  - Vinix
  - GGUF
  - Qwen3
repo: https://github.com/metif12/vllm-os
tags:
  - systems
  - machine learning
---

## Boot into the model

vllm-os is a trimmed OS (a Vinix fork with net, block and minimal scheduling)
that boots directly into an inference loop. Outside the box it looks like
OpenAI: `GET /v1/models`, `POST /v1/chat/completions` (including SSE streaming)
and `POST /v1/completions`. Weights ship inside the boot image.

There is intentionally no Python runtime, no shell and no desktop in the
image. Host-side Python exists only for one-off weight conversion
(safetensors → GGUF → quant) and is never shipped.

## The inference stack is in the image

- GGUF header, KV and tensor tables without loading blobs
- Q4_0/Q4_1/Q4_K/Q6_K/IQ4_NL/Q2_0/F16 dequantisation with fused dots
- A KV cache arena with full and windowed attention
- Sampler presets, min-p, heap top-k, zero-alloc top-k/top-p
- A persistent decode worker pool and threaded row-block matvec
- A backend registry: cpu, cpu-blocked, cpu-simd, cpu-parallel, auto

The v1 target is Qwen3-1.7B at GGUF Q4_K_M (~1.1 GB), with a raw-socket HTTP
server written for bare metal rather than veb.
