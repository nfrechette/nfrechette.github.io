---
layout: post
title: "Task starvation and how to deal with it"
tags: [concurrency]
description: "Why tasks starve under strict priorities and LIFO deques, how priority inversion compounds the problem, and practical user-space ways to bound starvation."
---
A fast task scheduler is not enough if some tasks wait forever. Starvation shows up in real-time applications as frozen asset streams, delayed network packets, stalled background saves, or sudden frame hitches when a high-priority task blocks on a starved dependency.

*TL;DR: TODO -- explain the two kinds of task starvation (same-priority unfairness and cross-priority starvation), why priority inversion turns starvation into a deadlock or hitch, and compare the main user-space defenses and their hot-path costs.*

## Two kinds of task starvation

TODO: Separate the two distinct failure modes:

* **Same-priority starvation:** Tasks at the same priority starve because of dispatch order. Classic examples: LIFO work-steal deques (like oneTBB) when resident tasks re-add themselves, or fixed lowest-bit scans that keep serving slot 0 while higher slots wait.
* **Cross-priority starvation:** Under strict priority, a steady stream of high-priority tasks keeps lower-priority tasks from ever running.

## Priority inversion

TODO: Explain what happens when a high-priority task waits on a lock, future, or dependency held by a starved low-priority task. Contrast OS kernel priority inheritance (as in Grand Central Dispatch) with user-space schedulers where the scheduler does not own OS threads.

## How to deal with task starvation

TODO: Compare the main strategies and their trade-offs:

* **FIFO ordering and residency bounds:** Prevent same-priority starvation by bounding how long a worker stays on one local leaf or LIFO stack before it advances.
* **Priority aging on every pop:** Track enqueue timestamps and promote old tasks dynamically. Simple in theory, but timestamps and comparisons add overhead to every pop on the hot path.
* **Out-of-band priority boost (heartbeat):** Run a periodic sweep outside the hot path that raises waiting tasks by one priority level at a time, while keeping the highest realtime tier protected.
* **Periodic lower-priority service (weighted fair share):** Reserve a small share of removals (for example, 1 in every `N` pops when priority `0` is empty) for lower priorities so background work always makes forward progress.
* **Dedicated threads or masked pools:** Keep critical or background classes isolated so a burst in one class cannot starve another.

## Measuring fairness and starvation

TODO: Explain how to measure starvation in practice -- not just mean throughput, but maximum wait time, per-task completion counts, and fairness coverage under sustained load.
