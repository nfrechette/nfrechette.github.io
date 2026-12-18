---
layout: post
title: "Oversubscription and dealing with blocking threads"
tags: [performance]
description: "Why user-space thread pools hit oversubscription, how blocking calls stall workers, and how to handle blocking work and shared subtrees without collapse."
---
A clean user-space scheduler usually runs one worker thread per CPU core. In real applications, that ideal rarely holds: third-party libraries spawn their own pools, tasks block on file I/O, network sockets, or GPU fences, and threads end up sharing fewer cores or fewer scheduler units than planned.

*TL;DR: TODO -- explain what oversubscription does to concurrent queues versus the Joblet tree, why blocking inside a worker thread stalls the whole pool, and compare the main ways to handle blocking work.*

## What happens under oversubscription

TODO: Distinguish two kinds of oversubscription:

* **OS thread oversubscription:** More runnable threads than physical cores. Preemption while a thread holds a lock or sits inside a spin loop triggers lock convoys and tail-latency spikes.
* **Scheduler unit oversubscription:** Multiple threads sharing one queue or one subtree (for example, when a wide pool shares a smaller fixed tree or when helper threads join). Cite the Joblet oversubscription measurements (7.3x to 7.8x slowdown for Joblet vs. 154x to 365x+ for per-thread TBB queues).

## Why blocking inside a worker thread is dangerous

TODO: Walk through what happens when a task calls a blocking OS API (file read, socket wait, mutex lock, or `wait()` on a child task):

* The worker thread goes to sleep in the kernel, reducing active parallelism by one core.
* If all `N` workers block waiting on child tasks that sit in the ready queue behind them, the pool deadlocks.

## Strategies for blocking tasks

TODO: Compare the standard solutions and their trade-offs:

* **Dedicated blocking / I/O thread pool:** Route blocking syscalls (disk, network, asset decompression) to a separate pool so compute workers stay non-blocking.
* **Work-helping (`wait` pumps the scheduler):** When a task waits on a dependency, let its worker keep pulling and running other tasks from the scheduler instead of sleeping -- while watching out for stack depth and priority inversion.
* **Compensating / elastic worker threads:** Spawn or wake a backup thread when a worker enters a known blocking section (as in .NET ThreadPool or Grand Central Dispatch), and park it when concurrency returns to normal.
* **Async I/O and stackful fibers / coroutines:** Replace blocking calls with `io_uring`, IOCP, or stackless/stackful continuations so the worker immediately returns to the scheduler (as in ClickHouse Silk).

## How Joblet handles oversubscription

TODO: Explain how Joblet's lock-free tree and round-robin subtree sharing let extra threads share a fixed number of subtrees safely without collapse, and how `thread_context_t::flush()` keeps parked or temporary threads from holding cached free slots.
