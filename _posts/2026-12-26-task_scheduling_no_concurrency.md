---
layout: post
title: "Task scheduling without concurrency"
tags: [concurrency]
description: "How single-threaded runtimes such as JavaScript promises and event loops schedule cooperative tasks before threads and atomics enter the picture."
image: /public/task_scheduling/preemptive_vs_cooperative.png
twitter:
  card: summary_large_image
---
Before we add threads, caches, and atomics, it helps to examine task dispatch in its simplest form: one thread with many tasks. That is the foundation for [this series on user-space task dispatch]({% post_url 2026-12-25-task_scheduling_toc %}) and the lock-free tree in [Joblet]({% post_url 2026-12-19-introducing_joblet %}).

*TL;DR: A single-threaded scheduler needs only a task type, a ready queue, and a dispatch loop. It uses no threads, no locks, and no atomics. Task execution is still **asynchronous** -- a caller submits work now and the loop runs it later -- even without concurrency. Almost every core concept of this series already appears there: strict priorities, cooperative yields, time slices, and starvation. Only the hazard of shared concurrent state is absent until we add a second thread.*

## What a task scheduler actually does

At its core, a task scheduler has three parts:

* **A task:** One unit of work that the dispatch loop executes.
* **A ready queue:** A data structure that holds tasks that can run now.
* **A dispatch loop:** A loop that removes one task from the ready queue and executes it.

Even on one CPU core, a program must still answer two policy questions:

1. **Order:** When two or more tasks sit in the ready queue, which task runs next?
2. **Yield point:** When does the active task give up the CPU so that another task can run?

We can write a minimal scheduler in C++ without a single thread header, mutex, or atomic variable. Here is an intrusive first-in, first-out (FIFO) queue:

```cpp
struct task_t
{
    void (*fn)(task_t*) = nullptr;    // Function that executes this task
    task_t* next = nullptr;           // Intrusive link to the next queued task
};

struct ready_queue_t
{
    task_t* head = nullptr;           // Oldest task; pop() removes from here
    task_t* tail = nullptr;           // Newest task; push() appends here

    void push(task_t* task)
    {
        // Mark the new task as the end of the list
        task->next = nullptr;

        if (tail != nullptr)
            tail->next = task;        // Link after the current last task
        else
            head = task;              // Queue was empty; this task is also the head

        // Advance the tail to the newly appended task
        tail = task;
    }

    task_t* pop()
    {
        task_t* task = head;
        if (task != nullptr)
        {
            // Advance the head to the next task in FIFO order
            head = task->next;

            // If we just popped the last task, clear tail so push() does not dangle
            if (head == nullptr)
                tail = nullptr;

            // Detach the returned task from the queue
            task->next = nullptr;
        }
        return task;
    }
};
```

Because `task_t` embeds its own `next` pointer, `push` and `pop` do zero heap allocation. The dispatch loop then removes tasks until the queue is empty:

```cpp
void run_all(ready_queue_t& queue)
{
    while (task_t* task = queue.pop())
        task->fn(task);
}
```

A task can call `queue.push(...)` inside `fn` to schedule follow-up work. Because `push` appends to `tail` and `pop` removes from `head`, all work that was already in the queue runs before the new task. Continuations and task chains live one layer up, inside user code or a higher-level primitive such as a coroutine, not inside the scheduler itself.

Notice a key distinction: **task execution is asynchronous even when it is not concurrent.** When code calls `queue.push(task)`, the work does not execute inside `push`. The call returns right away, and the dispatch loop executes `task->fn` later. Concurrency means that two or more tasks make progress in time windows that overlap. Parallelism means that they execute at the same instant on separate cores. On one thread with a run-to-completion loop, we have zero parallelism and zero data races between tasks, yet we already have full asynchronous dispatch.

What about task **order**? On one core with one priority level, FIFO is almost always the right choice. It needs only two pointers, keeps the order predictable, and ensures that newer tasks do not starve older ones. Two exceptions still appear on one thread. First, **LIFO (stack) order** keeps hot data in the CPU cache when a task adds child work on the same buffer. It also uses less memory for depth-first tree walks, though older tasks can starve. Second, **strict priorities** let urgent work jump ahead of background work, as we will see with JavaScript and game loops below. Delayed timers add a third case, though a time-ordered structure usually holds them only until they become ready. FIFO is free here because one thread owns both `head` and `tail`. Later in this series, we will see why strict FIFO becomes expensive across many cores, and why Joblet drops both FIFO and LIFO order completely.

*Side note: This intrusive design keeps the scheduler small and free of allocation. In [Joblet]({% post_url 2026-12-19-introducing_joblet %}), `joblet_t` uses the same separation of concerns: the scheduler holds handles and your application calls `fn` itself.*

## Cooperative scheduling on one thread

An operating system (OS) kernel uses **preemptive** scheduling across OS threads. A hardware timer interrupt can pause a thread at almost any machine instruction. The kernel saves the CPU registers of that thread, selects another thread, and restores the registers of the new thread.

Inside one thread, a user-space dispatch loop has no timer interrupt. Instead, it uses **cooperative** scheduling. The active task holds the thread until one of two events occurs:

* The task finishes and returns from `fn`.
* The task saves its progress, pushes a continuation back onto the ready queue, and returns to the loop.

*Side note: The OS kernel can still preempt the thread itself to give CPU time to other processes or threads. The word "cooperative" describes only how user-space tasks share that single thread.*

![Timeline comparison of preemptive OS scheduling, cooperative user-space scheduling, and head-of-line blocking on one CPU core](/public/task_scheduling/preemptive_vs_cooperative.png){: width="1280" height="720"}

That single-threaded cooperative model brings four major benefits:

* **No data races between tasks:** Only one task executes at any instant. Shared variables need no mutex and no atomic instructions.
* **No kernel context switch between tasks:** A task switch is a normal function return followed by a normal function call.
* **Deterministic order:** Given the same inputs, the dispatch loop runs tasks in the same sequence every time.
* **Explicit critical sections:** No other task can interrupt `fn`. Inside one task, shared state does not change between two lines.

Those benefits come with one major flaw: **one task can stall the entire thread.** Suppose one task runs a slow loop or calls a synchronous OS function (such as a file read or a sleep). The dispatch loop cannot run another task until `fn` returns. In queue terminology, that is head-of-line blocking.

To break a long job into pieces, a cooperative task has two common tools:

* **Callbacks:** The task stores its state in a struct, pushes a second function pointer onto the ready queue, and returns.
* **Coroutines:** A language feature (such as C++20 coroutines or `async`/`await`) transforms a function into a state machine. At each suspend point, the coroutine saves its local variables in a frame and returns control to the dispatch loop. Later, an event pushes the coroutine handle back onto the ready queue so that it resumes where it paused.

Both mechanisms compile down to the exact same idea: return to the loop so that another task gets a turn.

## Case study: JavaScript event loop and promises

The JavaScript runtime is the most famous single-threaded cooperative scheduler in daily use. In a browser tab (or the main thread of Node.js), application code runs on one thread. It multiplexes UI events, network responses, timers, and `Promise` continuations through an **event loop**.

The runtime separates work into three places:

* **The call stack:** The active JavaScript function and its callers. JavaScript enforces run-to-completion semantics: once a function enters the call stack, it runs until the stack is empty. No callback or promise can interrupt it in the middle.
* **The macrotask queue (called a task queue in the [HTML specification](https://html.spec.whatwg.org/multipage/webappapis.html#event-loops)):** Timers (`setTimeout`), I/O callbacks, and user input events. Each turn of the event loop executes **1** macrotask.
* **The microtask queue:** Promise continuations (`Promise.then`, `Promise.catch`, `Promise.finally`) and calls to `queueMicrotask`. After the call stack empties, the runtime drains **every** entry in the microtask queue before it runs the next macrotask or draws the next frame. (For a full breakdown of the split, see the MDN guide [In depth: Microtasks and the JavaScript runtime environment](https://developer.mozilla.org/en-US/docs/Web/API/HTML_DOM_API/Microtask_guide/In_depth).)

![Diagram of the JavaScript event loop showing the call stack, the priority 0 microtask queue draining to empty, and the priority 1 macrotask queue running one item per turn](/public/task_scheduling/js_event_loop.png){: width="1280" height="720"}

Consider this short example:

```js
console.log('1: sync start');

setTimeout(() => {
    console.log('4: macrotask (timer)');
}, 0);

Promise.resolve().then(() => {
    console.log('3: microtask 1');
    queueMicrotask(() => {
        console.log('3b: microtask 2');
    });
});

console.log('2: sync end');
```

Even with a delay of **0** ms, the runtime prints:

```text
1: sync start
2: sync end
3: microtask 1
3b: microtask 2
4: macrotask (timer)
```

Trace each step:

1. The script runs synchronously on the call stack. It registers the timer callback in the macrotask queue and adds `microtask 1` to the microtask queue. It prints `1: sync start` and `2: sync end`.
2. The call stack is now empty. Before the loop takes a macrotask, it drains the microtask queue.
3. `microtask 1` prints `3: microtask 1` and adds `microtask 2` to the **same** microtask queue.
4. Because the microtask queue must drain to empty, the loop immediately runs `microtask 2` and prints `3b: microtask 2`.
5. Only when the microtask queue is empty does the loop take the timer callback and print `4: macrotask (timer)`.

Look at what the runtime actually built: **a strict two-level priority queue.** Microtasks occupy priority **0** (high), and macrotasks occupy priority **1** (low).

That strict priority rule also produces the simplest possible example of **priority starvation**:

```js
function starve() {
    queueMicrotask(starve);
}
starve();
```

Each run of `starve` adds another copy of `starve` to the microtask queue before the queue becomes empty. The loop never finishes the drain phase. Timers never fire, click events never dispatch, and the browser never paints a new frame. Notice that this bug requires **1** thread, **0** mutexes, and **0** deadlocks. Strict priority alone is enough to starve lower-priority work forever.

*Side note: In the HTML specification, a browser may keep [separate macrotask queues](https://html.spec.whatwg.org/multipage/webappapis.html#task-queue) (for timers or for user input). The browser picks which queue to serve next, but microtasks always sit strictly above them. JavaScript also supports background threads (`Web Workers` in browsers and `worker_threads` in Node.js). Each worker runs its own event loop and exchanges messages with other threads.*

## Single-threaded task queues in games and real-time apps

You do not need a browser engine to use a single-threaded task queue. Game engines and real-time C++ applications rely on them constantly, even when they also own a multi-threaded worker pool.

Three patterns show up again and again:

* **Deferred work queues:** A system often cannot mutate a container while it iterates over it. For example, a physics callback may detect that an entity must be destroyed, or a simulation step may need to unload an asset. We cannot delete the object mid-iteration. Instead, we push a small task onto a deferred queue, and drain that queue after the loop ends.
* **Main-thread callbacks:** Window libraries, UI toolkits, and some graphics or OS APIs require calls from one specific thread (usually the main thread). For example, Qt uses [`QCoreApplication::postEvent`](https://doc.qt.io/qt-6/qcoreapplication.html#postEvent) and queued signals to post work onto a target thread event loop (see [Threads and QObjects](https://doc.qt.io/qt-6/threads-qobject.html)). **Because multiple threads post into that queue, it typically must be a concurrent queue**, even though the main loop still executes every callback sequentially on one thread.
* **Time-sliced loops:** A real-time app at **60 Hz** (**16.6 ms** per frame) or **120 Hz** (**8.3 ms** per frame) cannot give an entire frame to background tasks. Instead, a subsystem receives a small **time slice** per frame -- for example, **2 ms** -- to drain part of a long queue. Incremental garbage collection, cache eviction, and other bookkeeping tasks commonly use this pattern. Other forms of time slicing drop the clock altogether and process a fixed count of **N** elements per frame (for example, AI reasoning or animation updates at lower level of detail).

A time-sliced loop checks its slice deadline after each task returns:

```cpp
void run_within_budget(ready_queue_t& queue,
                       std::chrono::steady_clock::time_point deadline)
{
    while (task_t* task = queue.pop())
    {
        task->fn(task);
        if (std::chrono::steady_clock::now() >= deadline)
            break;
    }
}
```

Tasks that remain in the queue wait cleanly for the next frame's slice. A count-based loop uses the same shape, but it replaces the clock check with a counter against **N**. Neither version eliminates head-of-line blocking -- if one task takes **5 ms** inside a **2 ms** slice, the check fires too late and eats into the rest of the frame -- so tasks must stay small.

![Timeline showing how a time-sliced loop pauses near a 2 ms slice for small tasks while a single 5 ms task overruns the slice](/public/task_scheduling/frame_budgeted_loop.png){: width="1280" height="680"}

### Priorities and starvation

We can also add **priorities** and **starvation bounds** right here on one thread. A game loop might keep **2** or **3** plain `ready_queue_t` instances:

* Priority **0** for input and critical simulation work.
* Priority **1** for gameplay logic and animation updates.
* Priority **2** for telemetry, caches, or debug work.

The dispatch loop checks queue **0** first, then queue **1**, then queue **2**. Even on one thread, three mechanisms keep both high-priority responsiveness and low-priority progress intact (and [Joblet]({% post_url 2026-12-19-introducing_joblet %}) offers the same three tools):

* **Cooperative yield:** A long low-priority task checks whether higher-priority queues have work at safe points and returns to the loop so that urgent work does not wait for the entire task.
* **Periodic priority boost (aging):** Promote waiting tasks from lower queues to a higher priority level over time so that they eventually reach the front.
* **Periodic lower-priority service:** Reserve a quota -- for example, serve **1** task from a lower queue after **N** pops from higher queues, or run at least **1** task from queue **2** per frame.

A dedicated post later in this series covers starvation, priority inversion, and additional defenses in detail.

No thread, no lock, and no atomic instruction appeared anywhere in that design, yet it already handles priorities, time slices, and fairness.

## What changes when we add a second thread

Every assumption that made `ready_queue_t` simple disappears the moment two preemptive OS threads share it -- even on **one** CPU core. If the OS preempts a thread inside `push` or `pop`, the other thread sees a half-updated queue:

* **Torn links and lost tasks:** Two threads call `push` at the same time (or one thread is preempted right after it reads `tail`). Both read the same `tail`, both set `tail->next` to their own task, and one write overwrites the other. One task vanishes silently from the queue.
* **Boundary corruption:** Thread A pops the last task from `head` and is preempted before it sets `tail = nullptr`. Thread B calls `push`, appends a new task to the old `tail`, and updates `tail`. Thread A then resumes and overwrites `tail` with `nullptr`, and the new task is lost.
* **Compiler reordering and C++ data races:** Even on one core, without synchronization, the compiler can reorder reads and writes on plain non-atomic pointers. In C++, a concurrent read and write on the same non-atomic object is undefined behavior regardless of core count.

Adding a **second CPU core** introduces two more hardware effects:

* **CPU memory reordering across caches:** On one core, the hardware keeps that core's memory view consistent across thread switches. Across two cores, a consumer can observe the new `tail->next` pointer before the writes inside `task` become visible to that core, which reads stale or uninitialized fields.
* **Cache-line contention:** Both cores now modify `head` and `tail` (and often the same cache line that holds both pointers). Every write forces the hardware cache coherence protocol to move exclusive ownership of that line from one core to the other.

![Two pointer race diagrams for ready_queue_t: a lost push with two writers and a boundary race between popping the last node and pushing a new node](/public/task_scheduling/ready_queue_races.png){: width="1280" height="640"}

The concepts from this post carry forward unchanged into concurrent schedulers:

* Tasks, ready queues, and dispatch loops.
* Asynchronous dispatch (submit now, execute later).
* Strict priority order.
* Cooperative yield points and bounded execution time.
* Starvation from endless high-priority work.

What changes is the **cost and correctness of the ready queue itself**. Once multiple threads push and pop concurrently, a plain pointer swap is no longer safe. [The next post]({% post_url 2027-01-02-task_scheduling_concurrent_queues %}) shows how concurrent queues solve those races with mutexes, atomics, ring buffers, and memory ordering. It also explains why cache-line ownership quickly becomes the real performance limit.
