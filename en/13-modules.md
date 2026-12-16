# 13 Modules

### Rule 13 Use a module-name prefix or a defined alias to import program items from a module; avoid importing with a wildcard (`*`) directly.

NOTE 1: When a crate provides a `prelude` module, all of its program items are imported with `prelude::*`.

NOTE 2: Common types from the standard library (such as `Arc`, `Rc`, `Cell` and `HashMap`) are used without a module-name prefix.

Positive example 1: Import `std::ptr` and `std::mem` separately, and call the same-named functions as `ptr::replace` and `mem::replace`. The origin of `replace` is immediately clear, avoiding ambiguity or conflict from importing `replace` directly into the current namespace.

```rust
// 导入模块本身，而不是直接导入replace函数，避免污染当前命名空间
use std::mem;
use std::ptr;
```

<!-- PDF page 28 -->

```rust
fn main() {
    let mut values = [1_i32, 2_i32, 3_i32];
    // # Safety
    // values.as_mut_ptr() 指向数组第一个元素，该元素已初始化、地址有效且对齐
    // 因此可安全地使用 ptr::replace 替换该位置的值
    let old_first = unsafe {
        ptr::replace(values.as_mut_ptr(), 10)
    };
    // 通过模块名前缀mem::replace调用，明确该replace来自std::mem 模块
    let old_second = mem::replace(&mut values[1], 20);
    println!("old_first: {}", old_first);
    println!("old_second: {}", old_second);
    println!("values: {:?}", values);
}
```

Positive example 2: Use `std::ptr::replace` and `std::mem::replace` respectively to replace a character and an array of characters. Because the two functions do different things, a module prefix makes the origin of each `replace` explicit.

```rust
// 导入时明确指定所需的程序项，避免污染当前命名空间
use std::ptr;
use std::mem;
use std::sync::Arc;
fn main() {  // `Arc`是标准库常用类型，按惯例可不加前缀
    let mut rust = Arc::new(vec!['r', 'u', 's', 't']);
    let a = rust.clone();
    // # Safety
    let b = unsafe {
        // 通过导入的模块名`ptr`调用，来源清晰
        ptr::replace(Arc::make_mut(&mut rust).as_mut_ptr(), 'r')
    };
    println!("{:?}", b);
    // 通过导入的模块名`mem`调用，来源清晰
    let _ = mem::replace(&mut rust, a);
    println!("{:?}", rust);
}
```

Negative example: Importing with a wildcard such as `use std::ptr::*` makes the origin of `replace` unclear. Wildcard imports hide where functions come from and cause compilation errors and maintenance difficulties.

```rust
use std::ptr::*;
use std::mem::*;
use std::sync::Arc;
fn main() {
    // `Arc`是标准库常用类型，使用时可不加前缀
    let mut rust = Arc::new(vec!['b', 'u', 's', 't']);
    let a = rust.clone();
    // # Safety
    let b = unsafe {
        // 未通过导入的模块名`ptr`调用，来源不清晰
        replace(Arc::make_mut(&mut rust).as_mut_ptr(), 'r')
    };
    println!("{ }", b);
    let _ = replace(&mut rust, a);
```

<!-- PDF page 29 -->

```rust
println!("{:?}", rust);
}
```
