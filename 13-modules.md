# 13 模块

### 规则13 应使用模块名前缀或定义的别名来导入模块中的程序项，避免直接使用通配符（*）。

注1：crate 提供prelude模块时，通过prelude::*导入其所有程序项。
注2：标准库中的常用类型（如Arc、Rc、Cell、HashMap等）不携带模块名前缀使用。
正例1：分别导入std::ptr 和std::mem 模块，并通过ptr::replace、mem::replace 的模块名前缀调用同名函数，可快速
确定replace 函数的来源，避免将replace 直接导入当前命名空间造成命名来源不清或冲突。

```rust
// 导入模块本身，而不是直接导入replace函数，避免污染当前命名空间
use std::mem;
use std::ptr;
```

<!-- PDF 页 28 -->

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

正例2：分别使用std::ptr::replace 和std::mem::replace 完成字符和字符数组的替换。因二者功能不同，需通过使用
模块名前缀来明确所使用的replace 函数来源。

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

反例：使用通配符导入（如use std::ptr::*）导致函数replace的来源不明确。 // 使用通配符导入，隐藏了函数的具体来源，造成编译错误和维护困难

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
    println!("{}", b);
    let _ = replace(&mut rust, a);
```

<!-- PDF 页 29 -->

```rust
println!("{:?}", rust);
}
```
