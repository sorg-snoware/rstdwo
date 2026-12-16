# 15 Safety — Foreign Function Interface

## Foreign Function Interface

### Rule 15.2.1 When data crosses an FFI boundary, memory shall be freed by its creator.

NOTE: Memory allocation and deallocation are implemented by the same language.

Positive example: `get_message()` transfers ownership of the `CString` with `message.into_raw()`, so Rust no longer manages its memory and the lifetime responsibility passes entirely to the caller. `free_message()` reclaims and frees the memory in an `unsafe` block with `CString::from_raw`, returning early on a null pointer for safety. In `main` the two functions are called explicitly as a pair, following the "creator frees" principle, ensuring memory safety and avoiding leaks or double frees.

```rust
use std::ffi::CString;
use std::os::raw::c_char;
/// # Safety
#[unsafe (no_mangle)]
pub extern "C" fn get_message() -> *mut c_char {
    let msg = CString::new("Hello from Rust!").expect("CString::new failed");
    msg.into_raw()
}
/// # Safety// 在调用方不再需要内存时，调用Rust提供的释放函数，将其释放
#[ unsafe (no_mangle)]
pub extern "C" fn free_message(ptr: *mut c_char) {
    if ptr.is_null() {
        return;
    }
    // # Safety
    unsafe {
        // 将裸指针重新转换为 CString，触发 Drop 以释放内存
        let _ = CString::from_raw(ptr);
    }
}
fn main() {
    let msg_ptr = get_message();  // 使用 Rust 提供的释放函数释放内存，符合"谁创建谁释放"原则
    free_message(msg_ptr);
}
```

Negative example: Rust creates a `CString` with its own allocator and transfers a raw pointer out with `into_raw()`, then hands the memory to C's `free_message` (corresponding to the C standard library's `free`). This violates the "creator frees" principle. Rust and C use different allocators (Rust's global allocator versus C's `malloc`/`free`); the mismatch can cause undefined behaviour, crashes, heap corruption or memory-safety vulnerabilities, undermining system stability and security.

```rust
unsafe extern "C" {
    fn free_message(ptr: *mut c_char);
}
use std::ffi::CString; use std::os::raw::c_char;
```

<!-- PDF page 41 -->

```rust
/// # Safety// Rust 创建字符串并返回指针
#[ unsafe (no_mangle)] pub extern "C" fn get_message() -> *mut c_char {
    let msg = CString::new("Hello from Rust!").expect("CString::new failed");
    msg.into_raw()  // 转换为裸指针
}
fn main() {
    // # Safety
    unsafe {
        // 调用Rust 函数获取字符串指针
        let msg_ptr = get_message();
        // 错误，将Rust分配的内存交由 C 函数释放，违反了"谁创建谁释放"原则
        free_message(msg_ptr);
    }
}
```

### Rule 15.2.2 The return value of an FFI call shall be checked for null pointers, error codes and safe wrapping before use.

Positive example: Wrap the uncertainty of an FFI call in `Option`, turning the C-style "implicit failure" of a null pointer into Rust's explicit control flow, effectively preventing null-pointer dereferences. All `unsafe` blocks are executed only after the pointer is confirmed valid, in line with the rule of minimising unsafe scope.

```rust
use std::os::raw::c_int;
unsafe extern "C" {
    fn alloc_huge_space() -> *mut c_int;
}
fn safe_alloc() -> Option<*mut c_int>{
    // # Safety
    let ptr = unsafe {
        alloc_huge_space()
    };
    if ptr.is_null() {
        None
    }
    else {
        Some(ptr)
    }
}
fn use_allocated_space() -> Option<()> {
    let ptr = safe_alloc()?;
    // # Safety
    unsafe {
        // 假设分配了100 个元素
        let slice = std::slice::from_raw_parts_mut(ptr, 100);
        slice[0] = 100;
    }
    Some(())
}
fn main() {
    if use_allocated_space().is_none() {
```

eprintln!("内存分配失败");

```rust
}
}
```

Negative example: After using `unsafe` to call the C function `alloc_huge_space()` and obtain a raw pointer, a slice is constructed and written to without a null check. If a null pointer is returned, undefined behaviour such as a segmentation fault occurs, breaking memory safety.

```rust
unsafe extern "C" {
    fn alloc_huge_space() -> *mut c_int;
}
use std::os::raw::c_int;
fn dangerous_use() -> *mut c_int {
```

<!-- PDF page 42 -->

```rust
// # Safety
let ptr = unsafe {
    alloc_huge_space()
};  // 未验证 ptr 是否为空指针，直接用于构造slice
// # Safety
let slice = unsafe {
    std::slice::from_raw_parts_mut(ptr, 100)
};
slice[0] = 100;
ptr
}
fn main() {
    let _ = dangerous_use();
}
```

### Rule 15.2.3 RAII should be used when managing external resources.

Positive example: Define `CResource` with `new` and `process` methods and implement `Drop` for it. Because external resources (heap memory, files, hardware interfaces, etc.) are managed with RAII, the destructor runs automatically when `CResource` goes out of scope and releases the resource, avoiding missed or duplicate releases.

```rust
unsafe extern "C" {
    fn new_resource() -> *mut Resource;
    fn process_resource(resource: *mutResource);
    fn free_resource(resource: *mut Resource);
}
use std::ffi::c_void;
type Resource = c_void;
#[repr(C)]
struct CResource(*mut Resource);
impl CResource {
    fn new() -> Self {
        // # Safety
        unsafe {
            Self(new_resource())
        }  // 获取资源
    }
    fn process(&self) {  // # Safety
        unsafe {
            process_resource(self.0)
        }
    }
}
impl Drop for CResource {
    fn drop(&mut self) {
        // # Safety
        unsafe {
            free_resource(self.0)
        }  // 自动调用析构函数释放资源 }
    }
    fn main() {
        let res = CResource::new();
        res.process();
    }
```

Negative example: `CResource` is defined with `new` and `process` methods, but resource release is not tied to object destruction. Without RAII, release is manual, creating risks of missing or duplicate releases and undermining the safety and reliability of resource management.

```rust
unsafe extern "C" {
    fn new_resource() -> *mut Resource;
    fn process_resource(resource: *mut Resource);
    fn free_resource(resource: *mut Resource);
}
use std::ffi::c_void;
```

<!-- PDF page 43 -->

```rust
type Resource = c_void;
#[repr(C)]
struct CResource(*mut Resource);
impl CResource {
    fn new() -> Self {
        // # Safety
        unsafe {
            Self(new_resource())
        }  // 获取资源
    }
    fn process(&self) {
        // # Safety
        unsafe {
            process_resource(self.0)
        }
    }
    fn free(&mut self) {
        // # Safety
        unsafe {
            free_resource(self.0)
        }  // 需手动调用析构函数释放资源 }
    }
    fn main() {
        let mut res = CResource::new();
        res.process();
        res.free();
    }
```

### Rule 15.2.4 C-compatible string types shall be used for parameter passing across an FFI boundary.

Positive example: Use `CString`, the C-compatible string type from the Rust standard library, for cross-language FFI arguments. `CString` enables safe string interaction between Rust and C and avoids undefined behaviour from passing `&str` or `String` directly.

```rust
use std::ffi::CString;
use std::os::raw::c_char;
unsafe extern "C" {
    fn greet(name: *const c_char);
}
fn main() {
    let name = "Rust";
    let name = CString::new(name).unwrap();  // 利用CString传递参数
    // # Safety
    unsafe {
        greet(name.as_ptr())
    };
}
```

Negative example: Passing Rust's `&str` directly to a C function by converting it to a C character pointer risks undefined behaviour such as out-of-bounds memory reads and compromises cross-language safety.

```rust
use std::os::raw::c_char;
unsafe extern "C" {
    fn greet(name: *const c_char);
}
fn main() {
    let name = "Rust";
    // # Safety
    unsafe {
        greet(name.as_ptr() as _)
    };
    // 强行将&str转为*const c_char传递给 C 函数
    // 可能会导致 C 函数读取内存越界（因为找不到\0结束符），触发未定义行为
}
```

### Rule 15.2.5 Cross-language FFI calls shall keep data memory layouts compatible across the boundary.

<!-- PDF page 44 -->

Positive example 1: Use `#[repr(C)]` so that a struct has the same memory layout as in C. With `#[repr(C)]`, field order, alignment and padding follow the target platform's C ABI, making the layout identical to the C definition. Data is then interpreted correctly across the boundary, avoiding undefined behaviour caused by layout differences.

```rust
use std::os::raw::{c_int, c_double};
// 假设 C 语言头文件中定义如下结构体：
// typedef struct {
// double x; // 偏移 0，大小 8
// double y; // 偏移 8，大小 8
// } Transform; // typedef struct {
// double x; // 偏移 0，大小 8
// double y; // 偏移 8，大小 8
// int z; // 偏移 16，大小 4，尾部填充 4 字节（对齐至 8）
// Transform transform; // 偏移 24，大小 16
// } Point;
// Rust 端通过 #[repr(C)] 采用与 C 相同的内存布局 #[repr(C)] // 嵌套结构体也需要添加 #[repr(C)]
pub struct Transform {
    x: c_double,
    y: c_double,
}
#[repr(C)]
pub struct Point {
    x: c_double,
    y: c_double,
    z: c_int,
    // 编译器根据平台自动插入与 C 一致的尾部填充
    transform: Transform,
}
extern "C" {
    fn process_point(p: *const Point);  // C 函数按 Point* 访问字段 }
    /// # Safety
    pub fn call_c(point: &Point) {
        // # Safety
        unsafe {
            // 传递的指针指向的内存布局与 C 函数期待的完全一致
            process_point(point);
        }
    }
```

Positive example 2: Use `#[repr(C, packed)]` for C's packed one-byte-aligned layout, suitable for network protocol packets and other cases requiring precise memory layout.

```rust
use std::os::raw::{c_uint, c_ushort};
// C 语言中对应的 packed 结构体（用于网络协议头部，无填充）// #pragma pack(1) // 强制 1 字节对齐
// typedef struct {
// uint32_t version; // 偏移 0，大小 4
// uint16_t type; // 偏移 4，大小 2
// uint16_t length; // 偏移 6，大小 2
// } PacketHeader; // 总大小 = 4 + 2 + 2 = 8 字节
// Rust 端通过 #[repr(C, packed)] 实现相同布局：1 字节对齐，无填充#[repr(C, packed)]
pub struct PacketHeader {
```

<!-- PDF page 45 -->

version: c_uint, // 4 字节
type_: c_ushort, // 2 字节 length: c_ushort, // 2 字节

```rust
// 由于 packed，字段间无填充，总大小严格为 8 字节
}
extern "C" {
    fn process_packet(header: *const PacketHeader);
}  /// # Safety
pub fn send_packet(header: &PacketHeader) {
    // # Safety
    unsafe {
        // 传递的指针指向的内存布局与 C 中 packed 结构体完全一致
        process_packet(header);
    }
}
```

### Rule 15.2.6 Non-reentrant C functions shall be replaced with reentrant functions or safe Rust alternatives.

NOTE 1: Common non-reentrant functions in the C standard library include `getenv`, `strtok`, `strerror`, `asctime`, `ctime`, `localtime`, `gmtime`, `setlocale`, `localeconv`, `syslog`, `getlogin` and others.

NOTE 2: Safe Rust alternatives include memory copying and initialisation, string concatenation and formatting, and standard-input reading.

Positive example 1: Using a reentrant POSIX API in a multithreaded environment avoids thread-safety risks. Here `localtime_r` is the thread-safe version of `localtime`. `use std::sync::{Arc, Barrier};`

```rust
use std::thread;
fn main() {
    let barrier = Arc::new(Barrier::new(2));
    let b1 = barrier.clone();
    let t1 = thread::spawn(move || unsafe {
        let t: libc::time_t = 1_704_000_000;
        let mut tm_buf = std::mem::zeroed::<libc::tm>();
        let p = libc::localtime_r(&t, &mut tm_buf);  // 使用可重入函数 localtime_r
        b1.wait();
        if !p.is_null() {
            println!("thread A: tm_year={}", (*p).tm_year);
        }
    });
    let b2 = barrier.clone();
    let t2 = thread::spawn(move || unsafe {
        b2.wait();
        let t: libc::time_t = 1_704_000_001;
        let mut tm_buf = std::mem::zeroed::<libc::tm>();
        let _ = libc::localtime_r(&t, &mut tm_buf);  // 在另一个线程中再次使用localtime_r，无线程安全风险
    });
    t1.join().unwrap();
    t2.join().unwrap();
}
```

Positive example 2: Use the reentrant POSIX function `localtime_r` to ensure correct results.

```rust
use std::mem::MaybeUninit;
fn main() {
    let t: libc::time_t = 1_704_000_000;
    let mut out = MaybeUninit::<libc::tm>::uninit();
```

<!-- PDF page 46 -->

```rust
// # Safety
unsafe {
    if !libc::localtime_r(&t, out.as_mut_ptr()).is_null() {  // 使用可重入函数
        let tm = out.assume_init();
        println!("tm_year={}", tm.tm_year);
    }
}
}
```

Negative example: Calling the non-reentrant C function `localtime` in a multithreaded environment can cause the returned static buffer to be overwritten by concurrent calls, producing data races and unpredictable results.

```rust
use std::sync::{Arc, Barrier};
use std::thread;
fn main() {
    let barrier = Arc::new(Barrier::new(2));
    let b1 = barrier.clone();
    let t1 = thread::spawn(move || unsafe{
        let t: libc::time_t = 1_704_000_000;
        let p = libc::localtime(&t);  // 在一个线程中使用localtime函数
        b1.wait();
        if !p.is_null() {
            println!("thread A: tm_year={}", (*p).tm_year);
        }
    });
    let b2 = barrier.clone();
    let t2 = thread::spawn(move || unsafe {
        b2.wait();
        let t: libc::time_t = 1_704_000_001;
        let _ = libc::localtime(&t);  // 在另外一个线程中再次使用不可重入函数可能引发错误
    });
    t1.join().unwrap();
    t2.join().unwrap();
}
```

### Rule 15.2.7 Rust functions shall be used for buffer operations in FFI programming; if C memory functions are used, boundary checks shall be performed in advance.

NOTE 1: C standard-library functions such as `memcpy`, `strcpy`, `strcat` and `sprintf` lack automatic boundary checking.

NOTE 2: Rust standard-library functions include `copy_from_slice`, `clone_from_slice`, `format!` and others.

Positive example 1: Use `copy_from_slice` from the Rust standard library for memory copying: first check the upper bound, then call `copy_from_slice` on equal-length slices; the standard library guarantees no out-of-bounds access.

```rust
const BUF_LEN: usize = 16;
fn copy_user_data_safe(user_input: &[u8]) -> Option<[u8; BUF_LEN]> {
    if user_input.len() > BUF_LEN {
        return None;
    }
    let mut buffer = [0u8; BUF_LEN];
    buffer[..user_input.len()].copy_from_slice(user_input);
    Some(buffer)
}
fn main() {
    let valid_input = [0x11u8; 8];
    let oversized_input = [0xAAu8; 32];
```

<!-- PDF page 47 -->

```rust
for input in [&valid_input[..], &oversized_input[..]] {
    match copy_user_data_safe(input) {
        Some(buffer) => println!("copysucceeded: {:02X?}", buffer),
        None => println!("copy failed: input exceeds buffer capacity"),
    }
}
}
```

Positive example 2: `ffi_memcpy_with_check` copies a valid NUL-terminated C string `src_str` completely into the destination buffer `dest_buf`, including the terminator. Before copying, it checks that both `dest_buf` and `src_str` are non-null; obtains the effective character length with `strlen`; computes the total space including `'\0'`; and verifies that the total does not exceed `dest_buf_len`. Only after all checks pass does it call the memory-copy function, fundamentally avoiding buffer overflow. The function assumes the caller guarantees `src_str` is a valid C string; if a non-terminated character array is passed, `strlen` will read out of bounds (a caller error).

```rust
use std::os::raw::{c_char, c_void};
unsafe extern "C" {
    fn memcpy(dest: *mut c_void, src: *const c_void, n: usize);
    fn strlen(s: *const c_char) -> usize;
}
pub fn ffi_memcpy_with_check(  // 将C风格字符串src_str复制至缓冲区dest_buf
dest_buf: *mut u8,
dest_buf_len: usize,
src_str: *const c_char,
) -> Result<(), &'static str> {
    if dest_buf.is_null() {  // 检查目标缓冲区是否非空 return Err("目标缓冲区指针为空");
    }
    if src_str.is_null() {  // 检查源字符串是否非空
        return Err("源字符串指针为空");
    }
    let src_len = unsafe {
        strlen(src_str)  // 补充防御性说明：若src_str无’\0’，strlen会内存越界（属于调用方错误）
    };
    let total_needed = src_len + 1;  // 计算总需要的空间（有效字符 + ‘\0’终止符）
    if total_needed > dest_buf_len {  // 检查数据源的长度是否超过缓冲区的容量
        return Err("源数据长度（含终止符\\0）超出目标缓冲区容量，可能导致溢出");
    }
    // # Safety // 已保障数据源和目标缓冲区的地址非空，且数据源长度不超过缓冲区容量
    unsafe {
        memcpy(
        dest_buf as *mut c_void,
        src_str as *const c_void,
        total_needed,
        );
    }
    Ok(())
}
```

Negative example 1: When using `ptr::copy_nonoverlapping`, similar to C's `memcpy`, for memory copying, if the source data is larger than the destination buffer, a buffer overflow occurs. It can crash the program, corrupt other stack variables, overwrite a return address and enable malicious code execution (stack-overflow attack).

```rust
use std::ptr;
fn copy_user_data(user_input: &[u8]) {
    let mut buffer = [0u8; 16];
```

<!-- PDF page 48 -->

```rust
// # Safety
unsafe {  // 未检查 user_input 长度，可能导致越界写（UB）
    ptr::copy_nonoverlapping(user_input.as_ptr(),buffer.as_mut_ptr(),user_input.len());
}
println!("copied data: {:?}", buffer);
}
fn main() {
    let malicious_input = [0xAAu8; 32];
    copy_user_data(&malicious_input);
}
```

Negative example 2: `unsafe_strcat_no_check` directly calls C's `strcat` for string concatenation without any safety checks, exposing `strcat`'s native risks and causing undefined behaviour such as buffer overflow, segmentation faults and out-of-bounds memory access.

```rust
use std::os::raw::c_char;
use std::ptr;// 绑定C标准库strcat函数（注意：strcat本身是不安全的，无任何边界检查）
unsafe extern "C" {
    fn strcat(dest: *mut c_char, src: *const c_char) -> *mut c_char;
}
// 不安全的strcat封装，无任何安全检查
// 未校验空指针、未校验缓冲区容量、未校验目标缓冲区的’\0’终止符
/// # Safety
pub unsafe fn unsafe_strcat_no_check( dest_buf: *mut c_char,
src_str: *const c_char
) {
    // 1.未校验 dest_buf/ src_str 是否为空指针
    // 2.未校验拼接后的字符串长度是否超出缓冲区总容量
    // 3.未校验目标缓冲区是否以 '\0' 结尾
    unsafe {
        strcat(dest_buf, src_str)
    };
}
fn main() {
    // # Safety
    unsafe {
        // 场景1：目标缓冲区剩余容量不足，拼接后溢出
        let mut small_buf = b"initial:\0\0\0\0\0\0\0".to_vec();  // 目标缓冲区总容量15字节，初始字符串已占8字节
        let long_src = b"this is a long string\0";  // 源字符串长度22字节
        // # Safety
        unsafe_strcat_no_check( small_buf.as_mut_ptr()as *mut c_char,
        long_src.as_ptr() as *const c_char
        );
        // 场景2：传入空指针，触发段错误
        // # Safety
        unsafe_strcat_no_check(
        ptr::null_mut(),  // 空的目标缓冲区指针 b"test\0".as_ptr() as *constc_char
        );
        // 场景3：目标缓冲区无 '\0' 终止符，strcat 会越界查找（未定义行为）
        let mut no_terminator_buf = b"no null terminator".to_vec();  // 无 '\0'
        // # Safety
        unsafe_strcat_no_check(
        no_terminator_buf.as_mut_ptr() as *mut c_char,
        b"append\0".as_ptr() as *const c_char );
    }
```

<!-- PDF page 49 -->
