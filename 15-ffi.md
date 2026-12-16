# 15 安全 — 外部函数接口

## 外部函数接口

### 规则15.2.1 在FFI 边界上传递数据时，内存应由创建者释放。

注： 内存申请和释放由同一语言实现。

正例：get_message()通过message.into_raw()转移CString所有权，使Rust不再管理其内存，生命周期责任完全交由调用
方；free_message()在unsafe块中用CString::from_raw重新接管并释放内存，空指针时提前返回以保障其安全；

```rust
main()中显式配对调用这两个函数，遵循“谁创建谁释放”原则，保障内存安全，避免泄漏或双重释放。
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

反例：Rust使用自身分配器创建CString并通过into_raw()转出裸指针，交由C的free_message（对应C标准库的free） 来释放该内存，违反了“谁创建谁释放”的原则。由于Rust和C使用不同的内存分配器（如Rust的全局分配器、
C的malloc或free）不匹配，进而可能引发未定义行为、程序崩溃、堆内存损坏或内存安全漏洞，破坏系统稳
定性和安全性。

```rust
unsafe extern "C" {
    fn free_message(ptr: *mut c_char);
}
use std::ffi::CString; use std::os::raw::c_char;
```

<!-- PDF 页 41 -->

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

### 规则15.2.2 FFI 调用的返回值在使用之前应进行空指针、出错码和安全封装等检查。

正例：通过Option封装FFI调用的不确定性，将空指针这一C风格的“隐式失败”转化为Rust的“显式控制流”，有效防
止空指针解引用。同时，所有unsafe块仅在确认指针有效后执行，符合最小化unsafe代码范围规则。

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

反例：使用unsafe标记C函数alloc_huge_space()获取裸指针后，未进行空指针检查就构造了切片并写入数据。若返回
空指针，将导致未定义行为（如段错误），破坏内存安全。

```rust
unsafe extern "C" {
    fn alloc_huge_space() -> *mut c_int;
}
use std::os::raw::c_int;
fn dangerous_use() -> *mut c_int {
```

<!-- PDF 页 42 -->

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

### 规则15.2.3 在管理外部资源时宜使用RAII 方式。

正例：定义了CResource结构体并实现了new、process方法，且为其实现了Drop trait。由于使用了RAII方式管理外部
资源（堆内存、文件、硬件接口等），在CResource结构体超出作用域范围的时候，会自动执行析构函数，并
释放相关的资源，可以避免漏释放或重复释放等问题。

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

反例：定义了CResource结构体并实现了new、process方法，但未将资源释放与对象销毁绑定。由于未使用RAII方式
管理外部资源，依赖于手动执行资源释放，存在“漏释放”或“重复释放”的风险，破坏了资源管理的安全性与
可靠性。

```rust
unsafe extern "C" {
    fn new_resource() -> *mut Resource;
    fn process_resource(resource: *mut Resource);
    fn free_resource(resource: *mut Resource);
}
use std::ffi::c_void;
```

<!-- PDF 页 43 -->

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

### 规则15.2.4 在FFI 边界上应使用与C语言兼容的字符串类型进行参数传递。

正例：使用Rust标准库C兼容字符串的CString进行FFI跨语言参数传递。通过CString实现Rust与C函数的安全字符串
交互，避免直接使用&str/String带来的未定义行为。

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

反例：直接使用Rust的&str类型跨语言与C函数进行交互，将&str转为C语言字符指针，存在内存越界等未定义行为
风险，破坏跨语言交互的安全性。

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

### 规则15.2.5 FFI 跨语言调用应保持跨边界数据的内存布局兼容。

<!-- PDF 页 44 -->

正例1:使用#[repr(C)]属性使结构体与C语言内存布局保持一致，添加#[repr(C)]后，Rust结构体的字段顺序、对齐和
填充均遵循目标平台的C语言ABI规则，使与C语言定义的结构体内存布局完全一致。因此，跨语言调用时数 据能够被正确解析，避免了因布局差异导致的未定义行为。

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

正例2：使用#[repr(C,packed)] 属性实现C语言紧凑的1字节对齐布局，适用于网络协议数据包等需要精确控制内存
布局的场景。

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

<!-- PDF 页 45 -->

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

### 规则15.2.6 应将C 语言不可重入函数调用替换为可重入函数或Rust 安全替代方案。

注1：C语言标准库中，常见的不可重入函数包括getenv、strtok、strerror、asctime、ctime、localtime、gmtime、setlocale、
localeconv、syslog、getlogin等。
注2：Rust安全替代方案包括内存复制与初始化、字符串拼接与格式化、标准输入读取等。
正例1：在多线程环境下使用POSIX API的可重入函数，不会产生多线程安全风险。本例中localtime_r为localtime的
线程安全版。 use std::sync::{Arc, Barrier};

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

正例2：使用POSIX的可重入函数localtime_r，保障结果准确。

```rust
use std::mem::MaybeUninit;
fn main() {
    let t: libc::time_t = 1_704_000_000;
    let mut out = MaybeUninit::<libc::tm>::uninit();
```

<!-- PDF 页 46 -->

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

反例:在多线程环境下调用C语言不可重入函数localtime，可能导致返回的静态缓冲区被并发调用覆盖，从而出现数
据竞争与不可预测结果。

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

### 规则15.2.7 FFI 编程缓冲区操作场景应使用Rust 函数，若使用C 内存函数应提前进行边界校验。

注1：C语言标准库中，memcpy、strcpy、strcat、sprintf 等函数缺乏自动边界检查机制。
注2：Rust 标准库提供的函数包括copy_from_slice、clone_from_slice、format! 等。 正例1：使用Rust标准库的copy_from_slice进行内存复制：先做上界检查，再对等长切片调用copy_from_slice，由标
准库保证不会越界。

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

<!-- PDF 页 47 -->

```rust
for input in [&valid_input[..], &oversized_input[..]] {
    match copy_user_data_safe(input) {
        Some(buffer) => println!("copysucceeded: {:02X?}", buffer),
        None => println!("copy failed: input exceeds buffer capacity"),
    }
}
}
```

正例2：函数ffi_memcpy_with_check 用于将合法的、以‘\0’结尾的C风格字符串src_str完整复制至目标缓冲区dest_buf
（复制内容包含字符串终止符‘\0’）。在执行复制前，函数先校验目标缓冲区指针dest_buf和源字符串指针
src_str均非空；再通过C标准库strlen获取源字符串有效字符长度，计算包含‘\0’的总需空间，验证总空间不 超过目标缓冲区容量dest_buf_len；所有检查通过后，调用内存复制函数完成复制，从根本上避免缓冲区溢
出风险。函数假定调用方保证src_str指向合法的C风格字符串（以‘\0’结尾），若传入无‘\0’的非法字符数组，
strlen会触发内存越界（属于调用方错误）。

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

反例1：使用类似C语言memcpy函数的ptr::copy_nonoverlapping函数进行内存复制时，如果源数据大小超过目标缓冲
区容量，将导致缓冲区溢出。缓冲区溢出可能导致程序崩溃、栈上其他变量被篡改、返回地址被覆盖从而
执行恶意代码（栈溢出攻击）。

```rust
use std::ptr;
fn copy_user_data(user_input: &[u8]) {
    let mut buffer = [0u8; 16];
```

<!-- PDF 页 48 -->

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

反例2：函数unsafe_strcat_no_check 直接调用C 标准库的strcat 实现字符串拼接，未做任何安全校验，会直接暴露
strcat 的原生风险，导致缓冲区溢出、段错误、内存访问越界等未定义行为。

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

<!-- PDF 页 49 -->
