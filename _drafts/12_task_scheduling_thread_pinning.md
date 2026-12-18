---
layout: post
title: "Thread pinning and CPU affinity"
tags: [performance]
description: "When pinning worker threads to CPU cores or cache clusters helps performance, when it backfires, and how OS schedulers differ across desktop and mobile."
---
Once a user-space task scheduler knows about CPU topology, the next question is whether to pin each worker thread to a specific core, SMT sibling, or cache cluster. Thread pinning can protect L1/L2 locality and make steal masks exact, but it can also hurt badly when you fight the OS scheduler.

*TL;DR: TODO -- explain core pinning versus cluster/NUMA affinity, platform differences across Linux, Windows, macOS, Android, and iOS, and when to pin versus when to let the OS place threads.*

## What thread pinning buys you

TODO: Explain the benefits of pinning worker threads:

* Preserves L1/L2 cache warmth and avoids thread migration across L3 clusters or NUMA sockets.
* Guarantees that topology-aware steal masks match the actual physical core, SMT sibling, and cluster where each worker runs.
* Keeps latency-sensitive threads (audio, render) off slow efficiency cores.

## When pinning backfires

TODO: Explain the failure modes of naive hard pinning:

* **Background OS noise and other processes:** If another process or interrupt preempts the exact core you pinned to, your worker stalls even while neighbor cores sit idle.
* **Thermal throttling and power states:** On laptops and mobile SoCs, pinning to a prime core can trigger thermal throttling or block the OS from migrating work to cooler cores.
* **Heterogeneous CPUs (P-cores, M-cores, E-cores):** Hard core indices change across chips and can break when cores are parked or offline.

## Platform reality across OSes

TODO: Compare what each platform actually supports:

* **Linux / consoles:** Strict affinity (`sched_setaffinity` / `pthread_setaffinity_np`) works reliably on dedicated servers and consoles (as used by ClickHouse Silk).
* **Windows:** Ideal processor hints (`SetThreadIdealProcessorEx`) versus hard affinity masks (`SetThreadAffinityMask`) and processor groups above 64 logical cores.
* **macOS and iOS:** Apple does not offer hard core pinning; QoS classes (`QOS_CLASS_USER_INTERACTIVE`, `QOS_CLASS_UTILITY`, `QOS_CLASS_BACKGROUND`) steer threads onto P-cores versus E-cores.
* **Android:** Affinity masks work in theory, but big/mid/little core indices vary per SoC and Android's scheduler and thermal daemon may override or penalize hard pinning.

## Practical guidelines

TODO: Recommend cluster-level affinity or ideal-core hints over hard 1:1 pinning on shared desktop/mobile systems, and reserve strict pinning for dedicated servers, consoles, and controlled benchmarks.
