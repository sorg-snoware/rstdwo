# 6 标识符命名

### 规则6.1 标识符命名应清晰明了、易于理解、具有明确的语义指称，并符合：

- 使用领域内通用的单词缩写；
- 使用符合英文语法的英文单词；
- 布尔型函数或变量使用肯定形式。

### 规则6.2 同一种程序成分应采用相同的标识符命名约定，见表1。

| 程序成分 | 命名约定 | 示例 |
| --- | --- | --- |
| 程序包、源码文件、模块、crate、结构体成员、联合体成员、函数、方法、宏、局部变量 | 蛇形命名法 | `user_info`、`calculate_total_price`、`print_error_message` |
| 类型、trait、枚举、枚举成员、结构体、联合体 | 大驼峰命名法 | `UserInfo`、`OrderDetail`、`PaymentMethod` |
| 静态变量、常量 | 全大写蛇形命名法 | `MAX_CONNECTIONS`、`DEFAULT_TIMEOUT`、`TOTAL_MEMORY_SIZE` |
| 通用构造函数 | 以 `new` 或 `with` 为前缀的蛇形命名法 | `new`、`with_default_config`、`new_order_list` |
| 转换构造函数 | 以 `from` 为前缀的蛇形命名法 | `from_string`、`from_json_data`、`from_binary_stream` |
| 类型参数 | 一个大写字母或简短的大驼峰命名法 | `T`、`K`、`KeyType` |
| 生命周期 | 一个小写字母或小写字符串 | `a`、`b`、`abc` |

### 规则6.3 泛型命名应遵循表2 中的规则。

<!-- PDF 页 11 -->

| 泛型 | 命名 | 命名示例 |
| --- | --- | --- |
| 无特定含义的泛型 | T、U | `pub fn addr_eq<T, U>(p: *const T, q: *const U) -> bool` |
| 错误类型 | E | `Result<T, E>` |
| 键类型、值类型 | K、V | `HashMap<K, V>` |
| 函数或闭包类型 | F | `fn apply<T, F>(x: T, f: F) where F: Fn(T) -> T` |
| 受 trait Allocator 约束的泛型类型 | A | `pub struct Box<T: ?Sized, A: Allocator = Global>(Unique<T>, A);` |
| 受 trait RangeBounds 约束的泛型类型 | R | `pub fn extend_from_within<R>(&mut self, src: R) where R: RangeBounds<usize>,` |
| 泛型生命周期参数 | 'a、'b | `pub struct VmPrinter<'a, 'b>` |
| 常量泛型参数 | N、M | `impl<T, const N: usize> [T; N] { pub fn split_array_ref<const M: usize>(&self) -> (&[T; M], &[T]) {...} }` |

### 规则6.4 类型转换函数命名应符合所有权语义，见表3。

| 标识符前缀 | 所有权语义 |
| --- | --- |
| `as_` | 借用->借用 |
| `to_` | 借用->借用；借用->拥有(非Copy类型)；拥有->拥有(Copy类型) |
| `into_` | 拥有->拥有(非Copy类型) |

正例1：构建as_str 类型转换函数，其参数为&self 表明将借用结构体实例，返回字符串字面值的引用并赋予result，
即实现“借用->借用”的所有权语义。

```rust
fn main() {
    #[derive(Debug)]
    struct X;
    impl X {
        fn as_str(&self) -> &'static str {
            "X"
        }
    }
    let x = X;
    let result = x.as_str();  // x 以借用的方式调用方法as_str()，x 仍然有效
    println!("{}", result);  // 输出"X"，说明从X->&str 的类型转换成功完成
    println!("{:?}", x);  // 输出"X"，说明结构体实例x 对其值的所有权未发生转移
    drop(x);  // x 被销毁
    println!("{}", result);  // 输出"X"，说明静态生命周期不受x 生命周期约束
}
```

正例2：构建to_my_string 类型转换函数，其参数&self 表明将借用结构体实例，返回字符串并赋予result，即实现
“借用->拥有”的所有权语义。

```rust
fn main() {
    #[derive(Debug)]
    struct X();
    static S: &str = "str";
```

<!-- PDF 页 12 -->

```rust
impl X {
    fn to_my_string(&self) -> String{  // 借用->所有权的函数声明(非Copy类型)
        S.to_string ()  // to_my_string()方法将S转换成字符串
    }
}
let x = X();
let result = x.to_my_string();  // x以借用的方式调用to_my_string()，x仍然有效
println!("{}", result);  // 输出"str"，说明从X->string的类型转换成功完成 println!("{:?}", x); // 输出"X"，说明结构体实例x对其值的所有权未发生转移
}
```

正例3：构建into_ my_string函数，其参数self表明调用者的所有权将转移给self。返回字符串并赋予result，即实现“拥
有->拥有”的所有权语义。

```rust
// 当转换函数获取了self 的所有权时，宜使用into_为前缀
fn main() {
    #[derive(Debug)]
    struct X();
    static S: &str = "str";
    impl X {
        fn into_my_string(self) -> String {  // 拥有->拥有的函数声明(非Copy 类型)
            S.to_string()
        }
    }
    let x = X();
    let result = x.into_my_string();  // x 的所有权转移给into_my_string()的self 变量
    println!("{}", result);  // 输出" str"，说明从X->String 的类型转换成功完成
}
```

反例1：构建as_str()函数，其参数self表明调用者的所有权将转移到函数内部，调用者将不再可用，导致不必要的所

有权转移。

```rust
fn main() {
    #[derive(Debug)]
    struct X();
    static S: &str = "str";
    impl X {
        fn as_str(self) -> &'static str {  // 值传递导致所有权转移到函数内部
            S
        }
    }
    let x = X();
    let result = x.as_str();  // 不必要的所有权转移导致x 不再可用
    println!("{}", result);
    println!("{:?}", x);  // 编译报错：value used here after move
}
```

反例2：构建to_ my_string函数，其参数为可变引用&mut self，此种设计要求结构体实例声明为可变变量，与转换函
数命名规则不符，导致程序错误。
<!-- PDF 页 13 -->

```rust
fn main() {
    #[derive(Debug)] struct X();
    static S: &str = "str";
    impl X {
        fn to_my_string(&mut self) -> String {  // 可变引用作为参数易出错，须改为&self
            S.to_string()
        }
    }
    let x = X();  // 定义x 为不可变变量，与to_my_string 的参数不符
    println!("{}", x.to_my_string());
}
```

反例3：构建into_ my_string函数，其参数&self表明将借用结构体实例，导致结构体实例x一直可用，不符合以into_ 为前缀命名的类型转换函数的所有权转换的预期。

```rust
fn main() {
    #[derive(Debug)]
    struct X();
    static S: &str = "str";
    impl X {
        fn into_my_string(&self) -> String {  // 引用作为参数导致调用者一直可用，须改为self
            S.to_string()
        }
    }
    let x = X();
    let result = x.into_my_string();  // x 的所有权未转移
    let result1 = x.into_my_string();  // 编译通过，再次成功使用x
    println!("{:?}", x);  // 编译通过，可多次使用x，不符合into_函数预期
}
```
