# 15 安全 — 内存与指针

## 内存与指针

注：本章的 `libc::malloc`/`free` 与裸指针示例主要用于 FFI、嵌入式等必须手动管理内存的边界场景。常规 Rust 代码应优先使用 `Vec`、`Box`、`Rc`/`Arc`、`MaybeUninit`、`NonNull` 等安全抽象和 RAII，避免不必要的 unsafe 内存管理。

注：对于分配密集、生命周期相近的大量小对象，可考虑 arena/bump 等分配策略（如社区中的 bumpalo、typed-arena 等 crate）以减少内存碎片与分配开销；这些第三方库与模式不属于本文件的强制要求。

### 规则15.4.1 应校验内存申请函数的输入参数和返回值。

注： 当内存申请的容量由外部输入决定时，校验其合法性并设定上限，防止申请过量内存导致资源耗尽。
正例1：函数allocate_buffer先校验外部输入的申请的内存容量，防止零长度无效申请，并将实际申请量限制在1MB
上限内；再通过try_reserve校验内存分配返回值，捕获分配失败错误，避免程序崩溃。全流程校验既防止过
量申请耗尽资源，又保障内存申请操作稳定可控。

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

正例2：使用malloc等不安全函数申请内存后，校验返回值是否为空，防止因内存分配失败导致空指针解引用。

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

正例3：函数allocate_buffer综合校验输入参数范围及申请结果，既检查输入参数size是否过大或为0，又对malloc返回
值进行了空指针检查，保障内存安全。

```rust
use libc::{malloc, free};
fn allocate_buffer(size: usize) -> Result< NonNull<u8>, &'static str> {
    // 校验输入参数，防止申请过大内存或零长度
    if size == 0 || size > 1024 * 1024 {
        return Err("invalid allocation size");
    }
```

<!-- PDF 页 53 -->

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

反例1：内存分配大小由外部传入且未做有效值检查，可能会导致程序崩溃或资源耗尽。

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

反例2：申请内存后未校验返回值，若分配失败返回空指针，后续操作将导致未定义行为。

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

反例3：计算申请大小时未做溢出校验；当len极大时发生整数溢出，导致实际申请内存远小于预期，后续写入将引
发堆缓冲区溢出。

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

<!-- PDF 页 54 -->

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

反例4：虽然使用了calloc，但在未校验返回值是否为null的情况下直接进行指针算术运算和解引用，存在空指针解 引用风险。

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

### 规则15.4.2 使用指针和内存地址时应确认相应的内存数据有效。

正例1：使用MaybeUninit处理未初始化内存，在确认写入有效数据后转换为正常引用，防止读取未定义数据。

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

正例2:在使用malloc、free管理内存时，释放内存后将指针置为null并在使用前校验非空，以防御悬垂指针引用。

```rust
use libc::{c_void, malloc, free};
fn main() {
    const BUF_SIZE: usize = 100;  // # Safety
    unsafe {
```

<!-- PDF 页 55 -->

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

正例3：使用safe_pointer_offset将偏移量转为切片索引，利用Rust编译器的边界检查保障访问不越界。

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

反例1：将函数局部变量（栈内存）的地址返回到外部作用域，函数返回后栈帧销毁，导致指针悬垂。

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

反例2：内存被释放后指针未置空，后续代码继续解引用该悬垂指针，导致读取脏数据或程序崩溃。

```rust
use libc::{malloc, free, c_void};
fn main() {
    // # Safety unsafe {
    let ptr = malloc(100) as *mut i32;
```

<!-- PDF 页 56 -->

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

### 规则15.4.3 应使用RAII 模式释放内存。

正例1：通过实现Drop trait 将裸指针封装在结构体中，在MyBox离开作用域时自动释放内存，避免手动管理带来的
遗漏风险。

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

正例2：对于通过裸指针传递的内存，在unsafe块中转换为Box恢复所有权，利用Rust的内存管理机制自动释放内存，
保障释放路径唯一。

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

反例1：不使用RAII而依赖手动释放，因逻辑疏忽重复释放buf，引发未定义行为。 use libc::{malloc, free, c_void};
<!-- PDF 页 57 -->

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

反例2：process函数提前返回，遗漏了dealloc调用，导致内存泄漏。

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

反例3：分配i32内存并通过裸指针赋值，未调用dealloc释放内存，也未用Box等RAII类型包裹指针，导致内存无法
自动回收，引发内存泄漏。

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

### 规则15.4.4 涉及敏感数据时，应使用Rust 专用函数清理内存残留数据。

正例1：定义clear_secret函数，其参数buf数组中存放的是隐私数据，对buf进行内存清零时使用write_volatile函数，
以防止编译器优化，保障写入操作真实发生。

```rust
use std::ptr;
// 使用write_volatile 逐字节清零，编译器不会视其为代码而消除
```

<!-- PDF 页 58 -->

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

正例2：在unsafe场景操作裸指针时，使用write_volatile对密钥内存逐字节清零，保障底层内存被安全覆盖，防止隐
私数据泄露。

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

反例1：字符串String释放后仅回收内存控制权，未覆盖堆中隐私数据，通过裸指针仍能读取已释放内存中的残留数
据，存在隐私数据泄露风险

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

反例2：使用普通赋值将密钥数组逐字节置0，但未使用write_volatile。编译器可能判定该清零操作无实际用途而将
其优化删除，导致底层内存中密钥数据未被真正覆盖，存在隐私数据泄露风险。

```rust
fn clear_key_insecure(buf: &mut [u8]) {
    for b in buf {
```

<!-- PDF 页 59 -->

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

<!-- PDF 页 60 -->
