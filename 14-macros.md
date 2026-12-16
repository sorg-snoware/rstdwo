# 14 宏

### 规则14.1 过程宏内定义的私有标识符宜将其包裹在独立的词法作用域内限制其可见性。

正例：定义过程宏my_hygienic_macro 时，对其内部定义的变量、函数等私有标识符，通过将其包裹在独立的大括
号内，使宏内标识符与调用处外部标识符无命名重叠，有效规避命名冲突。 // 以下宏定义在 crate my_macros/lib.rs中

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

### 规则14.2 声明宏应按需显式与外界交互。

正例：开发者可按需打破Rust宏的隔离性（卫生性），例如声明宏的$x:ident元变量会直接引用调用处的语法上下文， 所以编译展开宏overwrite_var时，其内部的x遮蔽了外部的x。该行为属于典型跳过隔离保护行为，是Rust设
计的可控行为。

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

### 规则14.3 在定义声明宏时，应将需动态适配的标识符作为参数传入，避免硬编码。

注1：作为参数传递给宏的常见标识符类型包括类型名、函数、方法名、变量名、trait、常量、枚举变体、模块路径
等。
注2：Rust使用片段说明符精准识别、捕获调用处传入的特定类型语法元素，以适配不同场景的合法输入，提升宏的
复用性。常用的片段说明符见表5。

| 片段说明符 | 作用 | 用法示例 |
| --- | --- | --- |
| ident | 匹配捕获传入的 Rust 标识符（变量名、函数名、类型名、trait、泛型名等） | `$n:ident` |
| expr | 匹配捕获传入的任意 Rust 表达式（字面量、运算式、函数调用、方法调用等） | `$a:expr` |
| lifetime | 匹配捕获传入的生命周期标识符（'a、'static、'b 等） | `$lt:lifetime` |
| tt | 匹配捕获传入的任意令牌树（Token Tree），通用的片段说明符 | `$t:tt` |
| ty | 匹配捕获传入的任意 Rust 类型（基础类型、自定义类型、泛型类型等） | `$t:ty` |
| path | 匹配捕获传入的路径（模块路径、类型路径、函数路径等） | `$p:path` |
| pat | 匹配捕获传入的模式（变量解构、字面量模式、通配符 _ 等） | `$p:pat` |
| meta | 匹配捕获传入的属性元数据（#[...] 内的内容，如 derive(Debug)） | `$m:meta` |
| item | 匹配捕获传入的项（函数、结构体、模块、trait 定义等） | `$i:item` |
| vis | 匹配捕获传入的可见性修饰符（pub、pub(crate)、pub(in mod) 等） | `$v:vis` |
| stmt | 匹配捕获传入的单个 Rust 语句（赋值、函数调用、let 绑定等，以分号/块结尾） | `$s:stmt` |
| block | 匹配捕获传入的代码块（{} 包裹的任意代码） | `$b:block` |

<!-- PDF 页 30 -->

正例1：定义一个通用的generic_ref宏，通过参数化传入生命周期、泛型类型、变量名和初始值，动态创建指定生命周期
的泛型引用变量，以适配不同场景的需要。

```rust
macro_rules! generic_ref {
```

( // 匹配模式：生命周期 + 泛型类型+ 变量名 + 初始值
$lt:lifetime, // 捕获生命周期（如 'a、'static）
$gen:ty, // 捕获泛型类型（如 i32、String、Vec<i32>）
$name:ident, // 捕获变量名（外部标识符）
$val:expr // 捕获初始值表达式

```rust
) => {
    // 宏内逻辑：创建带生命周期的泛型引用
    let $name: &$lt $gen = &$val;
    println!("生命周期：{}，泛型类型：{}，变量{}={:?}", stringify!($lt), stringify!($gen),
    stringify!($name),$name);
};
}
// 定义一个带有生命周期参数 'a 和 'b 的函数
fn demonstrate_lifetimes<'a, 'b>(n: &'a i32, s: &'b str) {
    println!("\n--- 进入 demonstrate_lifetimes 函数 ---");
    generic_ref!('a, i32, n_ref, *n);
    generic_ref!('b, str, s_ref, *s);
}
fn main() {
    // 场景1：使用通配符生命周期 '_ 让编译器自动推断
    let num = 100;
```

generic_ref!('_, i32, num_ref, num); // 场景2：'static 生命周期需要引用的是静态数据

```rust
let text = "hello rust";
generic_ref!('static, str, text_ref, *text);
// 场景3：嵌套泛型
let vec = vec![1, 2, 3];
```

generic_ref!('_, Vec<i32>, vec_ref, vec); // 场景4：调用带显式生命周期的函数

```rust
let num = 999;
```

<!-- PDF 页 31 -->

```rust
let hello = "Hello explicit lifetimes";
demonstrate_lifetimes(&num, hello);
}
```

正例2：定义一个通用的generic_ref宏，通过参数接收表达式（$val）、生命周期标识符（$l）、目标类型（$t），在宏
内动态创建适配指定生命周期和类型的引用包装函数，最终返回并打印处理结果；main函数通过两次不同场
景的调用，完成了对不同生命周期、不同数据类型场景的通用适配。

```rust
macro_rules! generic_ref {
    ($val:expr, $l:lifetime, $t:ty) => {
        {
            // 使用传入的参数定义函数：$l 作为生命周期参数名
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
    // 场景1：传入'a作为生命周期参数名，i32作为类型
    let x = 42;
    generic_ref!(&x, 'a, i32);
    // 场景2：传入'b作为生命周期参数名，字符串切片作为类型
    let s = "hello";
    generic_ref!(&s, 'b, &str);
}
```

反例：定义宏hardcoded_bad 时，在宏体内定义wrap 函数，硬编码无约束泛型标识符T，并显式调用wrap 函数；
由于T 属于宏展开产生的隔离（卫生）标识符、与外部作用域隔离，外部无法为其提供类型实参且上下文也
无法完成推断，从而在编译阶段直接触发类型解析失败。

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

### 规则14.4 宏内引用标准库或外部库的程序项（函数、类型、trait、结构体、枚举等）时，应使用绝

对路径。
注：绝对路径以::开头，从 crate 根目录直接定位程序项，不受调用处导入语句、类型别名的影响，保障宏在任意上
下文环境中稳定运行；相对路径依赖调用处的导入配置，易因导入缺失、别名冲突导致编译失败或行为异常。
正例：声明宏create_vec_abs接收任意数量表达式参数，通过绝对路径创建空动态数组v，填充传入的参数值后返回
该数组；main函数通过“无任何导入”“显式导入标准库prelude”两个不同SC测试，验证了绝对路径引用让宏完
全脱离调用处的上下文依赖，使宏在任意场景下稳定运行。

```rust
// 宏定义：使用绝对路径引用 Vec
```

<!-- PDF 页 32 -->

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

反例1：定义new_map!声明宏，宏内以相对路径引用标准库std::collections模块下的HashMap类型及其new方法；main
函数作用域未导入HashMap，导致编译器无法解析展开后的HashMap名称，触发“未解析的名称”编译错误。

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

反例2：声明宏create_vec_alias接收任意数量表达式参数，通过相对路径引用名为std的模块来创建空动态数组v，填
充传入的参数值后返回该数组；当调用处将标准库重命名为其他名称（如use std as my_std;）或存在同名局
部模块std时，宏内部的std::vec::Vec会错误地绑定到非标准库的std，导致类型不匹配或编译失败。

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

<!-- PDF 页 33 -->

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

### 规则14.5 在定义供外部模块使用的宏时，宜使用#[macro_export]属性注解将所定义的宏导出到当前

所在 crate 的根目录。
注：Rust 中的宏默认仅在定义它的模块内使用。#[macro_export]属性将宏标记为公开导出，实现宏的跨模块、跨 crate 使用。
正例：在模块utils中定义宏inner_helper，并为其添加属性注解#[macro_export]，将inner_helper导出到所在 crate 的根
目录中，main函数可直接调用该宏。

```rust
// crate inner_macros 的模块 utils 中定义导出宏 mod utils {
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

反例：在 crate a 中定义宏helped，其内部直接调用helper 宏（未加$crate 前缀），crate b 导入helped 宏并调用时，
编译器在 crate b 的作用域查找不到helper 宏（而非 crate a）触发编译报错。

```rust
// crate a
#[macro_export]
macro_rules! helped {
    () => {
```

helper!() // 调用模块内的宏时未使用$crate 前缀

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
// crate b使用 crate a的两个宏
use a::helped; // 导入 crate a中的宏helped
fn unit() {
```

helped!(); // 编译报错：作用域中找不到宏helper

```rust
}
```

### 规则14.6 在定义宏时，如需同 crate 调用宏，应使用“$crate::宏名”指代被调用宏；如需跨 crate 调用宏，

应使用“use crate 名::宏名”将其导入。
正例：在 crate helper_macro中定义两个协同工作的宏，helped用于计算多个数值的最大值，helper用于比较两个数值
的大小，helped和helper均通过#[macro_export]标记为外部可用。在宏helped的定义中，通过“$crate::宏名”
调用宏helper。在 crate use_help中，通过use helper_macro::helped语句调用了 crate helper_macro中定义的宏helped。

```rust
// 在 crate helper_macro中定义两个宏helped、helper
#[macro_export]
```

<!-- PDF 页 34 -->

```rust
macro_rules! helped {
    ($($a:expr),*) => {
        {
            let mut max = i32::MIN;
```

$(max = $crate::helper!(max, $a);)* // 使用“$crate::宏名”来指代同 crate 内的宏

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
}  // 以下代码在 crate use_help中
use helper_macro::helped; // 使用“use crate 名::宏名”导入宏helped
fn main() {
    println!("{}", helped!(1,2,3,4,5,1,1,1,3,8,9,0));  // 使用宏名直接调用宏
}
```

反例：见14.5 反例代码，在 crate a 中定义宏helped，其内部直接调用helper 宏，但在调用时未加$crate 前缀。crate
b 导入helped 宏并调用时，编译器在 crate b 的根目录查找不到helper 宏触发编译报错。
