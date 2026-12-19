---
layout: post
title: "Steal order, CPU topology, and foreground/background threads"
tags: [concurrency]
description: "How to steer work steals across SMT siblings, L3 cache clusters, and NUMA nodes, and isolate foreground and background threads with Joblet steal masks."
---
On a modern CPU, not all steals cost the same. Pulling a task from an SMT sibling that shares your L1/L2 cache is nearly free; pulling it across an Infinity Fabric hop or another NUMA socket evicts cache lines and stalls the pipeline. On top of hardware topology, real-time apps often separate latency-sensitive foreground threads from background workers.

*TL;DR: TODO -- show how Joblet exposes caller-controlled steal masks and priority masks (`try_remove` / `try_remove_masked_held`) so your application can encode hardware topology and thread classes without hard-coding policy inside the scheduler.*

## Hardware locality tiers

TODO: Explain the memory hierarchy on modern desktop, server, and mobile CPUs (inspired by [ClickHouse Silk](https://github.com/ClickHouse/silk)):

* Local subtree (same core, L1/L2 hot).
* SMT sibling (shared L1/L2).
* Same L3 cache cluster / CCX / P-core cluster.
* Remote cluster / cross-NUMA socket.
* Reference `joblet/docs/details/steal_order_policies.md` and `joblet/examples/steal_order/main.cpp`.

## Steering steals with bitmasks

TODO: Show how `try_remove` takes a caller-supplied subtree mask (and domain mask in `multi_domain`). Walk through a tiered steal policy: try local first, then SMT sibling, then L3 cluster, and only widen to remote clusters after a short wait (e.g., 250 ns) when tasks own large working sets.

## Foreground and background threads with masked removal

TODO: Explain how masked removal (`try_remove` with priority and steal masks) lets one tree serve distinct thread classes:

* Foreground / render / audio threads: allowed to run high-priority work (and optionally restricted to specific subtrees or priorities).
* Background / streaming / compression threads: restricted to lower priorities or dedicated background subtrees, or allowed to help high-priority work only under specific rules.
* Priority-inversion prevention (`try_remove_masked_held`) -- reference `joblet/docs/details/masked_removal.md`.

## Page separation between worker output buffers

TODO: Include the practical Zen+ lesson from `steal_order_policies.md`: why placing per-worker output buffers on adjacent memory pages triggers hardware prefetcher interference across CCXs (1.4x to 5.0x slowdown) and why leaving a 4KB guard page fixes it.
