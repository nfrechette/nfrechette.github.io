---
layout: post
title: "User-Space Task Scheduling: Table of Contents"
tags: [concurrency]
toc: "User-Space Task Scheduling"
description: "A series on user-space task schedulers: from single-threaded event loops and concurrent queues to the lock-free concurrent tree behind Joblet."
---
Modern CPUs combine heterogeneous cores on mobile and desktop with hundreds of cores on servers. To keep all those cores busy without kernel overhead, real-time applications rely on user-space task schedulers.

In this series, I start from the basics of task dispatch without concurrency, walk through concurrent queues and priority scheduling, and then break down the lock-free concurrent tree I built for [Joblet](https://github.com/nfrechette/joblet). If you want an overview of the library and its performance results first, read [Introducing Joblet]({% post_url 2026-12-19-introducing_joblet %}).

*Note: Links will be added below once each post is published.*

## Table of Contents

### Fundamentals and prior art

* **[Task scheduling without concurrency]({% post_url 2026-12-26-task_scheduling_no_concurrency %}):** How single-threaded event loops and JavaScript promises schedule cooperative work without threads or atomics.
* **[How concurrent queues work]({% post_url 2027-01-02-task_scheduling_concurrent_queues %}):** Mutex-based and lock-free queues, ring buffers, cache-line bouncing, ABA hazards, and memory ordering.
* **Task scheduling with concurrent queues:** Single shared queue, queue per thread with neighbor steal (as in ClickHouse Silk), and work-stealing task pools (as in oneTBB).
* **Task scheduling with Work Contracts:** Counter-based signal trees for logarithmic discovery, fixed capacity, dirty root counters, and what the published benchmarks measure.
* **Task scheduling with priorities:** One worker pool per priority versus one pool with per-priority queues, cooperative yielding, and why linear queue scans fail at scale.
* **Task starvation and how to deal with it:** Same-priority and cross-priority starvation, priority inversion, and user-space defenses from residency bounds to priority boost and fair-share service.
* **Thread pinning and CPU affinity:** Core pinning versus cluster affinity, OS scheduler differences across Linux, Windows, macOS, Android, and iOS, and when pinning helps or backfires.
* **Oversubscription and dealing with blocking threads:** What happens when threads exceed cores or share scheduler units, why blocking stalls pools, and how to handle blocking work cleanly.

### Joblet architecture and usage patterns

* **How the Joblet tree works at a high level:** Inspiration from Work Contracts, hierarchical 64-bit bitmasks, intrusive zero-payload handles, and caller-owned lifecycles.
* **Steal order, CPU topology, and foreground/background threads:** Steering steals with bitmasks across SMT siblings, L3 clusters, and NUMA nodes, and isolating thread classes with masked removal.
* **Tick phase handling:** Mapping frame phases to strict priorities for automatic look-ahead and periodic render work without phase barriers.

### Core Joblet tree concepts

* **Work mask invariant and deferred mask clearing:** Bottom-up publishing, unconditional parent writes, per-priority root lines, why leaf clear is deferred, and the gated root-clear pause.
* **Free mask invariant and per-thread entry cache:** Leaf and subtree free masks, allocation hints, per-context add and release caches, aliased co-residency, and flush rules.
* **Single-bit reservation, acquire memory order, and safe thread parking:** Why `fetch_and` uses `acquire` instead of `acq_rel`, the exact miss guarantee, safe event-count parking, and the opt-in idle subtree mask.
* **Overflow spill lists, batch add, and 3-bit tags:** Local-only eviction, intrusive lock-free spill lists under `spill_claim`, partial-win batch add, and zero-storage 3-bit joblet tags.
* **Descent bias, residency bounds, and bulk steal:** Flat-index carry stepping, per-leaf residency bounds, and contention-armed batch stealing into the thief's subtree.
* **Starvation defense: priority boost and starved removal:** Heartbeat-driven `boost_n`, cooperative `contains_below`, and periodic lower-priority removal with priority-0 protection.
* **Topologies: single-subtree, single-domain, and multi-domain trees:** Scaling from 1 subtree to 4,096 subtrees across 64 cache-aware domains.
* **Hot-path codegen, tail calls, and cache-line layout:** Priority-split descent, frameless tail calls, the 128-byte false-sharing floor, relaxed priority walks without RCpc, and multi-ISA dispatch.
