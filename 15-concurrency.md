# 15 安全 — 并发与并行

## 并发与并行

### 规则15.3.1 如需使用可变静态全局变量时，应使用共享数据结构。

正例：全局静态变量SHARED_STATE的值需要在运行时修改，使用了共享数据类型AtomicU8对其值进行封装，保
证了多线程对其值的修改是原子性的，不会出现数据竞争问题。

```rust
static SHARED_STATE: AtomicU8 = AtomicU8::new(0);
thread::spawn(move || SHARED_STATE.store(1, Ordering::SeqCst));
thread::spawn(move || SHARED_STATE.store(2, Ordering::SeqCst));
```

反例：未使用共享数据类型AtomicU8对可变静态全局变量SHARED_STATE的值进行封装，而是以unsafe方式修改
其值，可能在多线程中造成数据竞争。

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

### 规则15.3.2 不应为非线程安全的自定义类型实现 trait Sync 或Send。

正例：结构体Counter不含非线程安全数据，在多线程共享是安全的，因此编译器会自动为其实现Send及Sync trait。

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
    // Counter为线程安全类型，编译器会自动为其实现Send及Sync trait，因此counter可跨线程安全访问与修改
    for _ in 0..10 {
        let counter = Arc::clone(&counter);
        let handle = std::thread::spawn(move || {
            for _ in 0..100 {
                counter.increment();
            }
        });
```

<!-- PDF 页 50 -->

```rust
handles.push(handle);
}
for handle in handles {
    handle.join().unwrap();
}
println!("Counter value: {}", counter.get_count());
}
```

反例：结构体Counter含有非线程安全数据类型成员val,为其实现 trait Sync将导致数据竞争风险，因此在多线程中共 享Counter类型变量是不安全的。

```rust
fn main (){
    use std::cell::Cell;
    use std::marker::Sync;
    use std::sync::Arc;
    struct Counter {
```

val: Cell<usize>, // Cell<T>为非线程安全数据类型 }

```rust
// # Safety
// 为Counter实现 trait Sync将导致数据竞争风险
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

### 规则15.3.3 应使用非阻塞函数控制异步调度。

正例：使用异步运行时库tokio提供的非阻塞函数tokio::time::sleep，其他任务仍可在线程上调度，保证了程序性能。async fn read_file() {

```rust
tokio::time::sleep(std::time::Duration::from_secs(5)).await;  // 使用await异步元语，避免线程堵塞
```

<!-- PDF 页 51 -->

```rust
}
```

反例：在异步流程中使用阻塞函数std::thread::sleep可能会造成线程阻塞，导致性能下降。

```rust
async fn read_file() {
    std::thread::sleep(std::time::Duration::from_secs(5));
}
```

### 规则15.3.4 使用共享标量类型数据时应使用对应的原子类型。

正例：多线程共享更新单个usize计数值时，采用其对应的原子类型AtomicUsize，以简洁高效的方式实现线程安全的
并发访问。

```rust
use std::sync::Arc;
use std::sync::atomic::{AtomicUsize, Ordering};
use std::thread;
fn main() {
    // counter 是一个“共享标量”，标量指单个数值类型usize，共享指会被多个线程共同访问
    let counter = Arc::new(AtomicUsize::new(0));
    let mut handles = Vec::new();
    for _ in 0..4 {
        let counter = Arc::clone(&counter);
        handles.push(thread::spawn(move || {
            for _ in 0..1000 {
                // AtomicUsize是usize对应的“原子类型”，保证并发读写该数值时不会发生数据竞争
                counter.fetch_add(1, Ordering::Relaxed);
            }
        }));
    }
    for handle in handles {
        handle.join().unwrap();
    }
    // 原子类型通过原子加载操作读取其值 println!("counter = {}", counter.load(Ordering::Relaxed));
}
```

反例：共享数据仅为简单usize标量，却使用了Mutex<usize>互斥锁保护，未采用匹配的原子类型，代码冗余且存在
额外开销。

```rust
use std::sync::{Arc, Mutex};
use std::thread; fn main() {
// counter 是“共享标量”，本质上仍是一个单个usize数值，并会被多个线程访问
let counter = Arc::new(Mutex::new(0usize));
let mut handles = Vec::new();
for _ in 0..4 {
    let counter = Arc::clone(&counter);
    handles.push(thread::spawn(move || {
        for _ in 0..1000 {
            // 对共享标量的更新依赖互斥锁保护，虽保证正确性，但没有使用对应的原子类型
            // 不够直接，也增加了额外开销
            let mut value = counter.lock().unwrap();
            *value += 1;
        }
    }));
}
for handle in handles {
```

<!-- PDF 页 52 -->

```rust
handle.join().unwrap();
}
println!("counter = {}", *counter.lock().unwrap());
}
```
