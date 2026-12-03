.. _wasm workers section:

================
Wasm Workers API
================

The Wasm Workers API enables C/C++ code to leverage Web Workers and shared
WebAssembly.Memory (SharedArrayBuffer) to build multithreaded programs
via a direct web-like programming API.

Quick Example
=============

.. code-block:: cpp

  #include <emscripten/wasm_worker.h>
  #include <stdio.h>

  void run_in_worker()
  {
    printf("Hello from Wasm Worker!\n");
  }

  int main()
  {
    emscripten_wasm_worker_t worker = emscripten_malloc_wasm_worker(/*stackSize: */4096);
    emscripten_wasm_worker_post_function_v(worker, run_in_worker);
  }

Build the code by passing the Emscripten flag ``-sWASM_WORKERS`` at both
compile and link steps. The example code creates a new Worker on the main
browser thread, which shares the same WebAssembly.Module and WebAssembly.Memory
object. Then a ``postMessage()`` is passed to the Worker to ask it to execute
the function ``run_in_worker()`` to print a string.

To explicitly control the memory allocation placement when creating a worker,
use the ``emscripten_create_wasm_worker()`` function. This function takes a
region of memory that must be large enough to hold both the stack and the TLS
data for the worker.  You can use ``__builtin_wasm_tls_size()`` to find out at
runtime how much space is required for the program's TLS data.

Introduction
============

In WebAssembly programs, the Memory object that contains the application state
can be shared across multiple Workers. This enables direct, high performance
(and if explicit care is not taken, racy!) access to synchronously share data
state between multiple Workers (shared state multithreading).

Emscripten supports two multithreading APIs to leverage this web feature:
 - POSIX Threads (Pthreads) API, and
 - Wasm Workers API.

The Pthreads API has a long history with native C programming and the POSIX
standard, while Wasm Workers API is unique to Emscripten compiler only.

These two APIs provide largely the same feature set, but have important
differences, which this documentation seeks to explain to help decide which API
one should target.

Pthreads vs Wasm Workers: Which One to Use?
===========================================

The intended audience and use cases of these two multithreading APIs are
slightly different.

The focus on Pthreads API is on portability and cross-platform compatibility.
This API is best used in scenarios where portability is most important, e.g.
when a codebase is cross-compiled to multiple platforms, like building both a
native Linux x64 executable and an Emscripten WebAssembly based web site.

Pthreads API in Emscripten seeks to carefully emulate compatibility and the
features that the native Pthreads platforms already provide. This helps porting
large C/C++ codebases over to WebAssembly.

Wasm Workers API, on the other hand, seeks to provide a direct mapping to the
web multithreading primitives as they exist on the web. If an application only
targets WebAssembly and portability is not a concern, using Wasm Workers offers
smaller minimal code size, fewer runtime globals and static data, and explicit
caller-controlled stack and TLS allocation.

However, the performance and overhead trade-offs are nuanced. The Pthreads API
was designed for synchronous C/C++ code, whereas Web Workers are designed for
asynchronous JavaScript, and Emscripten's Pthreads runtime includes several
optimizations (such as Worker pooling, C-side proxying queues with coalesced
wakeups, and waiter-checked mutex unlocks) that often match or outperform Wasm
Workers in practice.

Pthreads and Wasm Workers share several similarities:

 * Both can use emscripten_atomic_* Atomics API,
 * Both can use emscripten_futex_wait/wake API,
 * Both can use GCC __sync_* Atomics API,
 * Both can use C11 and C++11 Atomics APIs,
 * Both types of threads have a local stack.
 * Both types of threads have thread-local storage (TLS) support via
   ``thread_local`` (C++11), ``_Thread_local`` (C11) and ``__thread`` (GNU11)
   keywords.
 * Both types of threads support TLS via explicitly linked in Wasm globals (see
   ``test/wasm_worker/wasm_worker_tls_wasm_assembly.c/.S`` for example code)
 * Both types of threads have a concept of a thread ID (``pthread_self()`` for
   pthreads, ``emscripten_wasm_worker_self_id()`` for Wasm
   Workers).  ``gettid()`` works in both contexts so is more portable.
 * Both types of threads can perform an event-based and an infinite loop
   programming model.
 * Both can use ``EM_ASM`` and ``EM_JS`` API to execute JS code on the calling
   thread.
 * Both can call out to JS library functions (linked in with ``--js-library``
   directive) to execute JS code on the calling thread.
 * Neither pthreads nor Wasm Workers can be used in conjunction with
   ``-sSINGLE_FILE`` linker flag.

However, the differences are more notable.

C11 thread APIs are not available under Wasm Workers
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Because our C11 threading API is based on pthreads internally, these APIs are
not available under Wasm Workers.

Some standard C++ APIs are not available under Wasm Workers
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Some parts of the libc++ standard library are not available under Wasm Workers
because they depend on pthreads internally.  For example ``std::call_once``:
https://github.com/emscripten-core/emscripten/issues/26375.

Pthreads can proxy JS functions
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Only pthreads can use the ``MAIN_THREAD_EM_ASM*()`` and
``MAIN_THREAD_ASYNC_EM_ASM()`` functions and the ``foo__proxy: 'sync'/'async'``
proxying directive in JS libraries.

Wasm Workers on the other hand do not provide a built-in JS function proxying
facility. Invoking a function on another Wasm Worker or parent thread can be
done explicitly via the ``emscripten_wasm_worker_post_function_*()`` API, which
issues one JS ``postMessage()`` per call (with JS allocation overhead) and can
only target direct children or the parent thread.

If you need to synchronously wait for the posted function to finish from within
a Worker, use one of the ``emscripten_lock_*``, ``emscripten_semaphore_*``, or
``emscripten_condvar_*`` synchronization functions to sleep the calling thread
until the callee has finished the operation.

Pthreads have cancellation points
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

At the expense of performance and code size, pthreads implement a notion of
**POSIX cancellation points** (``pthread_cancel()``, ``pthread_testcancel()``).

Wasm Workers are lighter weight by omitting that concept.

Pthreads may start up synchronously - Wasm Workers always start asynchronously
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Creating new Workers can be slow. Spawning a Worker in JavaScript is an
asynchronous operation. In order to support synchronous pthread startup (for
applications that need it) and to improve thread startup performance, pthreads
are hosted in a cached Emscripten runtime managed Worker pool.

With the default ``-sPTHREAD_POOL_SIZE=0``, module startup latency is
comparable to Wasm Workers (~37--38 ms vs ~34 ms single-threaded in Node
v24.19.0), and exited pthread Workers return to ``PThread.unusedWorkers`` for
fast reuse (~0.06--0.23 ms per sequential ``pthread_create()``/``join()``).
Pre-populating the pool with ``-sPTHREAD_POOL_SIZE=N`` shifts Worker creation
to startup (e.g. ~96 ms in Node for 4 Workers) so even the first
``pthread_create()`` starts rapidly (~1--4 ms vs ~40--50 ms cold Worker
creation).

Wasm Workers omit built-in pooling, and as a result Wasm Workers always start up
asynchronously and recreating a Worker pays cold startup cost (~34--36 ms in
Node). If you need to detect when a Wasm Worker has started up, post a ping-pong
function and reply pair manually between the Worker and its creator. If you need
to dispatch work frequently without Worker creation latency, keep persistent
Wasm Workers alive (or manage a pool yourself) and pass messages to them
(~26--35 us/op in Node).

Pthread topology is flat - Wasm Workers are hierarchical
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

On the web, if a Worker spawns a child Worker of its own, it will create a
nested Worker hierarchy that the main thread cannot directly access. To sidestep
portability issues stemming from this kind of topology, pthreads flatten the
Worker creation chain under the hood so that only the main browser thread ever
spawns threads.

Wasm Workers do not implement this kind of topology flattening, and creating a
Wasm Worker in a Wasm Worker will produce a nested Worker hierarchy. If you need
to create Wasm Workers from within a Wasm Worker, consider which type of
hierarchy you would like, and if necessary, flatten the hierarchy manually by
posting the Worker creation over to the main thread yourself.

Note that support for nested Workers varies across browsers. As of 02/2022,
nested Workers are `not supported in Safari`_. See `here`_ for a polyfill.

Pthreads can use the Wasm Worker synchronization API
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The multithreading synchronization primitives declared in
``emscripten/threading_primitives.h`` (included by both
``emscripten/wasm_worker.h`` and ``emscripten/threading.h``) can be freely
invoked from within pthreads: ``emscripten_lock_*`` (sync, try, and busyspin
variants), ``emscripten_semaphore_*`` (sync and try variants), and
``emscripten_condvar_*`` (including ``emscripten_condvar_wait_async()``). The
JS-backed ``emscripten_lock_async_acquire()`` and
``emscripten_semaphore_async_acquire()`` functions require ``-sWASM_WORKERS``
(including hybrid mode).

Wasm Workers cannot use the pthread API, unless building in hybrid mode
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

By default, Wasm Workers cannot call any pthread APIs (``pthread_mutex_*``,
``pthread_cond_*``, ``pthread_self()``, etc.), since they lack the needed
thread metadata.

However, when building in **hybrid mode** (linking with both ``-sWASM_WORKERS``
and ``-pthread``), Wasm Workers are created with the additional metadata needed.
In this mode, Wasm Workers support a subset of the pthread API:

- ``pthread_self()`` and ``pthread_equal()``
- Thread Specific Data (TSD) via ``pthread_getspecific()`` and
  ``pthread_setspecific()``
- Thread synchronization APIs such as ``pthread_mutex_*`` and
  ``pthread_cond_*``.

APIs that manage the thread lifecycle (like ``pthread_create``,
``pthread_join``, ``pthread_detach``, ``pthread_cancel``) are still not
supported for Wasm Workers, even in hybrid mode.

Pthreads have a "thread main" function and exit handlers
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The startup/execution model of pthreads is to start up executing a given thread
entry point function. When that function exits, the pthread will also (by
default) quit, and the Worker hosting that pthread will return to the Worker
pool to wait for another thread to be created on it.

Wasm Workers instead implement the direct web-like model, where a newly created
Worker sits idle in its event loop, waiting for functions to be posted to it.
When those functions finish, the Worker will return to its event loop, waiting
to receive more functions (or worker scope web events) to execute. A Wasm
Worker will only quit with a call to
``emscripten_terminate_wasm_worker(worker_id)`` or
``emscripten_terminate_all_wasm_workers()``.

Pthreads allow registering thread exit cleanup via
``pthread_cleanup_push()``/``pthread_cleanup_pop()``,
``pthread_key_create()`` destructors, and C++ ``thread_local`` destructors
(as well as process-level ``atexit()`` handlers). Wasm Workers do not execute
thread cleanup handlers or TLS destructors when terminated.

Pthreads have a per-thread incoming proxy message queue, Wasm Workers do not
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

In order to enable flexible synchronous execution of code on other threads, and
to implement support APIs for example for MEMFS filesystem and Offscreen
Framebuffer (WebGL emulated from a Worker) features, the main browser thread and
each pthread have an intrusive per-thread mailbox in ``struct pthread`` (no
separate heap allocation per thread).

This enables user code to use the :ref:`proxying-h` API (``em_proxying_queue``,
``emscripten_proxy_async()``, ``emscripten_proxy_sync()``) as well as API
functions such as ``emscripten_sync_run_in_main_runtime_thread()``,
``emscripten_async_run_in_main_runtime_thread()``, and
``emscripten_dispatch_to_thread()`` from ``emscripten/threading.h`` to perform
proxied calls.

Wasm Workers do not provide a C proxying queue; task queues on pthreads batch
work in C linear memory and coalesce ``Atomics.notify`` / ``postMessage``
wakeups, whereas Wasm Workers' ``emscripten_wasm_worker_post_function_*()``
sends one JS ``postMessage()`` per call. In Node v24.19.0 benchmarks,
``emscripten_proxy_async()`` achieved ~31--45 us round-trip latency (vs
~58--66 us for ``emscripten_wasm_worker_post_function_*()``) and ~0.16--0.31
us/msg on 10k-message bursts (roughly an order of magnitude faster than
~2.3--3.8 us/msg for ``post_function_*()``). Raw shared-memory synchronization
(2-thread condvar, semaphore, or futex ping-pong) runs at the same speed in
both APIs (~17--29 us, dominated by ``Atomics.wait``/``notify``).

Pthreads synchronize wallclock times
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Another portability aiding emulation feature that Pthreads provide is that the
time values returned by ``emscripten_get_now()`` are synchronized to a common
time base across all threads by adding a per-thread cached
``performance.timeOrigin`` to ``performance.now()`` (which adds negligible
overhead, ~7 ns in Node: ~70 ns vs ~63 ns for ``emscripten_performance_now()``).

Wasm Workers omit this synchronization (both ``emscripten_get_now()`` and
``emscripten_performance_now()`` return the calling thread's
``performance.now()``), so avoid comparing resulting timestamps across Workers
without manually synchronizing them.

Input events API backproxies only to pthreads
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The multithreaded input API provided in ``emscripten/html5.h`` only works with
the pthread API. When calling any of the functions
``emscripten_set_*_callback_on_thread()``, one can choose the target pthread to
be the recipient of the received events.

With Wasm Workers, if desired, "backproxying" events from the main browser
thread to a Wasm Worker should be implemented manually e.g. by using the
``emscripten_wasm_worker_post_function_*()`` API family.

However note that backproxying input events has a drawback that it prevents
security sensitive operations, like fullscreen requests, pointer locking and
audio playback resuming, since handling the input event is detached from the
event callback context executing the initial operation.

Pthread vs emscripten_lock implementation differences
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The mutex implementation from ``pthread_mutex_*`` has a few different creation
options, one being a "recursive" mutex.

The lock implemented by ``emscripten_lock_*`` API is not recursive (and does not
provide an option).

Pthreads also offer a programming guard against a programming error that one
thread would not release a lock that is owned by another thread.
``emscripten_lock_*`` API does not track lock ownership.

In addition, ``pthread_mutex_unlock()`` only calls futex wake when waiters are
present, whereas ``emscripten_lock_release()`` unconditionally calls
``emscripten_atomic_notify()``. In Node v24.19.0 microbenchmarks, uncontended
``pthread_mutex_lock()``/``unlock()`` (~7.7 ns) and
``pthread_spin_lock()``/``unlock()`` (~5.0 ns) are roughly twice as fast as
``emscripten_lock_waitinf_acquire()``/``release()`` (~15--16 ns) and
``emscripten_lock_busyspin_waitinf_acquire()``/``release()`` (~13 ns). Under
contention, both rely on ``Atomics.wait``/``notify`` and perform equivalently.

Note also that on the main browser/Node thread (where ``Atomics.wait`` is not
supported), ``emscripten_futex_wait()`` busy-spins under both Pthreads and Wasm
Workers. Avoid holding an ``emscripten_lock`` across a main-thread futex wait
or spin-poll loop.

Memory requirements
^^^^^^^^^^^^^^^^^^^

Both ``-pthread`` and ``-sWASM_WORKERS`` currently fail to link with
``-sMALLOC=none``: the Wasm Workers startup code unconditionally calls
``emscripten_get_sbrk_ptr()`` to reserve main-thread TLS via ``sbrk``, and
Pthreads TLS initialization references ``emscripten_builtin_memalign()`` in
``_emscripten_tls_init()``. However, with the default allocator (``dlmalloc``),
a Wasm Workers build that uses ``emscripten_create_wasm_worker()`` instead of
``emscripten_malloc_wasm_worker()`` dead-code eliminates ``malloc``/``free``
entirely.

Key static and dynamic linear memory costs (wasm32):

- **Static overhead and main-thread startup:** Minimal Wasm Workers builds add
  2 Wasm globals (``__stack_pointer``, ``__self_id``) and ~23 B of static
  ``.data``/``.bss``, and advance ``*sbrk_ptr`` at startup by
  ``ROUND_UP(__builtin_wasm_tls_size(), max_align_t)`` (at least 16 B). Minimal
  Pthreads builds add 10 Wasm globals and ~1.6 KB of static ``.data``/``.bss``
  (including ``__main_pthread`` at 152 B and allocator/TSD state), and perform
  **0** dynamic allocations at main-thread startup because main-thread TLS is
  static in ``.tdata`` and the thread mailbox is embedded in
  ``__main_pthread``.
- **Per-worker linear memory:** With ``emscripten_create_wasm_worker()``, a Wasm
  Worker uses a caller-provided ``stack + TLS`` buffer (e.g. 4 KB total in
  static storage with zero ``malloc`` calls), or ``stackSize + TLS`` allocated
  by ``emscripten_malloc_wasm_worker()``. Note that memory allocated by
  ``emscripten_malloc_wasm_worker()`` is never freed, even after
  ``emscripten_terminate_wasm_worker()``. Pthreads performs a single
  ``malloc`` per ``pthread_create()`` (freed on ``pthread_join()`` or detached
  thread exit) covering ``struct pthread`` (152 B), TLS, optional TSD slots,
  stack (64 KB default via ``-sDEFAULT_PTHREAD_STACK_SIZE``), and a
  zero-initialized guard region (8 KB default, removable via
  ``pthread_attr_setguardsize(&attr, 0)`` since Wasm has no page protection).
  With a 4 KB stack and 0 B guard, a pthread block is ~4.8 KB (vs ~74.4 KB with
  default 64 KB stack + 8 KB guard).
- **Hidden TSD and proxying queues (Pthreads):** When ``pthread_key_create()``
  is linked (note that synchronous JS proxying currently pulls it in), each
  pthread allocates 512 B for TSD slots plus ~1 KB of static TSD arrays. User
  ``em_proxying_queue`` instances allocate ~1.6 KB on demand only when
  ``emscripten_proxy_*`` APIs are used.

Keep in mind that each live or pooled JS ``Worker`` also carries its own JS
engine context/heap and ``WebAssembly.Instance`` outside linear memory, which
usually outweighs a few KB of linear-memory difference.

Generated code size
^^^^^^^^^^^^^^^^^^^

Measured on wasm32 with ``-Oz --closure=1`` (relative to a ~3.05 KB
single-threaded empty ``main()``: 3,003 B JS + 48 B Wasm, ~1.55 KB gzipped):

- **Wasm Workers** (``-sWASM_WORKERS``): Adds ~1.7 KB for an empty ``main()``
  (~4.7 KB total, ~2.35 KB gz) and ~3.0 KB when spawning a worker with
  ``emscripten_create_wasm_worker()`` (~6.05 KB total: 4.9 KB JS + 1.1 KB Wasm,
  ~3.0 KB gz). Calling ``emscripten_malloc_wasm_worker()`` pulls in the
  allocator (~7.7 KB total with ``-sMALLOC=emmalloc``, or ~12.5 KB with default
  ``dlmalloc``). Under ``-sMINIMAL_RUNTIME=2``, a minimal Wasm Workers build is
  ~1.9 KB total (~1.3 KB gz), or ~3.1--4.1 KB when spawning a worker.
- **Pthreads** (``-pthread``): Adds ~14.5 KB with ``-sMALLOC=emmalloc``
  (~17.5 KB total: 6.4 KB JS + 11.2 KB Wasm, ~8.7 KB gz) or ~21.1 KB with
  default ``dlmalloc`` (~24.1 KB total: 6.4 KB JS + 17.8 KB Wasm, ~11.2 KB gz).
  Spawning a no-op pthread totals ~19.8 KB (``emmalloc``) or ~26.4 KB
  (``dlmalloc``), and ~16.3 KB under ``-sMINIMAL_RUNTIME=2 -sMALLOC=emmalloc``
  (~14.1 KB for empty ``main()``).

Switching ``-pthread`` from ``dlmalloc`` to ``-sMALLOC=emmalloc`` saves ~6.6 KB
of Wasm. Overall, minimal ``-pthread`` builds add roughly **13--20 KB**
(~6--9 KB gzipped) over static Wasm Workers, rather than hundreds of kilobytes.

API Differences
^^^^^^^^^^^^^^^

To further understand the different APIs available between Pthreads and Wasm
Workers, refer to the following table.

.. list-table::
   :header-rows: 1
   :widths: 20 40 40

   * - Feature
     - Pthreads
     - Wasm Workers
   * - Thread termination
     - Thread returns from entry function, calls ``pthread_exit(status)``, or
       another thread calls ``pthread_cancel()`` / ``pthread_kill()``
     - Worker cannot terminate itself, parent thread terminates by calling
       ``emscripten_terminate_wasm_worker(worker)``
   * - Thread stack
     - Specify in ``pthread_attr_t`` structure (default 64 KB + 8 KB guard).
     - Manage thread stack + TLS area explicitly with
       ``emscripten_create_wasm_worker()``, or automatically allocate stack+TLS
       area with ``emscripten_malloc_wasm_worker()`` API.
   * - Thread Local Storage (TLS)
     - Supported transparently.
     - Supported either explicitly with ``emscripten_create_wasm_worker()``,
       or automatically via ``emscripten_malloc_wasm_worker()`` API.
   * - Thread ID
     - Creating a pthread obtains its ID. Call ``pthread_self()`` to acquire ID
       of calling thread.
     - Creating a Worker obtains its ID. Call
       ``emscripten_wasm_worker_self_id()`` to acquire ID of calling thread. In
       hybrid mode, ``pthread_self()`` also works.
   * - High resolution timer
     - ``emscripten_get_now()`` (synchronized across threads) and
       ``emscripten_performance_now()``
     - ``emscripten_performance_now()`` and ``emscripten_get_now()`` (both
       per-thread)
   * - Synchronous blocking on main thread
     - Blocking primitives and ``emscripten_futex_wait()`` internally fall back
       to busy spin loops (unless ``-sALLOW_BLOCKING_ON_MAIN_THREAD=0``
       errors).
     - Explicit spin vs sleep vs async/try synchronization primitives
       (``emscripten_futex_wait()`` still busy-spins on the main thread).
   * - Futex API
     - ``emscripten_futex_wait()``, ``emscripten_futex_wake()`` in
       ``emscripten/threading_primitives.h``, and
       ``emscripten_atomic_wait_u32()``, ``emscripten_atomic_wait_u64()``,
       ``emscripten_atomic_notify()`` in ``emscripten/atomic.h``
     - Same as Pthreads
   * - Asynchronous futex wait
     - ``emscripten_atomic_wait_async()``, ``emscripten_condvar_wait_async()``.
       However these are a difficult footgun, read
       `WebAssembly/threads issue #176`_
     - ``emscripten_atomic_wait_async()``, ``emscripten_condvar_wait_async()``,
       ``emscripten_lock_async_acquire()``,
       ``emscripten_semaphore_async_acquire()``. Same
       `WebAssembly/threads issue #176`_ caveat applies.
   * - C/C++ Function Proxying
     - ``emscripten/proxying.h`` and ``emscripten/threading.h`` APIs for
       proxying function calls to other threads.
     - Use ``emscripten_wasm_worker_post_function_*()`` API to message functions
       to other threads. These messages follow event queue semantics rather
       than proxy queue semantics.
   * - Build flags
     - Compile and link with ``-pthread``
     - Compile and link with ``-sWASM_WORKERS``
   * - Preprocessor directives
     - ``__EMSCRIPTEN_SHARED_MEMORY__=1`` and ``__EMSCRIPTEN_PTHREADS__=1`` are
       active
     - ``__EMSCRIPTEN_SHARED_MEMORY__=1`` and ``__EMSCRIPTEN_WASM_WORKERS__=1``
       are active
   * - JS library directives
     - ``PTHREADS`` and ``SHARED_MEMORY`` are active
     - ``WASM_WORKERS`` and ``SHARED_MEMORY`` are active
   * - Atomics API
     - Supported, use any of `__atomic_* API`_, `__sync_* API`_ or
       `C++11 std::atomic API`_.
     - Same as Pthreads.
   * - Nonrecursive mutex
     - ``pthread_mutex_*`` and ``emscripten_lock_*``
     - ``emscripten_lock_*`` (and ``pthread_mutex_*`` in hybrid mode)
   * - Recursive mutex
     - ``pthread_mutex_*``
     - Supported in hybrid mode
   * - Semaphores
     - POSIX ``<semaphore.h>`` (``sem_init()``, ``sem_wait()``,
       ``sem_post()``, etc.) and synchronous/try ``emscripten_semaphore_*()``
       APIs
     - ``emscripten_semaphore_*()`` (including
       ``emscripten_semaphore_async_acquire()``)
   * - Condition Variables
     - ``pthread_cond_*`` and ``emscripten_condvar_*``
     - ``emscripten_condvar_*`` (and ``pthread_cond_*`` in hybrid mode)
   * - Read-Write locks
     - ``pthread_rwlock_*``
     - Supported in hybrid mode
   * - Spinlocks
     - ``pthread_spin_*`` and ``emscripten_lock_busyspin*``
     - ``emscripten_lock_busyspin*`` (and ``pthread_spin_*`` in hybrid mode)
   * - WebGL Offscreen Framebuffer
     - Supported with ``-sOFFSCREEN_FRAMEBUFFER``
     - Not supported.

Wasm Workers stack size considerations
======================================

When instantiating a Wasm Worker, one has to create a memory array for the LLVM
data stack for the created Worker. This data stack will generally consist only
of local variables that have been "spilled" by LLVM into memory, e.g. to contain
large arrays, structs, or other variables that are referenced by a memory
address. This stack will not contain control flow information.

Since WebAssembly does not support virtual memory, the size of the LLVM data
stack that is defined both for Wasm Workers but also the main thread will not be
possible to grow at runtime. So if the Worker (or the main thread) runs out of
stack space, the program behavior will be undefined. Use the Emscripten linker
flag -sSTACK_OVERFLOW_CHECK=2 to emit runtime stack overflow checks into the
program code to detect these situations during development.

Note that to avoid the need to perform two separate allocations, the TLS memory
for the Wasm Worker will be located at the bottom end (low memory address) of
the Wasm Worker stack space.

Wasm Workers vs the earlier Emscripten Worker API
=================================================

Emscripten provides a second Worker API as part of the emscripten.h header. This
Worker API predates the advent of SharedArrayBuffer, and is quite distinct from
Wasm Workers API, just the naming of these two APIs is similar due to historical
reasons.

Both APIs allow one to spawn Web Workers from the main thread, though the
semantics are different.

With the Worker API, the user will be able to spawn a Web Worker from a custom
URL. This URL can point to a completely separate JS file that was not compiled
with Emscripten, to load up Workers from arbitrary URLs. With Wasm Workers, a
custom URL is not specified: Wasm Workers will always spawn a Web Worker that
computes in the same WebAssembly+JavaScript context as the main program.

The Worker API does not integrate with SharedArrayBuffer, so interaction with
the loaded Worker will always be asynchronous. Wasm Workers however is built on
top of SharedArrayBuffer, and each Wasm Worker shares and computes in the same
WebAssembly Memory address space of the main thread.

Both the Worker API and Wasm Workers API provide the user with ability to
postMessage() function calls to the Worker. In Worker API, this message posting
is restricted to need to originate/initiate from the main thread towards the
Worker (using the API ``emscripten_call_worker()`` and
``emscripten_worker_respond()`` in ``<emscripten.h>``). With Wasm Workers
however one can also postMessage() function calls to their parent (owning)
thread.

If posting function calls with the Emscripten Worker API, it is required that
the target Worker URL points to an Emscripten compiled program (so it has the
``Module`` structure to locate function names). Only functions that have been
exported to the ``Module`` object are callable. With Wasm Workers, any C/C++
function may be posted, and does not need to be exported.

Use the Emscripten Worker API when:
 - you want to easily spawn a Worker from a JS file that was not built using
   Emscripten
 - you want to spawn as Worker a single separate compiled program than the main
   thread program represents, and the main thread and Worker programs do not
   share common code
 - you do not want to require the use of SharedArrayBuffer, or setting up
   COOP+COEP headers
 - you only need to communicate with the Worker asynchronously using
   postMessage() function calls

Use the Wasm Workers API when:
 - you want to create one or more new threads that synchronously compute in the
   same Wasm Module context
 - you want to spawn multiple Workers from the same codebase and save memory by
   sharing the WebAssembly Module (object code) and Memory (address space)
   across the Workers
 - you want to synchronously coordinate communication between threads by using
   atomic primitives and locks
 - your web server has been configured with the needed COOP+COEP headers to
   enable SharedArrayBuffer capabilities on the site

Limitations
===========

The following build options are not supported at the moment with Wasm Workers:

- -sSINGLE_FILE
- Dynamic linking (-sLINKABLE, -sMAIN_MODULE, -sSIDE_MODULE)
- -sPROXY_TO_PTHREAD

Example Code
============

See the directory ``test/wasm_worker/`` for code examples on different Wasm
Workers API functionality.

.. _not supported in Safari: https://webkit.org/b/22723
.. _here: https://github.com/johanholmerin/nested-worker
.. _WebAssembly/threads issue #176: https://github.com/WebAssembly/threads/issues/176
.. _`__atomic_* API`: https://gcc.gnu.org/onlinedocs/gcc/_005f_005fatomic-Builtins.html
.. _`__sync_* API`: https://llvm.org/docs/Atomics.html#libcalls-sync
.. _C++11 std::atomic API: https://en.cppreference.com/w/cpp/atomic/atomic
