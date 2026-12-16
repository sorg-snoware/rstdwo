# 15 Safety — Concurrency and Parallelism

## Concurrency and Parallelism

### Rule 15.3.1 When a mutable static global variable is needed, a shared data structure shall be used.

Positive example: The value of the global static variable `SHARED_STATE` must be modified at run time. Wrapping it in the shared type `AtomicU8` makes modifications atomic and avoids data races between threads.

```rust
static SHARED_STATE: AtomicU8 = AtomicU8::new(0);
thread::spawn(move || SHARED_STATE.store(1, Ordering::SeqCst));
thread::spawn(move || SHARED_STATE.store(2, Ordering::SeqCst));
```

Negative example: The mutable static global `SHARED_STATE` is not wrapped in the shared type `AtomicU8` but is modified with `unsafe`, which may cause data races between threads.

```rust
static mut SHARED_STATE: u8 = 0;
thread::spawn(move || {
    // # Safety unsafe { SHARED_STATE = 1 };
});
thread::spawn(move || {
    // # Safety
    unsafe {
        SHARED_STATE = 2
    };
});
```

### Rule 15.3.2 The traits `Sync` or `Send` shall not be implemented for custom types that are not thread-safe.

Positive example: `Counter` contains no non-thread-safe data, so sharing it across threads is safe; the compiler implements `Send` and `Sync` for it automatically.

```rust
fn main() {
    use std::sync::{Arc, Mutex};
    struct Counter {
        count: Mutex<usize>,
    }
    impl Counter {
        fn new() -> Counter {
            Counter {
                count: Mutex::new(0),
            }
        }
        fn increment(&self) {
            let mut count = self.count.lock().unwrap();
            *count += 1;
        }
        fn get_count(&self) -> usize {
            *self.count.lock().unwrap()
        }
    }
    let counter = Arc::new(Counter::new());
    let mut handles = vec![];
    // Counter is thread-safe; Send and Sync are derived automatically, so it is safe to share
    for _ in 0..10 {
        let counter = Arc::clone(&counter);
        let handle = std::thread::spawn(move || {
            for _ in 0..100 {
                counter.increment();
            }
        });
```

<!-- PDF page 50 -->

```rust
handles.push(handle);
}
for handle in handles {
    handle.join().unwrap();
}
println!("Counter value: {}", counter.get_count());
}
```

Negative example: `Counter` contains `val` of a non-thread-safe type. Implementing `Sync` for it creates a data-race risk, so sharing `Counter` across threads is unsafe.

```rust
fn main (){
    use std::cell::Cell;
    use std::marker::Sync;
    use std::sync::Arc;
    struct Counter {
```

val: Cell<usize>, // Cell<T> is not thread-safe }

```rust
// # Safety
// implementing Sync for Counter risks data races
unsafe impl Sync for Counter {
}
impl Counter {
    fn new() -> Counter {
        Counter {
            val: Cell::new(0)
        }
    }
    fn increment(&self) {
        self.val.set(self.val.get() + 1);
    }
    fn get_count(&self) -> usize {
        self.val.get()
    }
}
let counter = Arc::new(Counter::new());
let mut handles = vec![];
for _ in 0..10 {
    let counter = Arc::clone(&counter);
    let handle = std::thread::spawn(move || {
        for _ in 0..100 {
            counter.increment();
        }
    });
    handles.push(handle);
}
for handle in handles {
    handle.join().unwrap();
}
println!("Counter value: {}", counter.get_count());
}
```

### Rule 15.3.3 Non-blocking functions shall be used to control asynchronous scheduling.

Positive example: Use the non-blocking `tokio::time::sleep` provided by the `tokio` async runtime; other tasks can still be scheduled on the thread, preserving performance. `async fn read_file() {`

```rust
tokio::time::sleep(std::time::Duration::from_secs(5)).await;  // await avoids blocking the thread
```

<!-- PDF page 51 -->

```rust
}
```

Negative example: Using the blocking `std::thread::sleep` in an async flow may block the thread and degrade performance.

```rust
async fn read_file() {
    std::thread::sleep(std::time::Duration::from_secs(5));
}
```

### Rule 15.3.4 When shared scalar data is used, the corresponding atomic type shall be used.

Positive example: When multiple threads share and update a single `usize` counter, use the corresponding atomic type `AtomicUsize` for concise and efficient thread-safe concurrent access.

```rust
use std::sync::Arc;
use std::sync::atomic::{AtomicUsize, Ordering};
use std::thread;
fn main() {
    // counter is a shared scalar: a single usize value accessed by multiple threads
    let counter = Arc::new(AtomicUsize::new(0));
    let mut handles = Vec::new();
    for _ in 0..4 {
        let counter = Arc::clone(&counter);
        handles.push(thread::spawn(move || {
            for _ in 0..1000 {
                // AtomicUsize is the atomic counterpart of usize and prevents data races
                counter.fetch_add(1, Ordering::Relaxed);
            }
        }));
    }
    for handle in handles {
        handle.join().unwrap();
    }
    // atomic type reads its value with an atomic load println!("counter = {}", counter.load(Ordering::Relaxed));
}
```

Negative example: The shared data is only a simple `usize` scalar, but a `Mutex<usize>` is used to protect it. The matching atomic type is not used, making the code redundant and adding overhead.

```rust
use std::sync::{Arc, Mutex};
use std::thread; fn main() {
// counter is a shared scalar: one usize value accessed by multiple threads
let counter = Arc::new(Mutex::new(0usize));
let mut handles = Vec::new();
for _ in 0..4 {
    let counter = Arc::clone(&counter);
    handles.push(thread::spawn(move || {
        for _ in 0..1000 {
            // a mutex protects the shared scalar but the matching atomic type is not used
            // less direct and adds overhead
            let mut value = counter.lock().unwrap();
            *value += 1;
        }
    }));
}
for handle in handles {
```

<!-- PDF page 52 -->

```rust
handle.join().unwrap();
}
println!("counter = {}", *counter.lock().unwrap());
}
```
