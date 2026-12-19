---
layout: post
title: "Task scheduling without concurrency"
tags: [concurrency]
description: "How single-threaded runtimes such as JavaScript promises and event loops schedule cooperative tasks before threads and atomics enter the picture."
---
Before we introduce threads, caches, and atomics, it helps to strip task scheduling down to its simplest form: a single thread that multiplexes many independent pieces of work.

*TL;DR: TODO -- summarize single-threaded cooperative scheduling, event loops, and why the core concepts (ready queues, continuations, priorities, and starvation) already exist without a single atomic instruction.*

## What a task scheduler actually does

TODO: Define a task (unit of work + continuation), a ready queue, and a dispatch loop. Show that even on one core, a program must decide *what* runs next and *when* to yield.

## Cooperative scheduling on one thread

TODO: Contrast preemptive OS scheduling with cooperative user-space scheduling. Explain why a task holds the CPU until it finishes or returns to the loop.

## Case study: JavaScript event loop and promises

TODO: Walk through the JS event loop:

* Call stack versus task queues.
* Macrotasks (timers, I/O events) versus microtasks (`Promise.then` continuations).
* How microtasks act as a strict higher-priority queue that drains to empty before the next macrotask runs.
* How an endless chain of microtasks starves macrotasks and UI rendering -- the simplest example of priority starvation.

## Single-threaded task queues in games and real-time apps

TODO: Connect back to C++: deferred work queues, frame-budgeted coroutines, and main-thread callbacks.

## What changes when we add a second core

TODO: Transition to the next post: once two cores share a ready queue, a plain pointer push and pop is no longer safe.
