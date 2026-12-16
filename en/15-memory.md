# 15 Safety — Memory and Pointers

## Memory and Pointers

### Rule 15.4.1 The input parameters and return values of memory-allocation functions shall be validated.

NOTE: When the allocation size is determined by external input, validate its legality and set an upper bound to prevent resource exhaustion from excessive allocation.

Positive example 1: `allocate_buffer` first validates the externally supplied size, rejecting a zero-length request and limiting the actual allocation to 1 MiB. It then checks the allocation result with `try_reserve`, catching allocation failures and avoiding a crash. The full validation prevents resource exhaustion and keeps allocation stable and controllable.

```rust
use std::cmp::min;
const MAX_BUF_SIZE: usize = 1024 * 1024;  // 1 MiB，此处模拟单次申请的内存大小上限// 根据外部传入的大小安全分配缓冲区
fn allocate_buffer(requested_size: usize) -> Result<Vec<u8>, &'static str> {
    // 校验1：申请大小不能为零（防止零长度内存申请）
    if requested_size == 0 {
        return Err("requested size cannot be zero");
    }
    // 校验2：通过 min 限制实际分配大小不超过上限，防止申请过量内存
    let actual_size = min(requested_size, MAX_BUF_SIZE);
    // 校验返回值：使用 try_reserve 检查内存分配是否成功
    let mut buffer = Vec::new();
    buffer
    .try_reserve(actual_size)
    .map_err(|_| "memory allocation failed")?;
    // 安全地设置长度 buffer.resize(actual_size, 0);
    Ok(buffer)
}
```

Positive example 2: After allocating memory with an unsafe function such as `malloc`, check whether the returned pointer is null to prevent null-pointer dereference on allocation failure.

```rust
fn func() {
    let size: usize = 1024;
    // # Safety let ptr = unsafe { libc::malloc(size)};
    // 校验指针是否非空
    if !ptr.is_null() {
        // 使用 ptr 进行内存操作
        // # Safety
        unsafe {
            libc::free(ptr)
        };
    }
}
```

Positive example 3: `allocate_buffer` validates both the input range and the allocation result: it checks whether `size` is too large or zero and checks `malloc`'s return value for null, ensuring memory safety.

```rust
use libc::{malloc, free};
fn allocate_buffer(size: usize) -> Result< NonNull<u8>, &'static str> {
    // 校验输入参数，防止申请过大内存或零长度
    if size == 0 || size > 1024 * 1024 {
        return Err("invalid allocation size");
    }
```

<!-- PDF page 53 -->

```rust
// # Safety unsafe {
let ptr = malloc(size) as *mut u8;
// 校验返回的指针是否为null
// NonNull::new接收*mut T，如为null返回None，如果不为null返回Some(NonNull<T>)
match NonNull::new(ptr) {
    Some(valid_ptr) => Ok(valid_ptr),
    None => Err("memory allocation failed"),
}
}
}
fn main() {
    if let Ok(ptr) = allocate_buffer(1024) {
        // # Safety
        unsafe {
            // 使用完成后释放内存 free(ptr.as_ptr() as*mut _);
        }
    }
}
```

Negative example 1: The allocation size comes from an external source without validity checks, which may crash the program or exhaust resources.

```rust
fn get_untrusted_size() -> usize {
    // # Safety
    unsafe {
        other_lib_get_size()
    }
}
fn main() {
    let size = get_untrusted_size();
    // 未校验size，存在程序崩溃或资源耗尽风险
    let buffer: Vec<u8> = Vec::with_capacity(size);
}
```

Negative example 2: The return value is not checked after allocation. If allocation fails and returns null, subsequent operations cause undefined behaviour.

```rust
fn func() {
    let size = usize::MAX;
    // 极大概率分配失败返回null
    let ptr = unsafe {
        libc::malloc(size) as *mut u8
    };
    // 未检查ptr是否为null直接写入，导致崩溃
    // # Safety unsafe {
    *ptr = 42;
    libc::free(ptr as *mut _);
};
}
```

Negative example 3: No overflow check is performed when computing the allocation size. When `len` is very large, integer overflow makes the actual allocation far smaller than expected, and later writes cause a heap buffer overflow.

```rust
use libc::malloc;
fn allocate(len: usize) -> *mut i32 {
    // 未检查乘法溢出，若len * size_of溢出回绕，malloc可能成功申请到一个很小的空间
    // # Safety
    unsafe {
        malloc(len * std::mem::size_of::<i32>()) as *mut i32
    }
}
fn main() {
```

<!-- PDF page 54 -->

```rust
let ptr = allocate(usize::MAX / 2);  // 构造特定值触发溢出
if !ptr.is_null() {  // # Safety
    unsafe {
        // 写入操作超出了实际分配的内存边界
        *ptr = 1;
    }
}
}
```

Negative example 4: `calloc` is used, but pointer arithmetic and dereferencing are performed without checking whether the return value is null, risking a null-pointer dereference.

```rust
use libc::calloc;
fn main() {
    // # Safety
    unsafe {
        let ptr = calloc(100, std::mem::size_of::<i32>()) as *mut i32;  // 未检查ptr是否为null直接使用
        for i in 0..100 {
            *ptr.add(i) = i as i32;
        }
    }
}
```

### Rule 15.4.2 When using pointers and memory addresses, confirm that the corresponding memory data is valid.

Positive example 1: Use `MaybeUninit` for uninitialised memory and convert it to a normal reference only after valid data has been written, preventing reads of undefined data.

```rust
use std::mem::MaybeUninit;
// 模拟外部 C 结构体
#[repr(C)]
struct Foo {
    data: i32,
}
// 模拟外部初始化函数
// # Safety
unsafe fn initialize(p: *mut Foo) {
    if !p.is_null() {
```

(*p).data = 123; // 写入有效数据

```rust
}
}
fn main() {
    let foo: Foo = unsafe {
        let mut uninit = MaybeUninit::<Foo>::uninit();
        // 获取指针并初始化
        initialize(uninit.as_mut_ptr());
        uninit.assume_init()
    };
    println!("Foo data: {}", foo.data);
}
```

Positive example 2: When managing memory with `malloc` and `free`, set the pointer to null after freeing and check it before use, to defend against dangling references.

```rust
use libc::{c_void, malloc, free};
fn main() {
    const BUF_SIZE: usize = 100;  // # Safety
    unsafe {
```

<!-- PDF page 55 -->

```rust
let mut buf = malloc(BUF_SIZE) as *mut i32;  // 写入数据
if !buf.is_null() {
    *buf = 42;
}
// 释放后立即置空
free(buf as *mut c_void);
buf = std::ptr::null_mut();
// 再次检查，避免 Use-After-Free
if !buf.is_null() {
    println!("{:?}", *buf);
}
}
}
```

Positive example 3: `safe_pointer_offset` converts an offset into a slice index, relying on Rust's compiler checks to prevent out-of-bounds access.

```rust
fn safe_pointer_offset(data: &[u8], offset: isize) -> Option<&u8> {
    // 将指针算术转换为索引检查
    let idx = if offset >= 0 {
        offset as usize
    }
    else {
        // 处理负向偏移
        data.len().checked_sub((-offset) as usize)?
    };
    data.get(idx)
}
fn main() {
    let buffer = [1, 2, 3, 4, 5];
    assert_eq!(safe_pointer_offset(&buffer, 2), Some(&3));
    assert_eq!(safe_pointer_offset(&buffer, -1), Some(&5));  // 安全倒序访问 assert_eq!(safe_pointer_offset(&buffer, 10), None); // 越界安全处理
}
```

Negative example 1: Return the address of a function-local variable (stack memory) to an outer scope. After the function returns, the stack frame is destroyed and the pointer dangles.

```rust
fn return_stack_address() -> *const i32 {
    let value = 123;
    // value是局部变量，仅于函数内部生效
    &value as *const i32
}
fn main() {
    let p = return_stack_address();
    // # Safety
    unsafe {
        // p指向的内存已被回收，读取时导致未定义行为
        println!("{}", *p);
    }
}
```

Negative example 2: After memory is freed, the pointer is not set to null and later code dereferences the dangling pointer, reading stale data or crashing.

```rust
use libc::{malloc, free, c_void};
fn main() {
    // # Safety unsafe {
    let ptr = malloc(100) as *mut i32;
```

<!-- PDF page 56 -->

```rust
if ptr.is_null() {
    return;
}
*ptr = 10;
free(ptr as *mut c_void);
// ptr指向的内存已释放，但ptr本身不为null
// 该检查无效，会导致释放后再使用Use-After-Free
if !ptr.is_null() {
    println!("{}", *ptr);
}
}
}
```

### Rule 15.4.3 The RAII pattern shall be used to release memory.

Positive example 1: Wrap a raw pointer in a struct and implement `Drop`, so memory is released automatically when `MyBox` goes out of scope, avoiding omissions from manual management.

```rust
use std::ptr::NonNull; struct MyBox<T> {
ptr: NonNull<T>,
}
impl<T> MyBox<T> {
    fn new(value: T) -> Self {
        let boxed = Box::new(value);
        // Box::into_raw放弃所有权，由MyBox接管 MyBox {
        ptr: NonNull::new(Box::into_raw(boxed)).expect("ptr is null"),
    }
}
}
impl<T> Drop for MyBox<T> {
    fn drop(&mut self) {  // # Safety
        unsafe {
            // 将裸指针转换回Box，利用Box的Drop机制释放内存
            let _ = Box::from_raw(self.ptr.as_ptr());
        }
    }
}
fn main() {
    let _my_box = MyBox::new(10);
    // 离开作用域时，自动调用drop析构，释放内存
}
```

Positive example 2: For memory passed as a raw pointer, convert it back to a `Box` inside an `unsafe` block to restore ownership and let Rust release it automatically, ensuring a unique release path.

```rust
fn consume_raw(ptr: *mut i32) {
    if ptr.is_null() {
        return;
    }
    // # Safety
    unsafe {
        let _boxed = Box::from_raw(ptr);  // 函数结束时_boxed离开作用域，自动释放内存
    }
}
```

Negative example 1: Without RAII, manual release is used and `buf` is freed twice through a logic error, causing undefined behaviour. `use libc::{malloc, free, c_void};`

<!-- PDF page 57 -->

```rust
fn main() {
    const BUF_SIZE: usize = 100;  // # Safety
    unsafe {
        let buf = malloc(BUF_SIZE);
        if buf.is_null() {
            return;
        }
        // ……使用buf进行读写操作，此处省略具体业务逻辑
        free(buf);
        // 重复释放同一块内存
        free(buf);
    }
}
```

Negative example 2: `process` returns early and misses the `dealloc` call, causing a memory leak.

```rust
use std::alloc::{alloc, dealloc, Layout};
fn process(flag: bool) {
    let layout = Layout::new::<i32>();
    let ptr = unsafe {
        alloc(layout) as *mut i32
    };
    if ptr.is_null() {
        return;
    }
    // # Safety
    unsafe {
        if flag {
            //函数提前返回，未调用dealloc
            return;
        }
        *ptr = 42;
        dealloc(ptr as *mut u8, layout);
    }
}
```

Negative example 3: Allocate memory for an `i32`, assign through a raw pointer, but never call `dealloc` or wrap the pointer in an RAII type such as `Box`, so the memory cannot be reclaimed automatically and leaks.

```rust
use std::alloc::{alloc, Layout};
fn allocate() -> *mut i32 {
    let layout = Layout::new::<i32>();
    // # Safety
    unsafe {
        alloc(layout) as *mut i32
    }
}
fn use_data(ptr: *mut i32) {  // # Safety
    unsafe {
        *ptr = 5;
    }
}
fn main() {
    let ptr = allocate();
    if !ptr.is_null() {
        use_data(ptr);
        //没有任何机制保证该指针被释放，且main函数未显式释放 }
    }
```

### Rule 15.4.4 When sensitive data is involved, use Rust-specific functions to clear residual memory data.

Positive example 1: Define `clear_secret`, which takes a buffer containing private data and zeroes it with `write_volatile`, preventing compiler optimisation from eliminating the writes.

```rust
use std::ptr;
// 使用write_volatile 逐字节清零，编译器不会视其为代码而消除
```

<!-- PDF page 58 -->

```rust
fn clear_secret(buf: &mut [u8]) {
    for b in buf {  // # Safety
        unsafe {
            ptr::write_volatile(b, 0);
        }
    }
}
fn main() {
    let mut secret = b"top_secret".to_vec();  //…… 模拟处理敏感数据如加密、认证等操作
    // 使用完成后清零
    clear_secret(&mut secret);
    //数据已被覆盖
    assert!(secret.iter().all(|&b| b == 0));
}
```

Positive example 2: When operating on raw pointers in an unsafe context, zero the key memory byte by byte with `write_volatile`, ensuring the underlying memory is actually overwritten and private data does not leak.

```rust
use std::ptr;
// # Safety
unsafe fn clear_raw_key(ptr: *mut u8, len: usize) {
    for i in 0..len {
        // 对裸指针偏移地址进行易失性写入 ptr.add(i).write_volatile(0);
    }
}
fn main() {
    let mut key = vec![1u8, 2, 3, 4];
    // # Safety
    unsafe {
        clear_raw_key(key.as_mut_ptr(), key.len());
    }
    assert!(key.iter().all(|&b| b == 0));
}
```

Negative example 1: After a `String` is freed, only control of the memory is reclaimed; the private data on the heap is not overwritten, so residual data can still be read through a raw pointer, risking privacy leakage.

```rust
fn main() {
    let password = String::from("secret123");
    let ptr = password.as_ptr();
    let len = password.len();
    // 释放String，但堆内存中的数据未被覆盖
    drop(password);
    // # Safety
    unsafe {
        // 通过裸指针仍可读取到残留数据
        let leaked = std::slice::from_raw_parts(ptr, len);
        println!("Leaked data: {:?}", std::str::from_utf8(leaked));
    }
}
```

Negative example 2: A key array is zeroed byte by byte with ordinary assignment instead of `write_volatile`. The compiler may decide the clearing has no observable effect and optimise it away, leaving the key in memory and risking leakage.

```rust
fn clear_key_insecure(buf: &mut [u8]) {
    for b in buf {
```

<!-- PDF page 59 -->

```rust
// 普通写入，编译器可能认为此操作无意义而将其优化删除
*b = 0;
}
}
fn main() {
    let mut key = [9u8; 16];
    // ……使用密钥进行加密签名等操作
    clear_key_insecure(&mut key);  // 试图清零
    // 函数结束，栈帧销毁
    // 如果clear_key_insecure 被优化，栈上残留的 key 仍是明文
}
```

<!-- PDF page 60 -->
