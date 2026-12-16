# 15 安全 — unsafe 关键字

## unsafe 关键字

### 规则15.1.1 仅当安全Rust 无法符合需求时，才可以使用unsafe 标记。

注1：不可变引用或指针向可变引用或指针的手工转换，不通过unsafe关键字实现，而是依托容器Cell<T>或
RefCell<T>实现。
注2：Rust中，底层内存管理的特型、裸指针相关操作的特型及影响线程安全的特型，均使用unsafe标记。
正例：函数gpioa_odr_set用于向GPIOA的寄存器中写入数据，从而控制GPIOA的状态。该操作直接访问硬件寄存器
的内存地址，是安全Rust无法满足的。编译器无法验证该地址的合法性、可写性及写入值是否合规，因此必
须使用unsafe。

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

反例：函数get_array_element_unsafe滥用unsafe关键字，通过裸指针访问数组元素。该需求完全可以通过安全Rust实
现，此处使用unsafe并无必要。unsafe代码需要开发者手动完成安全校验增加了编码负担，也容易因校验疏漏 引发内存安全问题。

```rust
fn get_array_element_unsafe(arr: &[i32], index: usize) -> Option<&i32> {
    // 手动进行安全检查
    if index >= arr.len() {
        return None;
    }
    /// # Safety /// 已通过前置校验，小于数组长度，不存在越界风险
    unsafe {
```

<!-- PDF 页 35 -->

```rust
Some(&*arr.as_ptr().add(index))
}
}
fn main() {
    let numbers = [1, 2, 3, 4];
    println!("{}", get_array_element_unsafe(&numbers, 5));
}
```

### 规则15.1.2 应尽量缩小unsafe 代码块的范围。

正例1：函数get_c_string_length_good通过调用C标准库函数strlen来获取字符串长度。函数get_c_string_length_good内

部的unsafe代码块仅包含了调用strlen这一unsafe操作，便于查错定位。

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

正例2：函数init_good用于初始化操作系统的内存管理、中断管理与定时器管理模块。三个模块的初始化函数都为
unsafe函数，且需要符合的安全前置条件不同，因此须为每个模块的初始化操作单独创建unsafe代码块，并
在每个代码块旁通过Safety注释明确标注该模块初始化需满足的安全前置条件，以保障每个unsafe操作的安
全性。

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

反例1：函数get_c_string_length_bad内部的unsafe代码块中包含了大量安全操作，不利于错误定位。

```rust
use std::ffi::c_char; unsafe extern "C" {
fn strlen(s: *const c_char) -> usize;  // C标准库函数 strlen
```

<!-- PDF 页 36 -->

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

反例2：函数init_bad用于初始化操作系统的内存管理、中断管理与定时器管理模块。三个模块的初始化函数都为
unsafe函数，且需要符合的安全前置条件不同。但init_bad将三个unsafe函数的调用放入一个unsafe代码块内
部，导致安全责任边界模糊，增加代码维护成本。// 操作系统初始化伪代码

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

### 规则15.1.3 内部执行非安全操作且自身未符合安全前置条件的函数，应标记为unsafe 函数。

正例1:函数read_volatile用于读取指定内存位置的数据。该函数检查了内存地址对齐，并未涵盖指针有效性、线程安
全性等安全条件的校验，因此须被标记为unsafe函数。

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

正例2：Rust的内存安全建立在内存分配器能够正确分配和释放内存的基础之上，然而编译器无法验证内存分配器
自身的安全性，开发者需确认分配的内存地址指向合法的地址空间、符合目标类型的内存对齐要求、具备
<!-- PDF 页 37 -->

正确的内存访问权限以及在多线程场景下无数据竞争等安全条件，因此内存分配相关的函数须被标记为
unsafe函数。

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

反例1：函数calculate_sum用于计算可变数组a和b的和。该函数内部未执行裸指针解引用、FFI调用等非安全操作，
标记为unsafe函数会导致调用者认为该函数存在潜在安全风险。

```rust
/// # Safety unsafe fn calculate_sum(a: Vec<i32>,b: Vec<i32>) -> i32 {
let s1 = a.iter().sum::<i32>();
let s2 = a.iter().sum::<i32>();
s1 + s2
}
```

反例2：函数slice_clone_to_vec用于将切片s的数据复制到动态向量vec中。该函数内部通过with_capacity方法使vec容
量充足、指针有效、长度合法且不与切片s重叠，达到内部unsafe操作的安全前置条件，因此该函数无需被标
记为unsafe函数。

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

### 规则15.1.4 下列非安全操作应在unsafe 代码块中执行：

- 裸指针解引用；
- unsafe函数或方法的调用；
- 可变静态变量的读写；
- 联合体字段的直接访问；
- 内嵌汇编的使用；
f) FFI的调用。
正例1：对应条目a)。通过裸指针ptr访问数据num。裸指针解引用绕过了Rust编译器的安全检查（包括生存期和借用
规则），且允许通过类型转换改变指针类型，须在unsafe代码块内执行，由程序员保证操作的安全性。

```rust
fn main() {
    let num = 5;
```

<!-- PDF 页 38 -->

```rust
let ptr: *const i32 = &num;
// # Safety unsafe {
println!("num is: {}", *ptr);  // 如不使用unsafe则编译报错“dereference of raw pointer”
}
}
```

正例2：本例对应条目b)。本例中调用unsafe函数get_unchecked来访问数组a中的元素。调用unsafe函数须在unsafe代
码块内执行。

```rust
fn main() {
    let a = vec![1, 2, 3];
    // # Safety
    unsafe {
        println!("{}", a.get_unchecked(1));  // 如不使用unsafe则编译报错“call to unsafe function”
    }
}
```

正例3：本例对应条目c)。本例中修改了可变静态变量global的值。由于编译器无法保证可变静态变量读写操作的线
程安全性，因此可变静态变量的读写操作须在unsafe代码块内执行。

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

正例4：本例对应条目d)。本例中修改并访问了联合体变量的字段。由于编译器无法校验联合体字段的有效性，存在
类型安全风险，因此联合体字段的访问操作须在unsafe代码块内执行。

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

正例5：本例对应条目e)。本例中使用内嵌汇编计算a与b的和。编译器无法校验汇编指令的合法性，因此内嵌汇编的

使用须在unsafe代码块内执行。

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

<!-- PDF 页 39 -->

正例6：对应条目f）。通过调用C语言实现的函数strlen来计算字符串的长度。Rust编译器无法对其他语言实现的函
数进行安全检查，因此调用其他语言编写的函数在unsafe代码块内执行。示例见规则15.1.2正例1。

### 规则15.1.5 不应为了避开编译器检查而引入unsafe 代码。

### 规则15.1.6 不应通过unsafe 操作将不可变借用或不可变指针转换为可变借用。

注： 依托UnsafeCell是实现内部可变性的唯一正确途径。
正例：利用UnsafeCell封装了具有内部可变性的MyCell。get通过裸指针读取并复制值，set直接写入新值。由于不产
生指向内部的引用，两个unsafe操作实际是安全的，实现了无运行时开销的可变单元。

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

### 规则15.1.7 不应通过宏将unsafe 代码伪装为safe 代码。若宏内部包含unsafe 操作，应验证并确认

宏本身已符合全部安全前置条件，并在注释、项目文档说明调用者需符合的条件。
正例：宏ptr_to_val_good内部未使用unsafe代码块包裹裸指针解引用操作，因此该宏的调用者须将调用语句包裹在
unsafe代码块中。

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

<!-- PDF 页 40 -->

反例：宏ptr_to_val_bad将裸指针解引用操作封装在unsafe代码块内部，导致该宏在调用时无需使用unsafe代码块包
裹，使调用者误以为宏是安全的。示例中宏参数为空指针，运行时将触发panic。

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
