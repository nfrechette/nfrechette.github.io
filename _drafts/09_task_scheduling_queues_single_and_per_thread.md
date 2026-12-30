---
layout: post
title: "Task scheduling with concurrent queues"
tags: [concurrency]
description: "How single shared queues, per-thread queues (Silk), and work-steal task pools (oneTBB) scale as core counts grow."
image: /public/task_scheduling/scheduler_designs.png
twitter:
  card: summary_large_image
---
In the previous post, we saw how concurrent queues behave under contention. Now we can look at how real task schedulers assemble those queues into a multi-threaded runtime. Most production thread pools use one of three queue-based designs in [this series]({% post_url 2026-12-25-task_scheduling_toc %}). They are a single shared queue, one queue per thread with neighbor steal, or work-steal task pools.

*TL;DR: A single shared queue keeps the code simple and preserves global FIFO order. However, it collapses as soon as two or more threads contend on `head` and `tail`. Throughput drops **23x** at **8** threads on Apple M1 Max and over **400x** at **32** threads on AMD Zen+. One queue per thread restores near-linear scale in steady state (**6.18x to 6.79x** on M1 Max, **18.3x to 21.7x** on Zen+). Still, 1-producer N-consumer handoff and oversubscription contend on one queue's cache lines just as heavily. Work-steal task pools (as in oneTBB) keep fork/join work hot in cache with LIFO local pops and avoid fixed-order thief convoys. In exchange, they pay higher per-task cost, lock on steals, and assume transient task graphs.*

![Three-panel architecture diagram that compares a single shared MPMC queue, per-thread MPMC queues with neighbor steal (ClickHouse Silk style), and work-steal task pools (oneTBB)](/public/task_scheduling/scheduler_designs.png){: width="1280" height="640"}

## Design 1: One shared concurrent queue

The simplest multi-threaded scheduler puts every worker thread on one global MPMC queue. Any producer pushes new tasks to the shared queue, and every worker pops from the same queue in a loop:

```cpp
struct shared_pool_t
{
    mpmc_ring_t<task_t*, 4096U> queue;

    void submit(task_t* task)
    {
        while (!queue.try_push(task))
            pause_hint();
        // Wake an idle worker here.
    }

    void worker_loop(std::atomic<bool>& stop)
    {
        task_t* task = nullptr;
        while (!stop.load(std::memory_order_relaxed))
        {
            if (queue.try_pop(task))
                task->run();
            else
                wait_for_work();
        }
    }
};
```

This layout has three clear strengths:

* **Simple implementation:** One queue, one `submit` path, and one `worker_loop`. The pool needs no per-thread arrays or migration rules.
* **Global FIFO order:** Tasks run in roughly the order that producers submit them, which limits tail latency for uniform work.
* **Zero victim search:** An idle worker knows the only place where work can live. It checks one queue and sleeps if that queue is empty.

Sadly, those strengths disappear as soon as more than one thread uses the queue. Every push contends on `tail`, and every pop contends on `head`. In the [Joblet benchmark suite](https://github.com/nfrechette/joblet/blob/main/docs/benchmarks/scaling.md#how-it-scales), a steady-state loop at weight 0 (empty task bodies, **64** items per thread) against one shared `tbb::concurrent_queue` collapses immediately. The chart below plots all three designs from this post together:

![Side-by-side line chart of steady-state scale across tbb queue per thread, tbb tasks, and tbb one shared queue on Apple M1 Max (1 to 8 threads) and AMD Zen+ 2950X (1 to 32 threads)](/public/task_scheduling/queue_steady_state.png){: width="1280" height="640"}

*Note: Do not compare raw numbers across the two panels directly. Each machine runs with a different clock, core count, and cache topology.*

* On Apple M1 Max, throughput drops from **81.4M** ops/s at **1** thread to **3.5M** ops/s at **8** threads (**23x** slower).
* On AMD Zen+, throughput drops from **41.5M** ops/s at **1** thread to **0.099M** ops/s at **32** threads. In one collapsed round, it falls to **0.012M** ops/s.
* As we saw in the previous post, 1-producer N-consumer (1P:NC) handoff collapses the same way. On M1 Max, throughput drops from **97.8M** to **3.9M~[3.3M]** ops/s at **7** consumers. On Zen+, it drops from **97.2M** to **7.64M~[0.029M]** ops/s at **31** consumers.

*Note: Throughout this post, Joblet benchmark numbers show the best of 3 rounds. When rounds spread by more than 5%, the suite flags the result as `best~[worst]`.*

A single shared queue works well when tasks are coarse (milliseconds or more) and queue operations are rare. For fine-grained tasks, it cannot scale past a single core.

## Design 2: One queue per thread with neighbor steal

To remove the global bottleneck, the next step is to give each worker thread its own MPMC queue. In the common case, a thread pushes and pops from its own queue with no competition from other cores. When its own queue is empty, it scans neighbor queues and steals a task:

```cpp
struct per_thread_pool_t
{
    std::vector<worker_queue_t> queues;
    std::vector<std::vector<size_t>> neighbor_order; // closest cores first

    bool try_take(size_t self, task_t*& out)
    {
        if (queues[self].try_pop(out))
            return true;

        for (size_t victim : neighbor_order[self])
        {
            if (queues[victim].try_pop(out))
                return true;
        }
        return false;
    }
};
```

[ClickHouse Silk](https://github.com/ClickHouse/silk) is a concrete real-world example of this design for cooperative fibers. Each CPU owns a bounded MPMC `readyQueue`, backed by a shared unbounded queue for local overflows and for fibers that run in thread mode. At startup, Silk reads the CPU topology from `sysfs` and computes a distance-ordered neighbor list. When a CPU has no local work, `runStealLoop` walks that list and steals from nearby cores before it crosses L3 clusters or NUMA nodes. Silk can also claim a neighbor's service loop (its `io_uring` completions and timers) if that neighbor runs a long fiber.

Joblet's [benchmark suite](https://github.com/nfrechette/joblet/blob/main/docs/benchmarks/scaling.md#how-it-scales) models this layout with `tbb, queue per thread` (one `tbb::concurrent_queue` per thread with a circular steal scan). In steady state, where every thread produces and consumes on its own queue, this layout scales nearly linearly:

* **Apple M1 Max (8 P-cores):** **80.0M** ops/s at **1** thread to **543.0M~[494.2M]** ops/s at **8** threads (**6.18x to 6.79x**).
* **AMD Zen+ (16 cores, 32 SMT threads):** **41.1M** ops/s at **1** thread to **891.9M~[753.4M]** ops/s at **32** threads (**18.3x to 21.7x**).

Local work stays hot in cache, and neighbors share an L3 cache when steals stay close.

However, three weaknesses remain:

1. **1P:NC handoff still contends on one queue:** This pattern occurs when a main or render thread dispatches a task graph. It pushes all ready root tasks into its own queue in bulk. Idle workers then contend on that queue until dependent tasks unlock. Every consumer's local queue is empty, so all N consumers call `try_pop` on the producer's single queue. On M1 Max, `tbb, queue per thread` falls from **94.8M** ops/s at **1** consumer to **4.0M~[3.3M]** ops/s at **7** consumers (**23.7x** drop). On Zen+, it falls from **78.8M** ops/s at **1** consumer to **7.56M~[0.004M]** ops/s at **31** consumers. That matches the single shared queue almost identically.
2. **Oversubscription causes a sharp slowdown:** If tasks can block and put worker threads to sleep, a pool can have no active threads left. To keep cores busy, schedulers spawn extra threads when needed. If each extra thread gets its own queue, idle workers must scan more queues. If the pool reuses current queues, the queue count stays flat and contention stays rare while the original owner sleeps. However, contention rises sharply when the owner wakes up while another thread still uses that queue. On M1 Max, a drop from **8** queues to **1** queue slows the pool by **160x to 169x**. On Zen+, a drop from **32** queues to **1** queue slows it by **368x** in the best round (and over **100,000x** in the collapsed round). See the chart after this list.
3. **`O(T)` empty-queue scan:** In steady state, `queues[self].try_pop(out)` succeeds and the neighbor loop in `try_take` never runs. Under light or bursty load, however, a thread finds its own queue empty. No shared summary tells it which queues hold work. The thread must walk `neighbor_order[self]` and probe all `T - 1` other queues. Only then can it find a task or confirm an idle pool and sleep. That waste may look harmless because the thread has no other work, but it hurts active threads in four ways. On a hyperthreaded (SMT) core, the idle thread shares execution units and L1/L2 caches with its busy sibling and takes cycles from useful work. Across the chip, probes pull recently written `head` lines over L3 clusters or sockets and consume interconnect bandwidth. On an active queue, remote reads downgrade the owner's line from Modified to Shared. The owner then stalls on its next write to re-acquire exclusive ownership. Finally, repeated probes consume power and thermal headroom, which lowers boost clocks for busy cores and drains battery on mobile devices.

The chart below shows the full [oversubscription benchmark](https://github.com/nfrechette/joblet/blob/main/docs/benchmarks/scaling.md#oversubscription) (`resident` 64, log scale, lower is better):

![Side-by-side log-scale bar chart that shows oversubscription latency for tbb queue per thread as queues shrink from 8 to 1 on Apple M1 Max and from 32 to 1 on AMD Zen+ 2950X](/public/task_scheduling/queue_oversubscription.png){: width="1280" height="640"}

*Note: Middle columns vary widely across runs; treat them as order-of-magnitude readings. On Zen+ at **1** queue, one round enters the collapsed state at **125,260** ns/op.*

## Design 3: Work-steal task pools (oneTBB)

The third design replaces generic MPMC queues with task pools built specifically for fork/join graphs. [oneTBB](https://github.com/uxlfoundation/oneTBB) is a widely used example in C++.

Inside a `task_arena`, each thread in the arena owns an `arena_slot` with a per-thread `task_pool`. Conceptually, it behaves like the Chase-Lev work-steal deque from the previous post:

* The owner pushes and pops tasks at the `tail` end (called `bottom` in Chase-Lev) in **LIFO** order.
* Thieves steal tasks from the `head` end (called `top` in Chase-Lev) in **FIFO** order.
* When its own pool is empty, a thief picks a **random** victim slot and does not scan neighbors in fixed order.

In oneTBB, however, the victim pool is not purely lock-free on steal. Threads lock the `arena_slot`'s `task_pool` on steals, pool resizes, and empty-pool resets (`publish_task_pool()` uses a lock-free `release` store). oneTBB also keeps separate FIFO `task_stream` queues for external tasks (`task_arena::enqueue`) and resumed tasks (`tbb::task::resume`).

This design gives four advantages for fork/join algorithms such as `parallel_for` or recursive divide-and-conquer:

* **Strong temporal locality:** LIFO local pops run the most recently spawned child task immediately while its input data is still hot in L1 or L2 cache.
* **No fixed-order thief convoys:** Random victim selection spreads steal traffic across the arena and does not cluster nearby idle threads onto the same victim first.
* **Steady local scale:** In the same steady-state loop as the queue arms, `tbb, tasks` scales from **33.6M** to **252.6M** ops/s on M1 Max (**7.52x**). On Zen+, it scales from **16.4M** to **313.3M** ops/s at **32** threads (**19.1x**).
* **Flatter 1P:NC curve on M1 Max:** On batch **131,072**, `tbb, tasks` drops from **17.8M** to **13.1M** ops/s at **7** consumers (**1.36x** drop). That avoids the **23.7x to 25.1x** collapse of the queue arms. The benchmark uses batch **131,072** here (instead of **2,048**) to amortize oneTBB worker wakeups. At batch **2,048**, `tbb, tasks` on M1 Max falls to **9.0M** ops/s at **7** consumers.

Those benefits come with clear trade-offs outside transient fork/join graphs:

* **Higher per-task cost:** In steady state, `tbb, tasks` trails `tbb, queue per thread` by **49% to 53%** at **8** threads on M1 Max (**252.6M** vs **543.0M~[494.2M]** ops/s). On Zen+, it trails by **58% to 65%** at **32** threads (**313.3M** vs **891.9M~[753.4M]** ops/s). It allocates, dispatches virtually, and frees a task object per submission and does not reuse intrusive caller-owned nodes.
* **Victim locks stall threads under preemption:** When the OS preempts a thread while it holds a pool lock during a steal, resize, or empty-pool reset, other threads stall. They wait until the OS reschedules the lock holder.
* **1P:NC diverges across machines:** While `tbb, tasks` stays flat on M1 Max, Zen+ behaves differently. On batch **131,072**, Zen+ drops from **4.58M~[2.99M]** ops/s at **1** consumer to **0.813M~[0.639M]** ops/s at **31** consumers -- the slowest arm in best-round throughput. At batch **2,048**, it drops from **8.74M~[4.08M]** to **0.718M~[0.628M]** ops/s.
* **Resident tasks can starve under LIFO:** A task pool assumes that each task runs, spawns children, and finishes. If a long-lived resident task repeatedly pushes itself back onto the owner's `tail`, older tasks at the `head` wait until a thief steals them.

*Side note: Even when a scheduler replaces oneTBB's locked `task_pool` with a lock-free Chase-Lev deque, the LIFO starvation hazard and the per-pop `seq_cst` fence remain. The lock-free deque removes victim lock stalls, not the order asymmetry.*

## Handoff comparison (1 producer, N consumers)

The chart below compares all three designs under the seeded 1P:NC handoff test from [scaling.md](https://github.com/nfrechette/joblet/blob/main/docs/benchmarks/scaling.md#one-producer-n-consumers), which models that bulk fan-out from one thread:

![Side-by-side line chart that compares 1-producer N-consumer seeded handoff across shared queue, per-thread queue, and tbb tasks at batch 2048 and 131072 on Apple M1 Max and AMD Zen+ 2950X](/public/task_scheduling/queue_handoff_1p_nc.png){: width="1280" height="640"}

*Note: The chart plots two batch sizes for `tbb, tasks`. The `2k` (`2,048`) line matches the batch size of the queue arms. However, the queue arms seed their batch outside the timer, while `tbb, tasks` spawns tasks from an enqueued worker inside the timer. A `131k` (`131,072`) batch amortizes worker wakeups (**+46%** at **7** consumers on M1 Max).*

## Side-by-side comparison

This table puts the three designs side by side. Throughput cells show best-of-3 rounds, with flagged minimums in brackets when present:

| Property | Shared MPMC queue | Per-thread queues (Silk style) | Work-steal task pools (oneTBB) |
|---|---|---|---|
| Local order | Global FIFO | Local FIFO | Local LIFO, steal FIFO |
| Victim search | None (`O(1)`) | Neighbor order (`O(T)`) | Random slot (`O(T)` probes when empty) |
| M1 Max steady state (8T) | **3.5M** ops/s (**0.04x**) | **543.0M~[494.2M]** ops/s (**6.18x to 6.79x**) | **252.6M** ops/s (**7.52x**) |
| Zen+ steady state (32T) | **0.099M~[0.012M]** ops/s (**0.002x**) | **891.9M~[753.4M]** ops/s (**18.3x to 21.7x**) | **313.3M** ops/s (**19.1x**) |
| M1 Max 1P:NC (7C) | **3.9M~[3.3M]** ops/s | **4.0M~[3.3M]** ops/s | **13.1M** ops/s (batch 131k) |
| Zen+ 1P:NC (31C) | **7.64M~[0.029M]** ops/s | **7.56M~[0.004M]** ops/s | **0.813M~[0.639M]** ops/s (batch 131k) |
| Main weakness | Global `head`/`tail` contention | 1P:NC, oversubscription, `O(T)` scan | Per-task cost, victim locks, LIFO starvation |

## What is still missing

Real-time applications rarely treat all tasks as equal: audio and frame render tasks must run before background compression. Every design in this post shares the same limitation: **none of them orders tasks by strict priority inside one shared pool.**

oneTBB comes closest with **3** priority levels (`low`, `normal`, or `high`) per `task_arena`, and no fixed limit on arena count. All arenas share one global worker thread pool. Still, each arena isolates its own task pools and does not merge priority levels into one structure. To add per-task priorities on top of flat queues, a scheduler must multiply the number of queues by the number of priority levels. That returns it to linear scans and cache-line contention.

## Key takeaways

Every scheduler-level limit in this post maps directly to a design choice in [Joblet]({% post_url 2026-12-19-introducing_joblet %}):

* **Shared queue collapse leads to partitioned subtrees:** In steady state, Joblet gives each thread a home subtree and does not send all threads through one global `head` and `tail`.
* **Oversubscription leads to 64 leaves per subtree:** Even when every thread shares one subtree, threads spread across **64** separate leaves instead of two queue endpoints. At `resident` 64, Joblet slows by **7.8x** on M1 Max and **7.29x** on Zen+. A queue per thread slows by **160x to 169x** and **368x** or more.
* **1P:NC handoff collapse leads to bulk steal:** Joblet steals up to **32** items in one read-modify-write and seats them in the thief's own subtree, which breaks the consumer convoy.
* **`O(T)` empty-queue scans lead to hierarchical 64-bit bitmasks:** Idle threads read compact summary masks to skip empty subtrees and leaves and do not probe every neighbor queue.
* **Victim locks and LIFO starvation lead to lock-free descent with explicit fairness:** Joblet avoids pool locks that stall threads under preemption. It controls fairness with residency bounds and priority boost and does not depend on steals to drain older tasks from a LIFO pool.
* **Priority limits in flat queues lead to per-priority root masks:** Joblet encodes strict priorities inside one shared tree and does not isolate task pools across separate arenas.

In the next post, we will look closely at how schedulers try to add user-space priorities on top of flat queues -- and why that breaks down as core counts grow.
