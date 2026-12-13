[Русский](questions.md) | English

>## What is a deadlock?
> Frequency: sometimes

**Deadlock** — threads mutually block access to resources.
```csharp
// Thread 1
lock(A)
{
    lock(B)
    {
        
    }
}

// Thread 2
lock(B)
{
    lock(A)
    {
        
    }
}
```
**Explanation**: While **Thread #1** was doing other work, **Thread #2** locked resource B. Later, **Thread #1** locked A and tried to lock B. It cannot proceed because **Thread #2** will release B only after it acquires A.

>## What thread synchronization primitives are available?
> Frequency: sometimes

**Synchronization primitives:**
- **lock (Monitor)** — exclusive access to a resource within an application.
- **Mutex** — exclusive access within an application or across processes in the operating system.
- **Semaphore** — limits the number of threads that can access a resource simultaneously.
- **Interlocked** — atomic operations on shared variables, mainly numeric ones.

>## What does `volatile` mean in C#?

`volatile` is a field modifier that restricts compiler optimizations and constrains the order of memory operations.

**Publishing a singleton safely**

```csharp
public class Singleton
{
    private static volatile Singleton? _instance;

    private static readonly object _sync = new();

    private Singleton()
    {
    }

    public static Singleton Instance
    {
        get
        {
            // Acquire: a thread that sees the published reference also sees
            // the writes made during initialization.
            var instance = _instance;
            if (instance is not null)
                return instance;

            lock (_sync)
            {
                // Another thread may have created the instance while we waited.
                if (_instance is null)
                    // Release: initialization writes happen before
                    // the reference is published through _instance.
                    _instance = new Singleton();

                return _instance;
            }
        }
    }
}
```

**Reading a flag in a loop**

One thread spins in `while (!_ready) { }` while another sets `_ready = true`. With an ordinary field, the JIT may move the read outside the loop. The loop can then keep testing the original value indefinitely. Declaring `private volatile bool _ready;` makes each iteration read the field again.

If the same lock protects every access to the field, `volatile` is redundant.

>## What is ValueTask<T>, and why is it useful?
> Frequency: often

`ValueTask<T>` is a struct that can hold a result of type `T` or reference a `Task<T>` or `IValueTaskSource<T>`. Returning a result directly or reusing a source can avoid allocating a new task for each call.

>## When should you use ValueTask<T>?
> Frequency: sometimes

- When a method sometimes completes synchronously and sometimes asynchronously.
- When creating many Task<T> instances for short-lived operations, potentially tens of thousands.

>## What should you avoid doing with ValueTask<T>?
> Frequency: rarely

```csharp
// Given this ValueTask<int>-returning method…
public ValueTask<int> SomeValueTaskReturningMethodAsync() {...};

// GOOD
int result = await SomeValueTaskReturningMethodAsync();
// GOOD
int result = await SomeValueTaskReturningMethodAsync().ConfigureAwait(false);
// GOOD
Task<int> t = SomeValueTaskReturningMethodAsync().AsTask();

// WARNING: storing the instance into a local makes it much more likely it'll be misused,
// but it could still be ok
ValueTask<int> vt = SomeValueTaskReturningMethodAsync();

// BAD: awaits multiple times
ValueTask<int> vt = SomeValueTaskReturningMethodAsync();
int result = await vt;
int result2 = await vt; // The source may already be serving another operation.

// BAD: awaits concurrently (and, by definition then, multiple times)
ValueTask<int> vt = SomeValueTaskReturningMethodAsync();
Task.Run(async () => await vt);
Task.Run(async () => await vt);

// BAD: uses GetAwaiter().GetResult() when it's not known to be done
ValueTask<int> vt = SomeValueTaskReturningMethodAsync();
int result = vt.GetAwaiter().GetResult();
```

**Why can the second `await` fail?** A `ValueTask<int>` can refer to a pooled `IValueTaskSource<int>` and carry an operation token. Once the first await retrieves the result, the source can return to the pool. Reusing the source changes the token. A second await with the old token can throw `InvalidOperationException`.

A direct result or a task-backed value may hide the problem. A caller can safely await the value once and reuse the result. If several callers need to await the same operation, a single call to `AsTask()` before the first await gives them a shared `Task<T>`.

>## Why avoid `async void` in ASP.NET Core?
> Frequency: often

An `async void` method returns no `Task`, so the caller cannot await its completion.

ASP.NET Core has no custom `SynchronizationContext` by default. .NET throws an unhandled exception from `async void` on a thread pool thread. **This terminates the entire application process.**

>## Why can't you use `await` inside `lock`?
> Frequency: often

C# forbids `await` inside a `lock` statement. When locking an `object`, the thread that acquired the `Monitor` must release it. After `await`, execution may resume on a different thread.

`SemaphoreSlim` has no thread affinity. `WaitAsync()` waits for access without blocking the thread.
```csharp
private static readonly SemaphoreSlim _semaphore = new SemaphoreSlim(1, 1);

private static async Task Method1Async()
{
    await _semaphore.WaitAsync(); // Wait asynchronously for the semaphore
    try
    {
        await Task.Delay(1000); // Simulate work with the resource
    }
    finally
    {
        _semaphore.Release(); // Release after completing work with the resource
    }
}
```

>## What are I/O-bound and CPU-bound operations?
> Frequency: sometimes

**CPU-bound** — work executes on the processor, which determines its duration and keeps a thread busy.
**I/O-bound** — work involves an external device and waiting for its response.

>## How do reference types and value types differ?
> Frequency: often

**Reference type** — the variable contains a reference to an instance.
**Value type** — the variable contains the value itself.

**What is stored where?**
- Class instances are stored on the heap.
- Structs can be stored on the stack when the runtime can determine that they will not outlive their stack storage. For example, a struct used only within a method may be stack-allocated.

>## What is the CLR?
> Frequency: rarely

The **Common Language Runtime**.
**Its main responsibilities:**
- JIT compilation: converting CIL into machine code.
- The type system: type checking and compatibility.
- Exception handling in user code and the runtime.
- Memory management and garbage collection.

>## How does the Garbage Collector work?
> Frequency: rarely

**Garbage Collector** — the CLR component responsible for managing program memory.
1. **Mark phase** — identify objects reachable from roots; unreachable objects are candidates for collection.
2. **Sweep phase** — reclaim memory occupied by unreachable objects.
3. **Compact phase** — if necessary, move surviving objects closer together toward the beginning of the heap.

>## What are the benefits of GC?
> Frequency: rarely

- Automatic memory allocation and reclamation remove the need to manage:
    - Where objects are placed on the heap.
    - Which objects can be removed.
    - When and how to defragment memory.
- Memory safety removes the need to manage:
    - Which memory regions belong to which objects.
    - Whether a reference still points to a valid instance.

>## What GC modes are available?
> Frequency: sometimes

- **Workstation GC** — minimizes collection latency to keep an application responsive.
- **Server GC** — prioritizes throughput with higher resource consumption.

>## What triggers garbage collection?
> Frequency: rarely

- Low available memory.
- Exceeding the allocation budget, which can subsequently be adjusted.
- An explicit GC.Collect call.

>## What does “stop the world” mean?
> Frequency: sometimes

**Stop the world** — a pause during heap processing, such as compaction, when application execution is suspended and allocation cannot proceed.

>## How can you reduce the chance of GC in a small code region?
> Frequency: rarely

Use **GC.TryStartNoGCRegion** and **GC.EndNoGCRegion**.

>## How do managed and unmanaged resources differ, and how do Dispose and Finalize work?
> Frequency: rarely

A **managed resource** is a .NET object whose memory the GC manages. The owner calls `Dispose()` on an owned `IDisposable` when it is finished with it. Here the managed object is a `MemoryStream`.

An **unmanaged resource** has a lifetime outside the GC’s control. Its owner is responsible for releasing it, even when the owner is a managed object.

```csharp
public class ResourceOwner : IDisposable
{
    private IntPtr _buffer;
    private readonly MemoryStream _stream = new();
    private bool _disposed;

    public ResourceOwner()
    {
        _buffer = Marshal.AllocHGlobal(1024);
    }

    public void Dispose()
    {
        Dispose(true);

        GC.SuppressFinalize(this); // Cleanup is complete. This instance no longer needs finalization.
    }

    ~ResourceOwner()
    {
        Dispose(false);
    }

    protected virtual void Dispose(bool disposing)
    {
        if (_disposed)
            return;

        // Release managed resources
        if (disposing)
        {
            _stream.Dispose();
        }

        // Release unmanaged resources
        if (_buffer != IntPtr.Zero)
        {
            Marshal.FreeHGlobal(_buffer);
            _buffer = IntPtr.Zero;
        }

        _disposed = true;
    }
}
```

>## Which exception reaches the caller if both the using block and Dispose() throw?

```csharp
using (var writer = new FailingWriter())
{
    throw new InvalidOperationException("Processing failed");
} // Leaving the block calls writer.Dispose().

sealed class FailingWriter : IDisposable
{
    public void Dispose() => throw new IOException("Flush failed");
}
```

The caller receives the `IOException`. The original processing error does not automatically become its `InnerException`. Logging the first exception inside the `using` block preserves it for diagnostics before `Dispose()` runs.

>## IEnumerable<T> vs IQueryable<T>
> Frequency: sometimes

IQueryable\<T> is used for querying remote data sources, while IEnumerable\<T> represents data already in memory or computed during enumeration.

>## What is an ORM? What data-loading strategies are available?
> Frequency: rarely

An **ORM** maps database tables to objects in a programming language.

Data-loading strategies:

- **Eager Loading** – retrieve all required data upfront in one query.
- **Lazy Loading** – retrieve data when it is accessed.
