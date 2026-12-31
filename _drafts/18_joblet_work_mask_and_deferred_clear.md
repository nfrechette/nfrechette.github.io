---
layout: post
title: "Joblet internals: work mask invariant and deferred mask clearing"
tags: [concurrency]
description: "How Joblet publishes work bottom-up through 64-bit masks, avoids dirtying the root, and defers leaf mask clearing to cut atomic writes on the hot path."
---
The work masks are the heartbeat of the Joblet tree. Every `add` must make work visible to all threads, and every `try_remove` must clear empty bits without losing concurrent arrivals -- all while touching the shared root as rarely as possible.

*TL;DR: TODO -- explain bottom-up publishing, unconditional parent writes, per-priority root cache lines, why leaf mask clearing is deferred, and the gated root-clear pause.*

*Source notes: `joblet/docs/details/work_mask_invariant.md`.*

## The work mask invariant

TODO: State the exact invariant: if a bit is set in a leaf work mask, its parent subtree mask bit and root mask bit must either be set or in the process of being set (no lost wakeups / no invisible work).

## Bottom-up publishing and unconditional parent writes

TODO: Explain why `add` writes leaf -> subtree -> root in bottom-up order, why only `0 -> non-zero` transitions propagate upward, and why unconditional parent writes (`fetch_or` / store) avoid subtle lost-bit races with concurrent clears.

## Per-priority root cache lines

TODO: Show why placing each priority's root mask on its own cache line eliminates cross-priority false sharing when different priorities transition between empty and non-empty.

## Why leaf mask clearing is deferred

TODO: Walk through the classic empty-leaf ping-pong problem: if a worker removes the last item from its cached leaf and immediately clears the parent subtree mask, and then re-adds a joblet nanoseconds later, it pays two extra atomic writes on the parent (and potentially the root).

Explain how Joblet defers clearing the cached leaf's parent bit until the worker actually leaves that leaf or flushes, and how this eliminates the cascade on steady-state add/remove loops.

## The gated root-clear pause

TODO: Explain why clearing a root bit under high contention can cause a cascade of cache misses, and how the gated root-clear pause lets a concurrent producer reuse the bit before the root line is dirtied.
