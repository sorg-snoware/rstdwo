# 15 Safety — The `unsafe` Keyword

## The `unsafe` Keyword

### Rule 15.1.1 The `unsafe` marker shall be used only when safe Rust cannot meet the requirement.

NOTE 1: Manual conversion from an immutable reference or pointer to a mutable one is not implemented through the `unsafe` keyword, but through the containers `Cell<T>` or `RefCell<T>`.

NOTE 2: In Rust, traits for low-level memory management, traits for raw-pointer operations and traits affecting thread safety are all marked `unsafe`.

Positive example: The function `gpioa_odr_set` writes to a register of GPIOA to control its state. The operation directly accesses the memory address of a hardware register, which safe Rust cannot express. The compiler cannot verify the validity or writability of the address or the value written, so `unsafe` is required.

```rust
const GPIOA_ODR: usize = 0x4000100c;  // GPIOA寄存器地址
/// # Safety
unsafe fn gpioa_odr_set(value: usize) {
    // 向指定内存地址写入数据需要 unsafe
    unsafe {
        ptr::write_volatile(GPIOA_ODR as *mut usize, value);  // 写入GPIOA的ODR寄存器
    }
}
```

Negative example: The function `get_array_element_unsafe` abuses `unsafe` to access an array element through a raw pointer. The requirement can be met entirely with safe Rust, so `unsafe` is unnecessary. Unsafe code requires the developer to perform safety checks manually, increasing the coding burden and risking memory-safety issues if a check is missed.

```rust
fn get_array_element_unsafe(arr: &[i32], index: usize) -> Option<&i32> {
    // 手动进行安全检查
    if index >= arr.len() {
        return None;
    }
    /// # Safety /// 已通过前置校验，小于数组长度，不存在越界风险
    unsafe {
```

<!-- PDF page 35 -->

```rust
Some(&*arr.as_ptr().add(index))
}
}
fn main() {
    let numbers = [1, 2, 3, 4];
    println!("{}", get_array_element_unsafe(&numbers, 5));
}
```

### Rule 15.1.2 The scope of an `unsafe` block should be kept as small as possible.

Positive example 1: `get_c_string_length_good` obtains a string length by calling the C standard-library function `strlen`. The `unsafe` block inside it contains only the `strlen` call, the single unsafe operation, making errors easy to locate.

```rust
use std::ffi::c_char;
unsafe extern "C" {
    fn strlen(s: *const c_char) -> usize;  // C标准库函数strlen
}
// 获取字符串 s 的长度 fn get_c_string_length_good(s: &str)-> usize {
if s.is_empty() {
    return 0;
}
let c_str = std::ffi::CString::new(s).unwrap();
let ptr = c_str.as_ptr();
// # Safety
let len = unsafe {  // unsafe 代码块仅包裹 unsafe 操作
    strlen(ptr)  // 调用C函数strlen，是唯一的unsafe操作
};
len
}
fn main() {
    let s = "hello world";
    println!("Length: {}", get_c_string_length_good(s));
}
```

Positive example 2: `init_good` initializes the operating system's memory-, interrupt- and timer-management modules. The three initialization functions are all unsafe and have different safety preconditions, so each is placed in its own `unsafe` block with a Safety comment stating the precondition for that module.

```rust
// 操作系统初始化伪代码 unsafe fn init_good() {
// # Safety
// 内存管理模块初始化需符合的安全条件
unsafe {
    memory_init()
};  //初始化内存管理模块
// # Safety:
// 中断管理模块初始化需符合的安全条件
unsafe {
    irq_init()
};  // 初始化中断管理模块
// # Safety
// 定时器管理模块初始化需符合安全条件
unsafe {
    timer_init()
};  // 初始化定时器管理模块
}
```

Negative example 1: The `unsafe` block in `get_c_string_length_bad` contains a large amount of safe code, which hinders error localization.

```rust
use std::ffi::c_char; unsafe extern "C" {
fn strlen(s: *const c_char) -> usize;  // C标准库函数 strlen
```

<!-- PDF page 36 -->

```rust
}  // 获取字符串 s 的长度
fn get_c_string_length_bad(s: &str) -> usize {
    unsafe {  // unsafe 中包含了安全操作
        if s.is_empty() {
            return 0;
        }
        /// # Safety
        let c_str = std::ffi::CString::new(s).unwrap();
        let ptr = c_str.as_ptr();
        let len = strlen(ptr);  // 调用 C 函数 strlen 是唯一的 unsafe 操作
        len
    }
}
fn main() {
    let s = "hello world";
    println!("Length: {}", get_c_string_length_bad(s));
}
```

Negative example 2: `init_bad` initializes the same three modules. Their initialization functions are unsafe with different safety preconditions, but `init_bad` puts all three calls into one `unsafe` block. The boundary of safety responsibility becomes unclear and maintenance cost increases.

```rust
unsafe fn init_bad() {
    // # Safety
    // 同时列举三个模块初始化需符合的安全条件
    unsafe {
        memory_init();  // 初始化内存管理模块
        irq_init();  // 初始化中断管理模块
        timer_init();  // 初始化定时器管理模块 }
    }
```

### Rule 15.1.3 A function that performs unsafe operations internally and does not itself satisfy the safety preconditions shall be marked as an `unsafe` function.

Positive example 1: `read_volatile` reads data at a given memory location. It checks alignment but does not check pointer validity, thread safety and other safety conditions, so it shall be marked `unsafe`.

```rust
pub unsafe fn read_volatile<T>(src: *const T) -> T {  // 函数执行非安全操作，且未符合安全前置条件，因此标记为unsafe函数
    /// # Safety
    unsafe {
        // 仅执行了内存对齐检查
        ub_checks::assert_unsafe_precondition!(
        check_language_ub,
        "ptr::read_volatile requires that the pointer argument is aligned",
        (
        addr: *const () = src as *const (), align: usize = align_of::<T>(),
        ) => ub_checks::maybe_is_aligned(addr, align)
        );
        // 未执行对指针有效性、线程安全性等安全条件的校验
        intrinsics::volatile_load(src)
    }
}
```

Positive example 2: Rust's memory safety rests on the allocator correctly allocating and freeing memory. The compiler cannot verify the allocator itself. The developer must confirm that the allocated address points to a valid address space, satisfies alignment requirements for the target type,

<!-- PDF page 37 -->

has the correct access permissions and has no data races in a multithreaded scenario. Memory-allocation functions therefore shall be marked `unsafe`.

```rust
/// # Safety
pub unsafe trait GlobalAlloc {
    unsafe fn alloc(&self, layout: Layout) -> *mut u8;  // 内存分配
    unsafe fn dealloc(&self, ptr: *mut u8, layout: Layout);  // 内存释放
}
/// # Safety
// Rust标准库对alloc的实现，用unsafe标记了alloc
pub unsafe fn alloc(layout: Layout) -> *mut u8 {
    unsafe {
        __rust_no_alloc_shim_is_unstable_v2();
        __rust_alloc(layout.size(), layout.align())
    }
}
/// # Safety // Rust标准库对dealloc的实现，用unsafe标记了dealloc
pub unsafe fn dealloc(ptr: *mut u8, layout: Layout) {
    unsafe {
        __rust_dealloc(ptr, layout.size(), layout.align())
    }
}
```

Negative example 1: `calculate_sum` computes the sum of vectors `a` and `b`. It performs no unsafe operations such as raw-pointer dereferencing or FFI calls; marking it `unsafe` would make callers believe the function has potential safety risks.

```rust
/// # Safety unsafe fn calculate_sum(a: Vec<i32>,b: Vec<i32>) -> i32 {
let s1 = a.iter().sum::<i32>();
let s2 = a.iter().sum::<i32>();
s1 + s2
}
```

Negative example 2: `slice_clone_to_vec` copies the data of slice `s` into vector `vec`. Using `with_capacity` ensures sufficient capacity, a valid pointer, a legal length and no overlap with `s`, satisfying the preconditions of the internal unsafe operations. The function therefore need not be marked `unsafe`.

```rust
use std::ptr::copy_nonoverlapping;
// # Safety
unsafe fn slice_clone_to_vec<T: Copy>(s: &[T]) -> Vec<T> {  // 已符合内部安全前置条件，不需要再使用unsafe标记
    let mut vec: Vec<T> = Vec::with_capacity(s.len());
    unsafe {
        copy_nonoverlapping(s.as_ptr(), vec.as_mut_ptr(), s.len());  // 将切片s中的内容复制到vec
        vec.set_len(s.len());  // 设置vec的长度
    }
    vec
}
```

### Rule 15.1.4 The following unsafe operations shall be performed inside an `unsafe` block:

- Dereferencing a raw pointer;
- Calling an unsafe function or method;
- Reading or writing a mutable static variable;
- Directly accessing a field of a union;
- Using inline assembly;
- Calling FFI.

Positive example 1 (item a): Access the value `num` through the raw pointer `ptr`. Raw-pointer dereferencing bypasses Rust's compiler checks (including lifetimes and borrowing rules) and allows the pointer type to be changed through casts, so it shall be performed in an `unsafe` block, with the programmer guaranteeing safety.

```rust
fn main() {
    let num = 5;
```

<!-- PDF page 38 -->

```rust
let ptr: *const i32 = &num;
// # Safety unsafe {
println!("num is: {}", *ptr);  // 如不使用unsafe则编译报错“dereference of raw pointer”
}
}
```

Positive example 2 (item b): Call the unsafe function `get_unchecked` to access an element of array `a`. Calling an unsafe function shall be done inside an `unsafe` block.

```rust
fn main() {
    let a = vec![1, 2, 3];
    // # Safety
    unsafe {
        println!("{}", a.get_unchecked(1));  // 如不使用unsafe则编译报错“call to unsafe function”
    }
}
```

Positive example 3 (item c): Modify the mutable static variable `global`. The compiler cannot guarantee thread safety when reading or writing a mutable static, so such access shall be inside an `unsafe` block.

```rust
static mut global: i32 = 100;  // 可变静态变量
fn main() {
    // # Safety
    unsafe {
```

global = 200; // 如不使用unsafe则编译报错“use of mutable static”

```rust
println!("global is: {}", global);
}
}
```

Positive example 4 (item d): Modify and access a field of a union. The compiler cannot verify the validity of union fields, so field access shall be inside an `unsafe` block.

```rust
union Test {
    num: i32,
    flag: bool,
}
fn main() {
    let mut a: Test = Test {
        num: 100
    };  // 此时联合体a的活跃字段为num
```

a.flag = true; // 此时活跃字段变为flag

```rust
// # Safety
unsafe {
    println!("{}", a.flag);  // 如不使用unsafe则编译报错“access to union field”
}
}
```

Positive example 5 (item e): Use inline assembly to compute the sum of `a` and `b`. The compiler cannot verify the validity of assembly instructions, so inline assembly shall be used inside an `unsafe` block.

```rust
fn main() {
    let num1: u64 = 100;
    let num2: u64 = 250;
    let result: u64;
    // # Safety
    unsafe {  // 如不使用unsafe则编译报错
        core::arch::asm!(
        "add rax, rsi",
        lateout("rax") result,
        in("rax") num1,
        in("rsi") num2,
        );
    }
    println!("{} + {} = {}", num1, num2,result);
}
```

<!-- PDF page 39 -->

Positive example 6 (item f): Call the C function `strlen` to compute a string length. The Rust compiler cannot check functions implemented in other languages, so such calls shall be executed inside an `unsafe` block. See positive example 1 of Rule 15.1.2.

### Rule 15.1.5 Unsafe code shall not be introduced to bypass compiler checks.

### Rule 15.1.6 An immutable borrow or immutable pointer shall not be converted into a mutable borrow through an unsafe operation.

NOTE: Relying on `UnsafeCell` is the only correct way to achieve interior mutability.

Positive example: `MyCell` wraps `UnsafeCell` to provide interior mutability. `get` reads and copies the value through a raw pointer and `set` writes a new value directly. Because no reference into the interior is produced, both unsafe operations are actually safe, yielding a mutable cell with no runtime overhead.

```rust
use std::cell::UnsafeCell;
// 封装UnsafeCell
struct MyCell<T> {
    value: UnsafeCell<T>,
}
impl<T: Copy> MyCell<T> {
    fn new(value: T) -> Self {
        MyCell {
            value: UnsafeCell::new(value)
        }
    }
    fn get(&self) -> T {
        // 只进行裸指针的读取，不产生别名引用
        unsafe {
            *self.value.get()
        }
    }
    fn set(&self, new_value: T) {
        // 由于没有任何引用指向内部数据，直接覆盖写入是安全的
        unsafe {
            *self.value.get() = new_value;
        }
    }
}
fn main() {
    let my_cell = MyCell::new(10);
    my_cell.set(20);  // 内部通过 unsafe 修改了值
    println!("Value: {}", my_cell.get());  // 输出 20
}
```

### Rule 15.1.7 Unsafe code shall not be disguised as safe code through macros. If a macro contains unsafe operations, verify that the macro itself satisfies all safety preconditions, and document the conditions callers must satisfy in comments and project documentation.

Positive example: The macro `ptr_to_val_good` does not wrap the raw-pointer dereference in an `unsafe` block, so callers must wrap the invocation in an `unsafe` block.

```rust
macro_rules! ptr_to_val_good {
    ($ptr:expr) => {
```

*$ptr // 没有使用unsafe包裹裸指针解引用操作

```rust
};
}
fn main() {
    let null_ptr: *const i32 = std::ptr::null();
    // # Safety
    unsafe {  // 调用者需在unsafe块内调用ptr_to_val_good，从而明确此处需进行安全检查
        if !null_ptr.is_null() {
            let _ = ptr_to_val_good!(null_ptr);  // 已验证null_ptr不为空
        }
    }
}
```

<!-- PDF page 40 -->

Negative example: The macro `ptr_to_val_bad` wraps the raw-pointer dereference in an internal `unsafe` block, so callers need not use `unsafe`, giving the false impression that the macro is safe. In this example the argument is a null pointer and a panic occurs at run time.

```rust
macro_rules! ptr_to_val_bad {
    ($ptr:expr) => {
        // # Safety
        // 内部包含unsafe操作，但外部调用ptr_to_val_bad时没有使用unsafe标记
        unsafe {
            *$ptr
        }
    };
}
fn main() {
    let null_ptr: *const i32 = std::ptr::null();
    // 调用者误以为宏可以被安全调用，但参数为空指针将触发panic
    let _ = ptr_to_val_bad!(null_ptr);
}
```
