# 14 Macros

### Rule 14.1 Private identifiers defined inside a procedural macro should be wrapped in an independent lexical scope to limit their visibility.

Positive example: When defining the procedural macro `my_hygienic_macro`, wrap private identifiers such as variables and functions defined inside it in their own braces. Macro-internal identifiers then do not overlap with identifiers at the call site, effectively avoiding name conflicts. The following macro is defined in crate `my_macros/lib.rs`.

```rust
use proc_macro::TokenStream;
use quote::quote;
#[proc_macro]
pub fn my_hygienic_macro(_input: TokenStream) -> TokenStream {
    // 宏内定义的私有变量和函数通过添加 _my_hygienic_的本宏专属前缀与外部隔离
    let expanded = quote! {
        {  // 独立词法作用域
            let _my_hygienic_x = 999;
            let _my_hygienic_local = "hello from hygienic macro";
            fn _my_hygienic_internal_helper() -> i32 {
                42
            }
            println!("宏内变量 _my_hygienic_x: {}", _my_hygienic_x);
            println!("宏内变量 _my_hygienic_local: {}", _my_hygienic_local);
            println!("宏内函数返回值:{}", _my_hygienic_internal_helper());
        }
    };
    expanded.into()
}
```

### Rule 14.2 A declarative macro shall interact explicitly with the outside only as needed.

Positive example: A developer may deliberately break Rust's macro hygiene. For example, the `$x:ident` metavariable of a declarative macro directly refers to the syntax context of the call site, so when `overwrite_var` is expanded, the inner `x` shadows the outer `x`. This is a typical intentional bypass of hygiene and is a controllable behaviour by design in Rust.

```rust
macro_rules! overwrite_var {
    ($var_name:ident) => {
        // ident片段说明符使得$var_name携带的是调用处的语法上下文，而非宏的语法上下文
        let $var_name = 99;
        println!("宏内覆盖后的 {}: {}", stringify!($var_name), $var_name);
    };
}
fn main() {
    let x = 10;  // 外部x，SC =调用处
```

overwrite_var!(x); // 宏内用 x（调用处 SC）定义新变量，覆盖外部 x

```rust
println!("x: {}", x);  // 输出x: 99，宏内的x遮蔽了main函数中的x，所以输出不是10而是99
}
```

### Rule 14.3 When defining a declarative macro, identifiers that need to be adapted dynamically shall be passed in as parameters rather than hardcoded.

NOTE 1: Common identifier kinds passed to macros as parameters include type names, functions, method names, variable names, traits, constants, enum variants and module paths.

NOTE 2: Rust uses fragment specifiers to precisely identify and capture specific syntactic elements passed at the call site, so that a macro accepts valid input in different scenarios and gains reusability. Common fragment specifiers are shown in Table 5.

| Fragment specifier | Purpose | Usage example |
| --- | --- | --- |
| ident | Matches and captures a Rust identifier passed in (variable name, function name, type name, trait, generic name, etc.) | `$n:ident` |
| expr | Matches and captures any Rust expression passed in (literal, arithmetic expression, function call, method call, etc.) | `$a:expr` |
| lifetime | Matches and captures a lifetime identifier passed in ('a, 'static, 'b, etc.) | `$lt:lifetime` |
| tt | Matches and captures any token tree passed in; a general-purpose specifier | `$t:tt` |
| ty | Matches and captures any Rust type passed in (primitive, user-defined, generic, etc.) | `$t:ty` |
| path | Matches and captures a path passed in (module path, type path, function path, etc.) | `$p:path` |
| pat | Matches and captures a pattern passed in (variable destructuring, literal pattern, wildcard `_`, etc.) | `$p:pat` |
| meta | Matches and captures attribute metadata passed in (contents inside `#[...]`, such as `derive(Debug)`) | `$m:meta` |
| item | Matches and captures an item passed in (function, struct, module, trait definition, etc.) | `$i:item` |
| vis | Matches and captures a visibility modifier passed in (`pub`, `pub(crate)`, `pub(in mod)`, etc.) | `$v:vis` |
| stmt | Matches and captures a single Rust statement passed in (assignment, function call, `let` binding, etc., ending with `;` or a block) | `$s:stmt` |
| block | Matches and captures a code block passed in (arbitrary code enclosed in `{}`) | `$b:block` |

<!-- PDF page 30 -->

Positive example 1: Define a general `generic_ref` macro that takes a lifetime, a generic type, a variable name and an initial value as parameters, and dynamically creates a generic reference variable with the specified lifetime to fit different scenarios.

```rust
macro_rules! generic_ref {
```

( // 匹配模式：生存期 + 泛型类型+ 变量名 + 初始值
$lt:lifetime, // 捕获生存期（如 'a、'static）
$gen:ty, // 捕获泛型类型（如 i32、String、Vec<i32>）
$name:ident, // 捕获变量名（外部标识符）
$val:expr // 捕获初始值表达式

```rust
) => {
    // 宏内逻辑：创建带生存期的泛型引用
    let $name: &$lt $gen = &$val;
    println!("生存期：{}，泛型类型：{}，变量{}={:?}", stringify!($lt), stringify!($gen),
    stringify!($name),$name);
};
}
// 定义一个带有生存期参数 'a 和 'b 的函数
fn demonstrate_lifetimes<'a, 'b>(n: &'a i32, s: &'b str) {
    println!("\n--- 进入 demonstrate_lifetimes 函数 ---");
    generic_ref!('a, i32, n_ref, *n);
    generic_ref!('b, str, s_ref, *s);
}
fn main() {
    // 场景1：使用通配符生存期 '_ 让编译器自动推断
    let num = 100;
```

generic_ref!('_, i32, num_ref, num); // 场景2：'static 生存期需要引用的是静态数据

```rust
let text = "hello rust";
generic_ref!('static, str, text_ref, *text);
// 场景3：嵌套泛型
let vec = vec![1, 2, 3];
```

generic_ref!('_, Vec<i32>, vec_ref, vec); // 场景4：调用带显式生存期的函数

```rust
let num = 999;
```

<!-- PDF page 31 -->

```rust
let hello = "Hello explicit lifetimes";
demonstrate_lifetimes(&num, hello);
}
```

Positive example 2: Define a general `generic_ref` macro that takes an expression (`$val`), a lifetime identifier (`$l`) and a target type (`$t`) as parameters. Inside the macro it dynamically creates a reference-wrapping function adapted to the specified lifetime and type, then returns and prints the result. `main` calls it in two different scenarios, adapting to different lifetimes and data types.

```rust
macro_rules! generic_ref {
    ($val:expr, $l:lifetime, $t:ty) => {
        {
            // 使用传入的参数定义函数：$l 作为生存期参数名
            fn wrap<$l, T>(v: &$l T) -> &$l T {
                v
            }
            // 调用函数，显式指定泛型T为传入的$t，函数参数为传入的$val
            let result = wrap::<$t>($val);
            println!("带参数宏结果：{:?}", result);
            result
        }
    };
}
fn main() {
    // 场景1：传入'a作为生存期参数名，i32作为类型
    let x = 42;
    generic_ref!(&x, 'a, i32);
    // 场景2：传入'b作为生存期参数名，字符串切片作为类型
    let s = "hello";
    generic_ref!(&s, 'b, &str);
}
```

Negative example: Define `hardcoded_bad` with a `wrap` function inside the macro body that hardcodes the unconstrained generic identifier `T`, and call `wrap` explicitly. Because `T` is a hygienic identifier generated by macro expansion, it is isolated from the outer scope; the caller cannot supply a type argument and inference cannot resolve it, so type resolution fails at compile time.

```rust
macro_rules! hardcoded_bad {
    ($val:expr) => {
        {
            // 硬编码：在宏内定义泛型函数，并在调用处显式指定泛型为 T
            fn wrap<'a, T>(v: &'a T) -> &'a T {
                v
            }
            // 关键错误：这里的T是宏展开生成的隔离标识符，与外部作用域隔离
            // 外部无法为T指定具体类型，也无法通过上下文推断T的类型，编译期类型解析失败
            let _r = wrap::<T>($val);
            println!("{:?}", _r);
        }
    };
}
fn main() {
    let s = "hello".to_string();
    // 编译报错：宏内硬编码的T是隔离标识符，与外部无关联，编译器无法推断类型
    hardcoded_bad!(&s);
}
```

### Rule 14.4 When a macro refers to program items from the standard library or an external library (functions, types, traits, structs, enums, etc.), absolute paths shall be used.

NOTE: An absolute path starts with `::` and locates an item directly from the crate root. It is not affected by imports or type aliases at the call site, so the macro works stably in any context. A relative path depends on the call site's imports and can fail or behave unexpectedly because of missing imports or alias conflicts.

Positive example: The declarative macro `create_vec_abs` takes any number of expressions, creates an empty `Vec` through an absolute path, fills it with the given values and returns it. `main` tests two contexts — no imports and an explicit import of the standard prelude — showing that the absolute path frees the macro from call-site context.

```rust
// 宏定义：使用绝对路径引用 Vec
```

<!-- PDF page 32 -->

```rust
macro_rules! create_vec_abs {
```

($($val:expr),*) => {{ // 绝对路径：::std::vec::Vec::new()，不依赖任何上下文

```rust
let mut v = ::std::vec::Vec::new();
$(v.push($val);
)*
v
}
};
}
fn main() {
    // 场景1：调用处无任何导入 → 正常运行
    let v1 = create_vec_abs!(1,2,3);
    println!("v1: {:?}", v1);  // 输出：v1: [1,2,3]
    // 场景2：显式导入std的预导入模块 → 仍正常运行
    // 因使用绝对路径，即使调用处上下文偏离默认状态，仍能正常运行
    use std::prelude::v1::*;
    let v2 = create_vec_abs!(4,5,6);
    println!("v2: {:?}", v2);  // 输出：v2: [4,5,6] }
```

Negative example 1: Define the declarative macro `new_map!`, which refers to `HashMap` from `std::collections` by a relative path. `main` does not import `HashMap` in its scope, so the compiler cannot resolve the expanded name and reports an unresolved-name error.

```rust
// 宏定义的内部使用相对路径调用HashMap::new函数
macro_rules! new_map {
```

() => { // 宏内部的相对路径不会在宏定义时解析，而是推迟到宏被调用的位置进行解析

```rust
HashMap::new()
};
}
fn main() {
    // 编译出错的原因：当前作用域没有导入HashMap，因此编译器无法解析HashMap::new()中的
    // HashMap，直接抛出“未解析的名称”编译错误 // 导入HashMap的语句是：usestd::collections::HashMap;
    let mut m = new_map!();  // 在此处展开宏并解析hashmap，由于未将其导入，所以编译出错
    m.insert("key", "value");
    println!("{:?}", m);
}
```

Negative example 2: The declarative macro `create_vec_alias` takes any number of expressions and creates an empty `Vec` through a relative path named `std`. If the call site renames the standard library (for example `use std as my_std;`) or defines a local module named `std`, `std::vec::Vec` inside the macro binds to the wrong item, causing a type mismatch or compilation failure.

```rust
// 宏在调用点进行路径解析依赖调用上下文，如不使用绝对路径将错误地绑定到上下文的当前路径中
// 宏定义：使用相对路径std::vec::Vec
macro_rules! create_vec_alias {
    ($($val:expr),*) => {
        {
            // 相对路径：std::vec::Vec，若当前作用域存在名为std的项，则解析失败
            let mut v = std::vec::Vec::new();
            $(v.push($val);
            )*
            v
        }
    };
}
fn main() {
    // 场景1：无同名 std → 正常
    let v1 = create_vec_alias!(1, 2, 3);
    println!("{:?}", v1);
    // 场景2：调用点定义同名模块 → 宏展开失败
```

<!-- PDF page 33 -->

```rust
mod std {
    pub mod vec {
        pub struct Vec;
    }
    // 编译失败：解析到的是本地 std::vec::Vec
    // let v2 = create_vec_alias!(4, 5, 6);
}
}
```

### Rule 14.5 When defining a macro for use by external modules, annotate it with `#[macro_export]` to export it to the root of the current crate.

NOTE: Macros in Rust are by default usable only in the module where they are defined. `#[macro_export]` marks a macro as publicly exported, enabling use across modules and crates.

Positive example: Define the macro `inner_helper` in module `utils`, annotate it with `#[macro_export]`, exporting it to the crate root. `main` can then call it directly.

```rust
// 块包inner_macros 的模块 utils 中定义导出宏 mod utils {
#[macro_export]
macro_rules! inner_helper {
    ($x:expr) => {
        $x * 2
    };
}
}
fn main() {
    println!("{}", inner_helper!(5));  // 输出!10，正常运行
}
```

Negative example: In crate `a`, define the macro `helped`, which calls the `helper` macro without a `$crate` prefix. When crate `b` imports and calls `helped`, the compiler looks for `helper` in the scope of crate `b` rather than crate `a` and reports a compilation error.

```rust
// 块包a
#[macro_export]
macro_rules! helped {
    () => {
```

helper!() // 调用模块内的宏时未使用$crate前缀

```rust
};
}
#[macro_export]
macro_rules! helper {
    () => {
        {
            ("help")
        }
    };
}
// 块包b使用块包a的两个宏
use a::helped; // 导入块包a中的宏helped
fn unit() {
```

helped!(); // 编译报错：作用域中找不到宏helper

```rust
}
```

### Rule 14.6 When defining a macro, refer to a macro in the same crate as `$crate::macro_name`; for a macro in another crate, import it with `use crate_name::macro_name`.

Positive example: Define two cooperating macros in crate `helper_macro`: `helped` computes the maximum of several values and `helper` compares two values. Both are annotated with `#[macro_export]`. Inside `helped`, `helper` is called as `$crate::macro_name`. In crate `use_help`, `use helper_macro::helped` imports `helped`.

```rust
// 在块包helper_macro中定义两个宏helped、helper
#[macro_export]
```

<!-- PDF page 34 -->

```rust
macro_rules! helped {
    ($($a:expr),*) => {
        {
            let mut max = i32::MIN;
```

$(max = $crate::helper!(max, $a);)* // 使用“$crate::宏名”来指代同块包内的宏

```rust
max
}
};
}
#[macro_export]
macro_rules! helper {
    ($a:expr, $b:expr) => {
        {
            if $a >= $b {
                $a
            }
            else {
                $b
            }
        }
    };
}  // 以下代码在块包use_help中
use helper_macro::helped; // 使用“use 块包名::宏名”导入宏helped
fn main() {
    println!("{}", helped!(1,2,3,4,5,1,1,1,3,8,9,0));  // 使用宏名直接调用宏
}
```

Negative example: See the negative example under Rule 14.5. In crate `a`, `helped` directly calls `helper` without a `$crate` prefix. When crate `b` imports and calls `helped`, the compiler looks for `helper` in the root of crate `b` and reports a compilation error.
