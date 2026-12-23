---
title: fluxdm
summary: A terminal download manager in V that puts one queue in front of every transport, from HTTP to BitTorrent.
problem: >-
  Every transport has its own progress model: chunks for HTTP, segments for
  HLS/DASH, pieces for torrents, whole files for FTP. A download manager is
  only useful if one queue, one pause button and one history work across all
  of them.
order: 1
status: live
featured: true
stack:
  - V
  - fluxdl
  - termkit
  - BitTorrent
  - HLS/DASH
repo: https://github.com/metif12/fluxdm
tags:
  - systems
  - architecture
---

## One queue, every transport

fluxdm puts a lazygit-style interface on the fluxdl engine: a section rail, a
live queue with per-row progress, and details underneath. HTTP(S), FTP, SFTP,
HLS/DASH, BitTorrent and Metalink documents all land in the same window, with
pause/resume, mirror failover, safe resume and a queue that survives restarts.

## Resume from what was verified

Multi-connection HTTP(S) resumes from the contiguous verified prefix, never
from a guessed file size. HLS/DASH assembly resumes from a segment log beside
the output: an interrupted download continues at the first missing segment
instead of appending the playlist again. Torrent resume re-hashes the pieces
already on disk, which costs one read pass at startup.

## The UI never shares state with a worker

The engine owns one mutex around queue state; worker threads only touch atomic
byte sinks and the queue under that lock. The UI thread polls a snapshot every
200 ms, so the model is never shared with a worker.

```
main.v        MVU wiring: model, keys, sections, filter, confirmation
view.v        rendering: rail, rows, details, footer, modal panels
model_test.v  headless MVU tests
engine/       the download queue
```

The engine is driven by fake transports and the MVU loop is tested headlessly,
so the interesting behaviour is testable without a terminal.

## Where it stands

v0.3.0: a persistent queue (`~/.fluxdm/session.txt`), Done/Error history
(`~/.fluxdm/history.txt`), seeding controls for finished torrents, and a config
file in fluxdl's key=value format. Below 80 columns the section rail becomes a
tab strip and the details pane shrinks to two lines; mouse input works in both
modes.
