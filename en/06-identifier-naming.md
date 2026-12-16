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
    let result = x.as_str();  // x calls the method by borrowingas_str(), x remains valid
    println!("{}", result);  // prints"str"; shows X->&str conversion completed
    println!("{:?}", x);  // prints"X"; shows ownership of the struct instance's value was not transferred
    drop(x);  // x is dropped
    println!("{}", result);  // prints"str"; static lifetime is not constrained by x }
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
    fn to_my_string(&self) -> String{  // borrow -> owned function declaration (non-Copy type)
        S.to_string ()  // to_my_string()method convertsSinto a String
    }
}
let x = X();
let result = x.to_my_string();  // xcalls by borrowingto_my_string(), xremains valid
println!("{}", result);  // prints"str"; shows X->string conversion completed println!("{:?}", x); // prints"X"; shows ownership was not transferred
}
```

Positive example 3: Build an `into_my_string` function whose parameter is `self`, indicating that the caller's ownership is transferred to `self`. A `String` is returned and assigned to `result`, implementing "owned -> owned" ownership semantics.

```rust
// when a conversion function takes ownership of self, prefer the into_ prefix
fn main() {
    #[derive(Debug)]
    struct X();
    static S: &str = "str";
    impl X {
        fn into_my_string(self) -> String {  // owned -> owned function declaration (non-Copy type)
            S.to_string()
        }
    }
    let x = X();
    let result = x.into_my_string();  // x's ownership is transferred to into_my_string()'s self
    println!("{}", result);  // prints" str"; shows X->String conversion completed
}
```

Negative example 1: Build an `as_str()` function whose parameter is `self`, indicating that the caller's ownership is transferred into the function. The caller is no longer usable, causing an unnecessary ownership transfer.

```rust
fn main() {
    #[derive(Debug)]
    struct X();
    static S: &str = "str";
    impl X {
        fn as_str(self) -> &'static str {  // pass-by-value transfers ownership into the function
            S
        }
    }
    let x = X();
    let result = x.as_str();  // unnecessary ownership transfer makes x unusable
    println!("{}", result);
    println!("{:?}", x);  // compile error: value used here after move
}
```

Negative example 2: Build a `to_my_string` function whose parameter is the mutable reference `&mut self`. This design requires the struct instance to be declared mutable, which conflicts with the naming rule for conversion functions and leads to program errors.

<!-- PDF page 13 -->

```rust
fn main() {
    #[derive(Debug)] struct X();
    static S: &str = "str";
    impl X {
        fn to_my_string(&mut self) -> String {  // mutable reference as parametererror-prone, must be changed to&self
            S.to_string()
        }
    }
    let mut x = X();  // x is immutable, which does not match to_my_string's parameter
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
        fn into_my_string(&self) -> String {  // a reference parameter leaves the caller usable; change it to self
            S.to_string()
        }
    }
    let x = X();
    let result = x.into_my_string();  // x's ownership was not transferred
    let result1 = x.into_my_string();  // compiles, successfully use againx
    println!("{:?}", x);  // compiles and x can be used repeatedly; does not meet into_ expectations
}
```
