---
layout: post
title: "How concurrent queues work"
tags: [performance]
description: "A practical tour of concurrent queues: mutex-guarded queues, lock-free ring buffers, linked MPMC queues, cache-line bouncing, and memory order."
---
Once multiple worker threads push and pop tasks at the same time, the ready queue becomes a shared concurrent data structure. Most user-space task schedulers are built directly on top of concurrent queues, so their scaling limits start here.

*TL;DR: TODO -- summarize mutex vs lock-free queues, why cache-line ownership dominates throughput more than instruction count, and why MPMC queues degrade under contention.*

## Mutex-guarded queues

TODO: Show the simplest thread-safe queue (a ring buffer or `std::deque` behind a mutex). Explain lock convoying, OS preemption while holding the lock, and why uncontended locks are cheap while contended locks collapse.

## Lock-free SPSC and bounded ring buffers

TODO: Explain single-producer, single-consumer (SPSC) ring buffers with separate head and tail cache lines, `acquire`/`release` memory order, and why SPSC scales cleanly with zero CAS loops.

## MPSC and MPMC queues

TODO: Walk through what happens when multiple producers or multiple consumers share head and tail indices:

* Bounded MPMC ring buffers (Vyukov-style per-slot sequence numbers).
* Unbounded linked MPMC queues (Michael-Scott, segmented arrays like `tbb::concurrent_queue`).
* The ABA problem and memory reclamation overhead.

## Why cache-line bouncing limits throughput

TODO: Explain MESI/MOESI cache coherence. Every atomic RMW (`fetch_add`, `compare_exchange`) pulls the head or tail cache line into Modified state on the calling core. Across cores, L3 clusters, and sockets, that transfer costs tens to hundreds of cycles and serializes all threads.

## Work-steal deques (Chase-Lev)

TODO: Introduce the Chase-Lev work-steal deque: one owner pushes and pops LIFO at the bottom, thieves steal FIFO from the top. Explain why it reduces contention when local work is plentiful and where it still hits fences or locks on steals.
