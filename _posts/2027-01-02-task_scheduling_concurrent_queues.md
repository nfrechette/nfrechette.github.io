---
layout: post
title: "How concurrent queues work"
tags: [concurrency]
description: "A practical tour of concurrent queues: mutex-guarded queues, lock-free ring buffers, linked MPMC queues, cache-line transfers, and memory order."
image: /public/task_scheduling/shared_queue_1p_nc.png
twitter:
  card: summary_large_image
---
In the [previous post]({% post_url 2026-12-26-task_scheduling_no_concurrency %}), we built a single-threaded task scheduler with no locks and no atomics. Once two or more worker threads push and pop tasks at the same time, that simple ready queue breaks. Most user-space task schedulers in [this series]({% post_url 2026-12-25-task_scheduling_toc %}) sit directly on top of concurrent queues, so their scale limits start here.

*TL;DR: A mutex-guarded queue is simple and fast when uncontended, but it collapses under lock convoys and OS preemption. A lock-free SPSC ring buffer scales cleanly because each thread writes to its own cache line with zero read-modify-write loops. When multiple producers or multiple consumers share a queue (MPMC), cache-line ownership transfers dominate throughput far more than instruction count. A Chase-Lev work-steal deque reduces that contention for local work, though it still pays a sequential-consistency fence on each pop and atomic contention on steals.*

## Mutex-guarded queues

The simplest way to make `ready_queue_t` thread-safe is to wrap it in a mutex. Every thread must acquire the mutex before it reads or modifies `head` or `tail`:

```cpp
struct mutex_queue_t
{
    std::mutex lock;
    ready_queue_t queue;

    void push(task_t* task)
    {
        std::lock_guard<std::mutex> guard(lock);
        queue.push(task);
    }

    task_t* pop()
    {
        std::lock_guard<std::mutex> guard(lock);
        return queue.pop();
    }
};
```

You can replace the intrusive `ready_queue_t` with a ring buffer or a `std::deque` and keep the same pattern. When one thread calls `push` or `pop` with no competition, a default `std::mutex` is cheap. On modern Linux ([`futex`](https://man7.org/linux/man-pages/man2/futex.2.html)), Windows ([`SRWLOCK`](https://learn.microsoft.com/en-us/windows/win32/sync/slim-reader-writer--srw--locks)), and macOS ([`libsystem_pthread`](https://github.com/apple-oss-distributions/libpthread)), the lock acquisition fast path executes one atomic operation in user space. It does not enter the OS kernel. That property does not hold for every lock type, however. Windows kernel mutexes (`CreateMutex` / `WaitForSingleObject`) and `RWLock` implementations on some platforms enter the kernel even when uncontended. Select a lock primitive with care.

The problems start as soon as multiple threads contend for the lock:

* **Lock convoys:** Thread A releases the mutex and the kernel wakes Thread B. Before Thread B runs, Thread C acquires the mutex. Threads wake up, fail to acquire the lock, and go back to sleep while throughput drops sharply.
* **OS preemption inside the critical section:** The kernel can pause the thread that holds the mutex at any instruction. While that thread waits to run again, every other worker thread stalls at the mutex. Free CPU cores sit idle.
* **False sharing:** If `lock` and `queue` share one cache line, an atomic RMW on `lock` from another thread invalidates that line. The owner then stalls while it updates `head` and `tail`.

A mutex-guarded queue is still a good fit when tasks are large and the queue sees few operations per millisecond. For fine-grained tasks that finish in microseconds or less, the lock itself becomes the bottleneck.

## Lock-free SPSC and bounded ring buffers

To remove the mutex, we can start with the simplest concurrent case: one producer thread and one consumer thread. This is a single-producer, single-consumer (SPSC) queue.

A bounded ring buffer stores entries in a fixed array with a power-of-two capacity. Two monotonic unsigned counters track the state:

* `tail` counts the total items that the producer wrote.
* `head` counts the total items that the consumer read.

Because the capacity is a power of two, `index & (Capacity - 1U)` wraps into the array without a modulo instruction. With monotonic unsigned counters, `tail - head` gives the exact item count even after `tail` wraps past the maximum integer value back to `0U`. Unsigned subtraction wraps modulo the counter range (`2^32` for `uint32_t`, or `2^64` for a 64-bit `size_t`). As long as `Capacity` is strictly smaller than that range, `0U` (empty) and `Capacity` (full) never alias, so the queue does not waste a slot. A 64-bit `size_t` keeps `Capacity` far below the limit. It also leaves room if code later takes a signed difference, which requires `Capacity` to stay below half of the range.

```cpp
inline constexpr size_t k_min_false_sharing_size = 128U;
inline constexpr size_t k_false_sharing_size =
    std::hardware_destructive_interference_size > k_min_false_sharing_size
        ? std::hardware_destructive_interference_size
        : k_min_false_sharing_size;

template <typename T, size_t Capacity>
struct spsc_ring_t
{
    static_assert((Capacity >= 2U) && ((Capacity & (Capacity - 1U)) == 0U),
                  "Capacity must be a power of two >= 2");

    static constexpr size_t k_mask = Capacity - 1U;

    // Consumer cache line: only the consumer writes head and cached_tail.
    alignas(k_false_sharing_size) std::atomic<size_t> head{0U};
    size_t cached_tail = 0U;

    // Producer cache line: only the producer writes tail and cached_head.
    alignas(k_false_sharing_size) std::atomic<size_t> tail{0U};
    size_t cached_head = 0U;

    alignas(k_false_sharing_size) T slots[Capacity];

    bool try_push(const T& value)
    {
        const size_t t = tail.load(std::memory_order_relaxed);
        if ((t - cached_head) == Capacity)
        {
            // Refresh cached_head only when the queue looks full.
            cached_head = head.load(std::memory_order_acquire);
            if ((t - cached_head) == Capacity)
                return false;
        }

        slots[t & k_mask] = value;
        tail.store(t + 1U, std::memory_order_release);
        return true;
    }

    bool try_pop(T& out)
    {
        const size_t h = head.load(std::memory_order_relaxed);
        if (h == cached_tail)
        {
            // Refresh cached_tail only when the queue looks empty.
            cached_tail = tail.load(std::memory_order_acquire);
            if (h == cached_tail)
                return false;
        }

        out = slots[h & k_mask];
        head.store(h + 1U, std::memory_order_release);
        return true;
    }
};
```

![Diagram of spsc_ring_t with the consumer cache line (head and cached_tail) and producer cache line (tail and cached_head) separated by padding above the ring buffer slots](/public/task_scheduling/spsc_ring_cache_lines.png){: width="1280" height="640"}

Look closely at the three design choices that make `spsc_ring_t` fast:

1. **Separate cache lines:** `alignas(k_false_sharing_size)` puts `head` and `tail` on distinct cache-line regions. `k_false_sharing_size` takes [`std::hardware_destructive_interference_size`](https://en.cppreference.com/w/cpp/thread/hardware_destructive_interference_size) (from `<new>` in C++17) with a **128-byte** floor. That is the same constant that [Joblet](https://github.com/nfrechette/joblet/blob/main/docs/details/cache_line_padding.md) uses. Only the producer writes `tail`, and only the consumer writes `head`.
   - **Why pad wider than one cache line?** Hardware prefetchers often fetch adjacent cache lines as a pair. On x86-64, a coherence line is **64 bytes**. The adjacent-line prefetcher pulls in the adjacent 64-byte line with it, so two writers interfere at **128-byte** granularity. Yet several x86-64 toolchains (such as MSVC and `clang-cl` on Zen+) set `std::hardware_destructive_interference_size` to **64**. The **128-byte** floor covers the most common hardware (64-byte lines with adjacent prefetch on x86-64) and does not rely on the toolchain constant.
   - **Apple Silicon:** The coherence line is **128 bytes**, and Apple Clang sets `std::hardware_destructive_interference_size` to **256 bytes** (twice the cache line). With Apple Clang, `k_false_sharing_size` becomes **256**. A regular Clang or GCC build that targets Arm64 can report a smaller value. In that case, **128 bytes** may not cover adjacent prefetch on Apple Silicon.
2. **Cached peer indices:** The producer keeps a local `cached_head`, and the consumer keeps a local `cached_tail`. Neither thread reads the other thread's cache line unless the queue appears full or empty.
3. **Zero read-modify-write instructions:** Every access is a plain atomic load or store. There is no `fetch_add` and no compare-exchange loop.

Why is `acquire`/`release` memory order sufficient here?

* In `try_push`, the producer writes `slots[t & k_mask]` before it stores `t + 1U` with `std::memory_order_release`. That release store ensures that the slot write is visible before the `tail` update.
* In `try_pop`, the consumer loads `tail` with `std::memory_order_acquire` before it reads `slots[h & k_mask]`. When the consumer observes the new `tail`, it also observes the data that the producer wrote into that slot.
* In reverse, `head.store(..., release)` ensures that the consumer finishes its read before the producer reuses the slot after `head.load(acquire)`.
* Each thread loads its own index with `std::memory_order_relaxed` because no other thread modifies it.

On x86-64, these `acquire` loads and `release` stores compile to regular `mov` instructions. On Arm64, they compile to `ldar` and `stlr` instructions without a full barrier.

*Side note: An SPSC ring buffer is also wait-free on `try_push` and `try_pop`. Each call executes a bounded number of instructions and never loops while it waits for another thread.*

## MPSC and MPMC queues

Most task schedulers cannot use SPSC alone. Multiple producer threads submit work, and multiple worker threads pop work. That requires a multi-producer, single-consumer (MPSC) or multi-producer, multi-consumer (MPMC) queue.

Once two or more producers share `tail`, a relaxed load followed by a store is no longer safe. Both producers can read the same `tail`, write to the same slot, and overwrite each other. To claim distinct slots, threads must use atomic read-modify-write (RMW) operations such as `fetch_add` or `compare_exchange_weak`.

Three MPMC designs appear often in practice.

### Bounded MPMC ring buffers

A bounded MPMC ring buffer avoids heap allocation, as in SPSC. The common design ([Dmitry Vyukov](http://www.1024cores.net/home/lock-free-algorithms/queues/bounded-mpmc-queue) popularized it) adds one atomic sequence counter to each slot:

```cpp
template <typename T, size_t Capacity>
struct mpmc_ring_t
{
    static_assert((Capacity >= 2U) && ((Capacity & (Capacity - 1U)) == 0U),
                  "Capacity must be a power of two >= 2");

    static constexpr size_t k_mask = Capacity - 1U;

    struct slot_t
    {
        std::atomic<size_t> seq;
        T data;
    };

    alignas(k_false_sharing_size) std::atomic<size_t> head{0U};
    alignas(k_false_sharing_size) std::atomic<size_t> tail{0U};
    alignas(k_false_sharing_size) slot_t slots[Capacity];

    mpmc_ring_t()
    {
        for (size_t i = 0U; i < Capacity; ++i)
            slots[i].seq.store(i, std::memory_order_relaxed);
    }

    bool try_push(const T& value)
    {
        size_t pos = tail.load(std::memory_order_relaxed);
        for (;;)
        {
            slot_t& slot = slots[pos & k_mask];
            const size_t seq = slot.seq.load(std::memory_order_acquire);
            const ptrdiff_t diff = static_cast<ptrdiff_t>(seq - pos);

            if (diff == 0)
            {
                // Slot is ready for this lap: try to claim pos.
                // On CAS failure, pos updates to the latest tail and the loop retries.
                if (tail.compare_exchange_weak(pos, pos + 1U,
                                               std::memory_order_relaxed))
                {
                    slot.data = value;
                    // Publish the item to consumers with seq = pos + 1U.
                    slot.seq.store(pos + 1U, std::memory_order_release);
                    return true;
                }
            }
            else if (diff < 0)
            {
                // seq lags behind pos: queue is full, or a consumer stalled on this slot.
                return false;
            }
            else
            {
                // Another producer already claimed pos and advanced seq; reload tail.
                pos = tail.load(std::memory_order_relaxed);
            }
        }
    }

    bool try_pop(T& out)
    {
        size_t pos = head.load(std::memory_order_relaxed);
        for (;;)
        {
            slot_t& slot = slots[pos & k_mask];
            const size_t seq = slot.seq.load(std::memory_order_acquire);
            const ptrdiff_t diff = static_cast<ptrdiff_t>(seq - (pos + 1U));

            if (diff == 0)
            {
                // Slot holds the item for pos: try to claim pos.
                // On CAS failure, pos updates to the latest head and the loop retries.
                if (head.compare_exchange_weak(pos, pos + 1U,
                                               std::memory_order_relaxed))
                {
                    out = slot.data;
                    // Free the slot for the next lap of producers.
                    slot.seq.store(pos + Capacity, std::memory_order_release);
                    return true;
                }
            }
            else if (diff < 0)
            {
                // seq lags behind pos + 1U: queue is empty, or a producer stalled on this slot.
                return false;
            }
            else
            {
                // Another consumer already claimed pos and advanced seq; reload head.
                pos = head.load(std::memory_order_relaxed);
            }
        }
    }
};
```

Each slot advances through a clear state machine:

* At initialization, slot `i` has `seq == i`.
* A producer checks whether `seq == pos`. If it matches, the producer claims `pos` with a CAS on `tail`, writes `slot.data`, and publishes `seq = pos + 1U` with `release`.
* A consumer checks whether `seq == pos + 1U`. If it matches, the consumer claims `pos` with a CAS on `head` and reads `slot.data`. It then publishes `seq = pos + Capacity` with `release` so that the next producer can reuse the slot.

This design uses no OS locks and returns `false` instead of a spin-wait when a stalled thread blocks a slot, but it has real costs. First, every push and pop touches both a global index (`tail` or `head`) and the slot's cache line. Small `slot_t` entries (**16 bytes** when `T` is a 64-bit pointer) share a cache line, which adds false sharing between adjacent slots. Second, the OS can preempt a producer after its CAS on `tail` succeeds and before it stores `seq = pos + 1U`. Consumers cannot pass that slot until the producer resumes, even if later slots already hold data.

### Unbounded linked MPMC queues

If you do not know the maximum queue depth in advance, a bounded ring buffer has two choices. It must fail on `try_push` or fall back to an overflow path. Unbounded queues solve that with dynamic memory.

The classic lock-free linked queue is the [**Michael-Scott queue**](https://www.cs.rochester.edu/u/scott/papers/1996_PODC_queues.pdf). It keeps a dummy sentinel node, an atomic `head`, and an atomic `tail`. Enqueue takes two CAS steps:

1. Link the new node onto `tail->next`.
2. Advance `tail` to point to the new node.

The OS can preempt a thread between step 1 and step 2. Every thread that sees `tail->next != nullptr` therefore helps advance `tail` before it retries its own operation. That cooperation guarantees system-wide forward progress.

Per-node allocation and pointer hops hurt cache locality, so production libraries often group items into fixed-size blocks. Segmented queues (such as [`tbb::concurrent_queue`](https://spec.oneapi.io/versions/latest/elements/oneTBB/source/containers/concurrent_queue.html) in oneTBB) link arrays of items instead of single nodes. That reduces allocator traffic and spreads contention across multiple sub-queues inside the same container. Each push and pop still takes a ticket from a shared counter before it routes to a sub-queue, which keeps endpoint contention high. Note also that `tbb::concurrent_queue` uses internal ticket spin-waits inside each sub-queue rather than pure lock-free CAS, so heavy contention triggers backoff yields.

### The ABA problem and memory reclamation

Linked lock-free queues introduce two hazards that do not exist in a fixed ring buffer:

* **The ABA problem:** Suppose a Michael-Scott queue holds dummy node `D1` (`0x100`), then `N1` (`0x200`), then `N2` (`0x300`). Thread A reads `head == 0x100` and `next = 0x200`, then the OS preempts it before its CAS. Thread B dequeues `N1` (frees `0x100`) and `N2` (frees `0x200`), then enqueues `M1` at reused address `0x100`. Thread B dequeues `M1` (so `head` points to `0x100` again) and enqueues `M2` (`0x400`). Thread A wakes up and runs `compare_exchange(head, 0x100, 0x200)`. Because `head` equals `0x100` again, the CAS succeeds, points `head` at freed node `0x200`, and loses `M2`.
* **Safe memory reclamation:** Thread A cannot even read `D1->next` safely if Thread B might dequeue and `delete D1` at the exact same moment. In C++, there is no built-in garbage collector to keep `D1` alive until Thread A finishes its read.

![Three-step timeline diagram of the ABA problem in a Michael-Scott FIFO queue: Thread B drains and refills the queue to reuse address 0x100 at head, so Thread A's CAS points head at freed memory 0x200](/public/task_scheduling/aba_problem.png){: width="1280" height="640"}

Libraries address these hazards in one of several ways:

* **Tagged pointers:** Pair each pointer with a monotonic version counter (with double-width CAS or unused high address bits). This fixes ABA on the CAS, but it does not keep `D1->next` mapped against use-after-free.
* **[Hazard pointers](https://doi.org/10.1109/TPDS.2004.8):** Each thread publishes the node addresses that it currently reads in a small array. A thread defers `delete` on a popped node until no hazard pointer lists it, which prevents both ABA and use-after-free.
* **Epoch-based reclamation (EBR):** Threads advance through global epochs. A thread frees retired nodes only after every thread passes the epoch of the unlink. That prevents both ABA and use-after-free.
* **Intrusive caller-owned storage:** Require the caller to own the node lifetime. This removes dynamic allocation from the queue. It also avoids both hazards when the caller defers node reuse until no thread can reach the node.

All of these solutions add extra instructions, atomic writes, or deferred-free state on top of the queue operations.

## Why cache-line transfers limit throughput

By instruction count, a lock-free `fetch_add` or `compare_exchange` looks tiny -- only one or two instructions. On a multi-core CPU, instruction count is almost never the bottleneck for a shared queue. **Cache-line ownership** is.

Modern CPUs keep per-core caches coherent with a protocol such as MESI (or MOESI). For a full treatment of caches and coherence, see Ulrich Drepper's [*What Every Programmer Should Know About Memory*](https://people.freebsd.org/~lstewart/articles/cpumemory.pdf). Each cache line sits in one of four primary states on each core:

* **Modified (M):** This core holds the only valid copy, and it has written new data that is not yet in main memory.
* **Exclusive (E):** This core holds the only valid copy, and it matches main memory.
* **Shared (S):** Multiple cores hold clean, read-only copies of the line.
* **Invalid (I):** This core's copy is stale and the core cannot read it.

![Diagram of MESI cache coherence with the Modified, Exclusive, Shared, and Invalid states on the left, and two cores that transfer the tail cache line between M and I on every CAS on the right](/public/task_scheduling/mesi_coherence.png){: width="1280" height="640"}

Reads from a line in **Shared** state are fast because every core can keep its own copy at the same time. Writes are completely different. Before a write or an atomic RMW (`fetch_add`, `compare_exchange`), the hardware must acquire **exclusive ownership** (Modified state). It sends an invalidation message to every other core that holds the line, waits for acknowledgments, and transfers the line over the interconnect.

That transfer cost grows rapidly with physical distance on the chip:

* **Same L3 cluster (cores that share one L3 cache, such as an AMD CCX or an Apple cluster):** Tens of cycles per ownership handoff.
* **Cross-cluster or cross-die (for example, between AMD CCDs or Apple P/E clusters):** Often a hundred cycles or more.
* **Cross-socket (multi-socket servers):** Hundreds of cycles across the inter-socket link.

Now look at what happens to an MPMC queue under load:

* In `mpmc_ring_t`, every producer executes a CAS on `tail`. Even if **32** cores have completely independent tasks, they all contend for exclusive ownership of the single cache line that holds `tail`.
* Every consumer executes a CAS on `head`. Again, all **32** cores serialize on one cache line.
* When a `compare_exchange_weak` fails, the core reloads the cache line into Shared state. It then tries another write to pull the line back to Modified state. That retry storm wastes interconnect bandwidth and does zero useful work.
* `alignas(k_false_sharing_size)` between `head` and `tail` stops collisions between producers and consumers. **It cannot stop collisions between producers or between consumers.**

Under heavy contention, a lock-free queue can be **slower** than a default `std::mutex` queue. The mutex queue parks threads that wait and avoids repeated writes to one cache line. No matter how few instructions the fast path has, a single shared cache line sets a hard limit on total operations per second.

We can see this collapse directly in the [Joblet benchmark suite](https://github.com/nfrechette/joblet/blob/main/docs/benchmarks/scaling.md#one-producer-n-consumers). One producer fills a batch of items, and then N consumers drain that single shared `tbb::concurrent_queue` together. That pattern shows up often in real applications: a main or render thread submits a task graph, pushes all tasks with no unsatisfied dependencies in bulk, and lets idle workers drain that initial burst while follow-up work unlocks. It is not the only workload (steady-state local work favors per-thread queues), but it happens at the start of nearly every frame or fan-out phase. With **1** consumer, the queue delivers **97.8M** ops/s on Apple M1 Max and **97.2M** ops/s on AMD Zen+. As soon as a **second** consumer joins, M1 Max collapses to **15.6M** ops/s (**6.3x** slower). On Zen+, throughput drops to **24.7M** ops/s (**3.9x** slower). By **7** consumers on M1 Max, it drops **25.1x** to **3.9M** ops/s. By **31** consumers on Zen+ (**32** threads total), it drops **12.7x** to **7.64M** ops/s. In one collapsed round at **31** consumers on Windows, it drops even further to **0.029M** ops/s. TBB's internal ticket backoff calls `SwitchToThread` (`NtDelayExecution`) repeatedly and leaves consumers off-CPU while they wait on other consumers.

![Side-by-side bar chart of a single shared tbb::concurrent_queue under 1 producer and N consumers on Apple M1 Max (97.8M to 3.9M ops/s) and AMD Zen+ 2950X (97.2M to 7.64M ops/s)](/public/task_scheduling/shared_queue_1p_nc.png){: width="1280" height="640"}

## Work-steal deques (Chase-Lev)

If a single shared queue serializes all threads on `head` and `tail`, the next step is to give each thread its own queue. A widely used data structure for that role is the [**Chase-Lev work-steal deque**](https://doi.org/10.1145/1073970.1073974) (double-ended queue).

A Chase-Lev deque splits ownership asymmetrically:

* **One owner thread** pushes and pops from the `bottom` end in **LIFO** (stack) order.
* **Thief threads** steal from the `top` end in **FIFO** order when their own deque is empty.

For fork/join workloads, this matches both the hardware and the algorithm. When a task spawns child tasks, the owner pushes them to `bottom`. It then pops the newest one while its data stays hot in L1 cache. Meanwhile, idle thieves steal the oldest tasks from `top`, which tend to sit higher in the task tree and carry more work.

![Diagram of a Chase-Lev work-steal deque: thieves steal FIFO from top with CAS, the owner pushes and pops LIFO at bottom without CAS when t < b, with summaries for all three operations](/public/task_scheduling/chase_lev_deque.png){: width="1280" height="640"}

Here is a simplified fixed-capacity sketch that follows the memory-order proof from Le et al. (2013), [*Correct and Efficient Work-Stealing for Weak Memory Models*](https://www.di.ens.fr/~zappa/readings/ppopp13.pdf):

```cpp
template <typename T, size_t Capacity>
struct chase_lev_deque_t
{
    static_assert((Capacity >= 2U) && ((Capacity & (Capacity - 1U)) == 0U),
                  "Capacity must be a power of two >= 2");

    static constexpr int64_t k_mask = static_cast<int64_t>(Capacity - 1U);

    alignas(k_false_sharing_size) std::atomic<int64_t> top{0};
    alignas(k_false_sharing_size) std::atomic<int64_t> bottom{0};
    alignas(k_false_sharing_size) std::atomic<T> buffer[Capacity];

    // Only the owner thread calls this function.
    bool try_push(T item)
    {
        const int64_t b = bottom.load(std::memory_order_relaxed);
        // Acquire top to check fullness and synchronize slot reuse with thieves.
        const int64_t t = top.load(std::memory_order_acquire);
        if ((b - t) >= static_cast<int64_t>(Capacity))
            return false; // Full: do not overwrite live slots.

        buffer[b & k_mask].store(item, std::memory_order_relaxed);
        // Make the slot write visible before bottom advances for thieves.
        std::atomic_thread_fence(std::memory_order_release);
        bottom.store(b + 1, std::memory_order_relaxed);
        return true;
    }

    // Only the owner thread calls this function.
    bool try_pop(T& out)
    {
        const int64_t b = bottom.load(std::memory_order_relaxed) - 1;
        bottom.store(b, std::memory_order_relaxed);
        // Keep the bottom store ordered before the top load below.
        std::atomic_thread_fence(std::memory_order_seq_cst);
        int64_t t = top.load(std::memory_order_relaxed);

        if (t <= b)
        {
            // At least one item exists; read the newest one (LIFO).
            const T item = buffer[b & k_mask].load(std::memory_order_relaxed);
            if (t == b)
            {
                // Last item in the deque: race with thieves on top.
                const bool won = top.compare_exchange_strong(t, t + 1,
                                                             std::memory_order_seq_cst,
                                                             std::memory_order_relaxed);
                // Restore bottom so the deque reads empty whether we won or lost.
                bottom.store(b + 1, std::memory_order_relaxed);
                if (!won)
                    return false; // A thief claimed the last item.
            }
            // If t < b, two or more items existed: no CAS needed.
            out = item;
            return true;
        }

        // Deque was empty (t > b): restore bottom to its original value.
        bottom.store(b + 1, std::memory_order_relaxed);
        return false; // Empty
    }

    // Any thief thread can call this function.
    bool try_steal(T& out)
    {
        int64_t t = top.load(std::memory_order_acquire);
        // Keep the top load ordered before the bottom load below.
        std::atomic_thread_fence(std::memory_order_seq_cst);
        const int64_t b = bottom.load(std::memory_order_acquire);

        if (t < b)
        {
            // At least one item exists; read the oldest one (FIFO) speculatively.
            // If the CAS below fails, discard item.
            const T item = buffer[t & k_mask].load(std::memory_order_relaxed);
            if (!top.compare_exchange_strong(t, t + 1,
                                             std::memory_order_seq_cst,
                                             std::memory_order_relaxed))
                return false; // Lost race to another thief or the owner.
            out = item;
            return true;
        }

        // Deque appeared empty (t >= b).
        return false; // Empty
    }
};
```

Look at why this deque stays fast when local work is plentiful:

* `try_push` loads `top` with `acquire` to check fullness and synchronize slot reuse with thieves. It then writes to `buffer` and publishes `bottom + 1` with a `release` fence and **zero** atomic RMW instructions.
* `top` and `bottom` use signed `int64_t` instead of `size_t`. On an empty deque (`top == 0`, `bottom == 0`), `try_pop` computes `b = bottom - 1 = -1` so `t <= b` is `false`. Unsigned `0U - 1U` would wrap to `SIZE_MAX` and break that check.
* `try_pop` decrements `bottom` and checks `top`. As long as two or more items remain (`t < b`), the owner pops locally with **zero** CAS instructions.
* Only when **1** item remains (`t == b`) does the owner execute a CAS on `top` to break a possible tie with a thief.
* `buffer` holds `std::atomic<T>` slots (typically a task pointer). That avoids a C++ data race if a thief reads speculatively while the owner pops and overwrites the slot.

*Side note: A production Chase-Lev deque also grows dynamically. When the array fills up, the owner allocates a double-size array and copies the live entries. It then swaps an atomic array pointer and keeps old arrays in a retired list until no thief can still read them.*

Chase-Lev is not free, however:

* `try_pop` still executes a `std::memory_order_seq_cst` fence on every pop. That fence ensures that the CPU does not move the load of `top` ahead of the store to `bottom` (store-load order). Without it, even on x86-64, a thief can miss the owner's decrement of `bottom` while the owner misses the thief's increment of `top`.
* When thieves attempt to steal, `top` bounces across cores like `head` in an MPMC queue. When a deque holds only a few items, thieves frequently lose the CAS and retry elsewhere. (Production code often returns a three-state `ok` / `empty` / `abort` value so callers can separate contention from an empty deque.)
* **When a deque drops FIFO, it sacrifices fairness:** Chase-Lev reduces contention when steals are occasional. It lets the owner pop LIFO at `bottom` while thieves steal FIFO from `top`. That split keeps the owner off the contended `top` line, **but the structure is no longer FIFO and no longer fair.** If resident tasks push follow-up work onto their own deque repeatedly, older tasks sit at `top` and can starve until a thief takes them. Chase-Lev gives you **no built-in tool** to enforce fairness, so the scheduler must add a separate mechanism outside the deque.

You do not strictly have to modify the deque itself to restore fairness, because `try_steal()` already exposes the oldest item at `top`. For example, the owner can call `try_steal()` on its own deque after every `N` local pops. It can also limit how many times a resident task re-pushes to `bottom`. Alternatively, the scheduler can route starvation-sensitive work into a separate FIFO side queue (as oneTBB does with its FIFO `task_stream`). Each option gives up part of what makes Chase-Lev fast. Either the owner pays a CAS on the contended `top` cache line, or the runtime maintains a second structure outside the deque.

I measured `mutex_queue_t`, `mpmc_ring_t`, and `chase_lev_deque_t` on an Apple M1 Max with a persistent consumer pool. Each run used `task_t*` with `Capacity = 4096` and drained **500** batches of **2048** items (best of **3** rounds, `k_false_sharing_size = 256` bytes):

![Grouped bar chart that compares mutex_queue, mpmc_ring, and chase_lev try_steal on Apple M1 Max across 1 to 7 consumers, with a callout for Chase-Lev owner try_pop at 772.3 M ops/s](/public/task_scheduling/queue_compare_m1_max.png){: width="1280" height="640"}

* With **1** consumer and no thieves, the owner's local `try_pop` reaches **772.3M** ops/s. That is **7.8x** faster than a single thief that steals from `top` (**99.2M** ops/s).
* With **1** consumer, `mpmc_ring_t` leads at **242.4M** ops/s because it avoids both the mutex lock and the `seq_cst` fence on `try_steal`.
* From **2** to **7** consumers, **`mutex_queue_t` beats both lock-free designs**. At **7** consumers, it reaches **24.6M** vs **4.1M** and **4.2M** ops/s (**5.8x to 6.0x** faster). `mutex_queue_t` still drops **4.4x** from **109.3M** to **24.6M** ops/s. Both lock-free structures serialize on one cache line and waste bandwidth on failed CAS retries. On macOS, a default `std::mutex` lets one thread re-acquire the lock ahead of threads that wait and parks idle threads. That unfair re-acquisition avoids lock convoys on tiny pops. One consumer can then pop a burst of items in L1 cache without a cache-line transfer across **6** other cores on each pop. Longer critical sections or OS preemption still stall workers.

## Key takeaways

Every limit in this post shows up directly in the design of [Joblet]({% post_url 2026-12-19-introducing_joblet %}):

* **Cache-line contention beats instruction count:** To replace a mutex with a CAS loop is not enough. From **2** to **7** consumers on M1 Max, `mutex_queue_t` beat both lock-free designs because it avoided retry storms. A scalable structure must reduce shared-line contention itself. That is why Joblet partitions work across subtrees and enforces `k_false_sharing_size` with a **128-byte** floor.
* **Strict FIFO and LIFO force every thread through one endpoint:** Both `head` and `tail` (and `top` on a deque) become hot contention points. Joblet drops both FIFO and LIFO order and tracks ready work with hierarchical **64-bit** bitmasks instead.
* **Linked queues pay for allocation, ABA, and reclamation:** Joblet uses intrusive, caller-owned `joblet_t` handles with zero heap allocation on the hot path. Its hot path indexes fixed slots with bitmasks rather than pointer-CAS linked lists, and its cold spill path drains with a single `exchange`. That avoids tagged pointers, hazard pointers, and epoch-based reclamation.
* **One-item steal collapses under 1P:NC handoff:** At **7** consumers on M1 Max, `mpmc_ring_t` (**4.1M**), `chase_lev_deque_t` steal (**4.2M**), and `tbb::concurrent_queue` (**3.9M** ops/s) hit the same floor. Joblet uses bulk steal to move up to **32** items in one RMW. That breaks the consumer convoy.

Once we know how each queue behaves under contention, the trade-offs of a full scheduler become clear. In the next post, we assemble these components into three real-world designs. They are a single shared queue, per-thread queues with neighbor steal (as in ClickHouse Silk), and work-steal task pools (as in oneTBB).
