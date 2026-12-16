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
/// # Safety// when the caller no longer needs the memory, call Rust's free function
#[ unsafe (no_mangle)]
pub extern "C" fn free_message(ptr: *mut c_char) {
    if ptr.is_null() {
        return;
    }
    // # Safety
    unsafe {
        // convert the raw pointer back to CString to trigger Drop
        let _ = CString::from_raw(ptr);
    }
}
fn main() {
    let msg_ptr = get_message();  // use Rust's free function: creator frees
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
/// # Safety// Rust creates the string and returns a pointer
#[ unsafe (no_mangle)] pub extern "C" fn get_message() -> *mut c_char {
    let msg = CString::new("Hello from Rust!").expect("CString::new failed");
    msg.into_raw()  // convert to raw pointer
}
fn main() {
    // # Safety
    unsafe {
        // call the Rust function to get the string pointer
        let msg_ptr = get_message();
        // wrong: C frees Rust-allocated memory, breaking creator-frees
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
        // assume 100 elements are allocated
        let slice = std::slice::from_raw_parts_mut(ptr, 100);
        slice[0] = 100;
    }
    Some(())
}
fn main() {
    if use_allocated_space().is_none() {
```

eprintln!("memory allocation failed");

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
};  // ptr is not checked for null before building a slice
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
        }  // acquire resource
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
        }  // destructor releases resource automatically }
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
        }  // acquire resource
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
        }  // must manually call the destructor to release }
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
    let name = CString::new(name).unwrap();  // pass arguments via CString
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
    // force &str to *const c_char for C
    // C may read out of bounds (no NUL terminator): undefined behaviour
}
```

### Rule 15.2.5 Cross-language FFI calls shall keep data memory layouts compatible across the boundary.

<!-- PDF page 44 -->

Positive example 1: Use `#[repr(C)]` so that a struct has the same memory layout as in C. With `#[repr(C)]`, field order, alignment and padding follow the target platform's C ABI, making the layout identical to the C definition. Data is then interpreted correctly across the boundary, avoiding undefined behaviour caused by layout differences.

```rust
use std::os::raw::{c_int, c_double};
// assume the C header defines:
// typedef struct {
// double x; // offset 0, size 8
// double y; // offset 8, size 8
// } Transform; // typedef struct {
// double x; // offset 0, size 8
// double y; // offset 8, size 8
// int z; // offset 16, size 4, tail padding 4 bytes (align 8)
// Transform transform; // offset 24, size 16
// } Point;
// Rust uses #[repr(C)] for C layout; nested structs need it too
pub struct Transform {
    x: c_double,
    y: c_double,
}
#[repr(C)]
pub struct Point {
    x: c_double,
    y: c_double,
    z: c_int,
    // compiler inserts C-compatible tail padding
    transform: Transform,
}
extern "C" {
    fn process_point(p: *const Point);  // C function accesses fields via Point* }
    /// # Safety
    pub fn call_c(point: &Point) {
        // # Safety
        unsafe {
            // pointer layout exactly matches C's expectation
            process_point(point);
        }
    }
```

Positive example 2: Use `#[repr(C, packed)]` for C's packed one-byte-aligned layout, suitable for network protocol packets and other cases requiring precise memory layout.

```rust
use std::os::raw::{c_uint, c_ushort};
// C packed struct for protocol headers, no padding; #pragma pack(1)
// typedef struct {
// uint32_t version; // offset 0, size 4
// uint16_t type; // offset 4, size 2
// uint16_t length; // offset 6, size 2
// } PacketHeader; // total size = 4 + 2 + 2 = 8 bytes
// Rust uses #[repr(C, packed)] for the same 1-byte-aligned layout
pub struct PacketHeader {
```

<!-- PDF page 45 -->

version: c_uint, // 4 bytes
type_: c_ushort, // 2 bytes length: c_ushort, // 2 bytes

```rust
// packed: no padding; exactly 8 bytes
}
extern "C" {
    fn process_packet(header: *const PacketHeader);
}  /// # Safety
pub fn send_packet(header: &PacketHeader) {
    // # Safety
    unsafe {
        // pointer layout matches C's packed struct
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
        let p = libc::localtime_r(&t, &mut tm_buf);  // use reentrant localtime_r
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
        let _ = libc::localtime_r(&t, &mut tm_buf);  // localtime_r again in another thread; thread-safe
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
    if !libc::localtime_r(&t, out.as_mut_ptr()).is_null() {  // use a reentrant function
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
        let p = libc::localtime(&t);  // localtime in one thread
        b1.wait();
        if !p.is_null() {
            println!("thread A: tm_year={}", (*p).tm_year);
        }
    });
    let b2 = barrier.clone();
    let t2 = thread::spawn(move || unsafe {
        b2.wait();
        let t: libc::time_t = 1_704_000_001;
        let _ = libc::localtime(&t);  // non-reentrant function in another thread may fail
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
pub fn ffi_memcpy_with_check(  // copy C string src_str into dest_buf
dest_buf: *mut u8,
dest_buf_len: usize,
src_str: *const c_char,
) -> Result<(), &'static str> {
    if dest_buf.is_null() {  // check dest buffer is non-null; return Err("destination pointer is null");
    }
    if src_str.is_null() {  // check source string is non-null
        return Err("source string pointer is null");
    }
    let src_len = unsafe {
        strlen(src_str)  // if src_str lacks NUL, strlen reads out of bounds (caller error)
    };
    let total_needed = src_len + 1;  // compute total space (characters + NUL)
    if total_needed > dest_buf_len {  // check source length against buffer capacity
        return Err("source length including NUL exceeds destination capacity");
    }
    // # Safety // source and destination are non-null and length fits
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
unsafe {  // user_input length unchecked; out-of-bounds write (UB)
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
use std::ptr;// bind C strcat (unsafe, no bounds checks)
unsafe extern "C" {
    fn strcat(dest: *mut c_char, src: *const c_char) -> *mut c_char;
}
// unsafe strcat wrapper with no checks
// no null, capacity or NUL-terminator checks
/// # Safety
pub unsafe fn unsafe_strcat_no_check( dest_buf: *mut c_char,
src_str: *const c_char
) {
    // 1. dest_buf/src_str null not checked
    // 2. resulting length vs capacity not checked
    // 3. destination NUL terminator not checked
    unsafe {
        strcat(dest_buf, src_str)
    };
}
fn main() {
    // # Safety
    unsafe {
        // scenario 1: insufficient capacity, overflow
        let mut small_buf = b"initial:\0\0\0\0\0\0\0".to_vec();  // 15-byte buffer, 8 bytes used
        let long_src = b"this is a long string\0";  // 22-byte source string
        // # Safety
        unsafe_strcat_no_check( small_buf.as_mut_ptr()as *mut c_char,
        long_src.as_ptr() as *const c_char
        );
        // scenario 2: null pointer, segfault
        // # Safety
        unsafe_strcat_no_check(
        ptr::null_mut(),  // null destination pointer b"test\0".as_ptr() as *const c_char
        );
        // scenario 3: no NUL terminator; strcat reads out of bounds (UB)
        let mut no_terminator_buf = b"no null terminator".to_vec();  // no NUL
        // # Safety
        unsafe_strcat_no_check(
        no_terminator_buf.as_mut_ptr() as *mut c_char,
        b"append\0".as_ptr() as *const c_char );
    }
```

<!-- PDF page 49 -->
