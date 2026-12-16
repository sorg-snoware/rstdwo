# 6 Identifier Naming

### Rule 6.1 Identifiers shall be clear, easy to understand and semantically explicit, and shall comply with the following:

- Use abbreviations that are common in the domain;
- Use English words that conform to English grammar;
- Use affirmative forms for Boolean functions and variables.

### Rule 6.2 The same kind of program component shall use the same identifier naming convention, as shown in Table 1.

| Program component | Naming convention | Examples |
| --- | --- | --- |
| Packages, source files, modules, crates, struct members, union members, functions, methods, macros, local variables | snake_case | `user_info`, `calculate_total_price`, `print_error_message` |
| Types, traits, enums, enum members, structs, unions | UpperCamelCase | `UserInfo`, `OrderDetail`, `PaymentMethod` |
| Static variables, constants | UPPER_SNAKE_CASE | `MAX_CONNECTIONS`, `DEFAULT_TIMEOUT`, `TOTAL_MEMORY_SIZE` |
| General constructors | snake_case prefixed with `new` or `with` | `new`, `with_default_config`, `new_order_list` |
| Conversion constructors | snake_case prefixed with `from` | `from_string`, `from_json_data`, `from_binary_stream` |
| Type parameters | A single uppercase letter or a short UpperCamelCase name | `T`, `K`, `KeyType` |
| Lifetimes | A lowercase letter or a lowercase string | `a`, `b`, `abc` |

### Rule 6.3 Generic parameters shall be named according to the rules in Table 2.

<!-- PDF page 11 -->

| Generic | Naming | Naming example |
| --- | --- | --- |
| Generics with no specific meaning | T, U | `pub fn addr_eq<T, U>(p: *const T, q: *const U) -> bool` |
| Error type | E | `Result<T, E>` |
| Key and value types | K, V | `HashMap<K, V>` |
| Function or closure types | F | `fn apply<T, F>(x: T, f: F) where F: Fn(T) -> T` |
| Generic type bounded by the `Allocator` trait | A | `pub struct Box<T: ?Sized, A: Allocator = Global>(Unique<T>, A);` |
| Generic type bounded by the `RangeBounds` trait | R | `pub fn extend_from_within<R>(&mut self, src: R) where R: RangeBounds<usize>,` |
| Generic lifetime parameters | 'a, 'b | `pub struct VmPrinter<'a, 'b>` |
| Const generic parameters | N, M | `impl<T, const N: usize> [T; N] { pub fn split_array_ref<const M: usize>(&self) -> (&[T; M], &[T]) {...} }` |

### Rule 6.4 The names of type-conversion functions shall reflect ownership semantics, as shown in Table 3.

| Identifier prefix | Ownership semantics |
| --- | --- |
| `as_` | borrow -> borrow |
| `to_` | borrow -> borrow; borrow -> owned (non-Copy type); owned -> owned (Copy type) |
| `into_` | owned -> owned (non-Copy type) |

Positive example 1: Build an `as_str` conversion function whose parameter is `&self`, indicating that the struct instance is borrowed. The returned reference to a string literal is assigned to `result`, implementing "borrow -> borrow" ownership semantics.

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
    println!("{}", result);  // 输出“str”，说明从X->&str 的类型转换成功完成
    println!("{:?}", x);  // 输出"X"，说明结构体实例x 对其值的所有权未发生转移
    drop(x);  // x 被销毁
    println!("{}", result);  // 输出“str”，说明静态生存期不受x 生存期约束 }
}
```

Positive example 2: Build a `to_my_string` conversion function whose parameter is `&self`, indicating that the struct instance is borrowed and a `String` is returned, implementing "borrow -> owned" ownership semantics.

```rust
fn main() {
    #[derive(Debug)]
    struct X();
    static S: &str = "str";
```

<!-- PDF page 12 -->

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

Positive example 3: Build an `into_my_string` function whose parameter is `self`, indicating that the caller's ownership is transferred to `self`. A `String` is returned and assigned to `result`, implementing "owned -> owned" ownership semantics.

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

Negative example 1: Build an `as_str()` function whose parameter is `self`, indicating that the caller's ownership is transferred into the function. The caller is no longer usable, causing an unnecessary ownership transfer.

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

Negative example 2: Build a `to_my_string` function whose parameter is the mutable reference `&mut self`. This design requires the struct instance to be declared mutable, which conflicts with the naming rule for conversion functions and leads to program errors.

<!-- PDF page 13 -->

```rust
fn main() {
    #[derive(Debug)] struct X();
    static S: &str = "str";
    impl X {
        fn to_my_string(&mut self) -> String {  // 可变引用作为参数易出错，须改为&self
            S.to_string()
        }
    }
    let mut x = X();  // 定义x 为不可变变量，与to_ my_string 的参数不符
    println!("{}", x.to_my_string());
}
```

Negative example 3: Build an `into_my_string` function whose parameter is `&self`, indicating that the struct instance is borrowed. The instance remains usable, which does not meet the expected ownership transfer for a function prefixed with `into_`.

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
