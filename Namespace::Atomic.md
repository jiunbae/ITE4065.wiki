namespace `atomic` implementation

## Classes
- [Register](#Register)
- [Snapshot](#Snapshot)

### Reigster

A Register supports mutexes. You can **get**, **add**, or **reset** values with any template T value.

Since ***Register*** does not support **overflow** or **deadlock checking**, it is recommended to access through ***Wrapper*** described later.

**methods**
- `T get()`
  Return value
- `T add(T v)`
  Add v to value and return origin value.
- `T reset(T v = 0)`
  Reset v to value and return origin value.

### Snapshot

A snapshot is a value at a specific point in time. In this project `snapshot` means the states before `update()`.

A wait-free snapshot class from atomic snapshot(It's also **atmoic** yiaa). Atomic snapshot is *read multiple register values atomically*. And this implementation is atomic and wait-free. First of all, atomic snapshot constructs an instantaneous view of an array of atomic register.

First of all, starts at **Simple Snapshot** which process `update()` linearly using label to store history. And take snap using `collect()` until match twice. Finally, proceed `update()` because successfully get clean cut. But not wait-free, cuz wait until clean-cut. **Wait-Free Snapshot** is wait-free by add bound to prevent starvation. If the two snapshots are different `collect()` the changed snapshot and `collect()` the snapshot of the thread if the thread that was previously performing the `update()` is updating again. In this progress, even if the `update()` continues on another thread, if it is `update()` 2 times, it can guarantee that the thread has a clean cut and can be Wait-Free by receiving a snapshot of that thread.

Use [**StampedValue**](#StampedValue) class which have `stamp` field to avoid non-atomic behavior.

**methods**
- `void update(size_t tid, T value)`
    update value with tid. Take snapshot as call `scan` and update new value. It's wait-free.
- `std::valarray<T> scan()`
    Check other thread move when taking snapshot. Detect thread move twice return scan value with the thread or change moved check array and continue. This method is wait-free, Because if a thread which called `scan()` detect another thread moves twice, That thread called `updatae()` cleary while processing `scan()`. And this case, a thread use moved thread's snap.

### StampedValue

A MRSW Register using stamp.