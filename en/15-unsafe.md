# 15 Safety — The `unsafe` Keyword

## The `unsafe` Keyword

### Rule 15.1.1 The `unsafe` marker shall be used only when safe Rust cannot meet the requirement.

NOTE 1: Manual conversion from an immutable reference or pointer to a mutable one is not implemented through the `unsafe` keyword, but through the containers `Cell<T>` or `RefCell<T>`.

NOTE 2: In Rust, traits for low-level memory management, traits for raw-pointer operations and traits affecting thread safety are all marked `unsafe`.

Positive example: The function `gpioa_odr_set` writes to a register of GPIOA to control its state. The operation directly accesses the memory address of a hardware register, which safe Rust cannot express. The compiler cannot verify the validity or writability of the address or the value written, so `unsafe` is required.

```rust
const GPIOA_ODR: usize = 0x4000100c;  // GPIOA register address
/// # Safety
unsafe fn gpioa_odr_set(value: usize) {
    // writing to the address requires unsafe
    unsafe {
        ptr::write_volatile(GPIOA_ODR as *mut usize, value);  // write GPIOA ODR register
    }
}
```

Negative example: The function `get_array_element_unsafe` abuses `unsafe` to access an array element through a raw pointer. The requirement can be met entirely with safe Rust, so `unsafe` is unnecessary. Unsafe code requires the developer to perform safety checks manually, increasing the coding burden and risking memory-safety issues if a check is missed.

```rust
fn get_array_element_unsafe(arr: &[i32], index: usize) -> Option<&i32> {
    // perform manual safety checks
    if index >= arr.len() {
        return None;
    }
    /// # Safety /// prechecked below length; no out-of-bounds risk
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
    fn strlen(s: *const c_char) -> usize;  // C standard library strlen
}
// get the length of s fn get_c_string_length_good(s: &str)-> usize {
if s.is_empty() {
    return 0;
}
let c_str = std::ffi::CString::new(s).unwrap();
let ptr = c_str.as_ptr();
// # Safety
let len = unsafe {  // unsafe block wraps only the unsafe operation
    strlen(ptr)  // C strlen call is the only unsafe operation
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
// OS init pseudocode: unsafe fn init_good() {
// # Safety
// safety preconditions for memory init
unsafe {
    memory_init()
};  //initialize memory management
// # Safety:
// safety preconditions for IRQ init
unsafe {
    irq_init()
};  // initialize interrupt management
// # Safety
// safety preconditions for timer init
unsafe {
    timer_init()
};  // initialize timer management
}
```

Negative example 1: The `unsafe` block in `get_c_string_length_bad` contains a large amount of safe code, which hinders error localization.

```rust
use std::ffi::c_char; unsafe extern "C" {
fn strlen(s: *const c_char) -> usize;  // C standard library strlen
```

<!-- PDF page 36 -->

```rust
}  // get the length of s
fn get_c_string_length_bad(s: &str) -> usize {
    unsafe {  // unsafe block includes safe operations
        if s.is_empty() {
            return 0;
        }
        /// # Safety
        let c_str = std::ffi::CString::new(s).unwrap();
        let ptr = c_str.as_ptr();
        let len = strlen(ptr);  // C strlen is the only unsafe operation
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
    // list preconditions for all three modules
    unsafe {
        memory_init();  // initialize memory management
        irq_init();  // initialize interrupt management
        timer_init();  // initialize timer management }
    }
```

### Rule 15.1.3 A function that performs unsafe operations internally and does not itself satisfy the safety preconditions shall be marked as an `unsafe` function.

Positive example 1: `read_volatile` reads data at a given memory location. It checks alignment but does not check pointer validity, thread safety and other safety conditions, so it shall be marked `unsafe`.

```rust
pub unsafe fn read_volatile<T>(src: *const T) -> T {  // performs unsafe ops without meeting preconditions; marked unsafe
    /// # Safety
    unsafe {
        // only alignment is checked
        ub_checks::assert_unsafe_precondition!(
        check_language_ub,
        "ptr::read_volatile requires that the pointer argument is aligned",
        (
        addr: *const () = src as *const (), align: usize = align_of::<T>(),
        ) => ub_checks::maybe_is_aligned(addr, align)
        );
        // pointer validity and thread safety are not checked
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
    unsafe fn alloc(&self, layout: Layout) -> *mut u8;  // memory allocation
    unsafe fn dealloc(&self, ptr: *mut u8, layout: Layout);  // memory deallocation
}
/// # Safety
// std marks alloc as unsafe
pub unsafe fn alloc(layout: Layout) -> *mut u8 {
    unsafe {
        __rust_no_alloc_shim_is_unstable_v2();
        __rust_alloc(layout.size(), layout.align())
    }
}
/// # Safety // std marks dealloc as unsafe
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
unsafe fn slice_clone_to_vec<T: Copy>(s: &[T]) -> Vec<T> {  // preconditions are met; no unsafe marker needed
    let mut vec: Vec<T> = Vec::with_capacity(s.len());
    unsafe {
        copy_nonoverlapping(s.as_ptr(), vec.as_mut_ptr(), s.len());  // copy slice s into vec
        vec.set_len(s.len());  // set vec length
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
println!("num is: {}", *ptr);  // without unsafe: dereference of raw pointer error
}
}
```

Positive example 2 (item b): Call the unsafe function `get_unchecked` to access an element of array `a`. Calling an unsafe function shall be done inside an `unsafe` block.

```rust
fn main() {
    let a = vec![1, 2, 3];
    // # Safety
    unsafe {
        println!("{}", a.get_unchecked(1));  // without unsafe: call to unsafe function error
    }
}
```

Positive example 3 (item c): Modify the mutable static variable `global`. The compiler cannot guarantee thread safety when reading or writing a mutable static, so such access shall be inside an `unsafe` block.

```rust
static mut global: i32 = 100;  // mutable static
fn main() {
    // # Safety
    unsafe {
```

global = 200; // without unsafe: "use of mutable static" error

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
    };  // active union field is num
```

a.flag = true; // active field becomes flag

```rust
// # Safety
unsafe {
    println!("{}", a.flag);  // without unsafe: access to union field error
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
    unsafe {  // without unsafe: compile error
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
// wrap UnsafeCell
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
        // read through raw pointer; no aliasing reference
        unsafe {
            *self.value.get()
        }
    }
    fn set(&self, new_value: T) {
        // no references exist, so direct overwrite is safe
        unsafe {
            *self.value.get() = new_value;
        }
    }
}
fn main() {
    let my_cell = MyCell::new(10);
    my_cell.set(20);  // value changed internally via unsafe
    println!("Value: {}", my_cell.get());  // prints 20
}
```

### Rule 15.1.7 Unsafe code shall not be disguised as safe code through macros. If a macro contains unsafe operations, verify that the macro itself satisfies all safety preconditions, and document the conditions callers must satisfy in comments and project documentation.

Positive example: The macro `ptr_to_val_good` does not wrap the raw-pointer dereference in an `unsafe` block, so callers must wrap the invocation in an `unsafe` block.

```rust
macro_rules! ptr_to_val_good {
    ($ptr:expr) => {
```

*$ptr // raw pointer dereference not wrapped in unsafe

```rust
};
}
fn main() {
    let null_ptr: *const i32 = std::ptr::null();
    // # Safety
    unsafe {  // caller must use unsafe, making the check explicit
        if !null_ptr.is_null() {
            let _ = ptr_to_val_good!(null_ptr);  // null_ptr verified non-null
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
        // internal unsafe but caller sees a safe macro
        unsafe {
            *$ptr
        }
    };
}
fn main() {
    let null_ptr: *const i32 = std::ptr::null();
    // caller assumes it is safe; a null argument panics
    let _ = ptr_to_val_bad!(null_ptr);
}
```
