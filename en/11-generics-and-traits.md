# 11 Generics and Traits

### Rule 11.1 The comparison logic shall be consistent when implementing traits for equality, ordering and hashing.

Positive example 1: Use the `derive` attribute macro to derive `Hash`, `PartialEq` and `Eq` automatically for `Employee`. The compiler generates all implementations uniformly, so they are defined over the same fields in the same order. Equality, ordering and hashing remain consistent and logic errors caused by inconsistent manual implementations are avoided.

```rust
#[derive(Hash, PartialEq, Eq)]
struct Employee {
    uid: u32,
    name: String,
}
```

Positive example 2: Manually implement `PartialEq` and `Hash` for `Employee` with `impl`, so equality and hashing follow business semantics. Both traits are defined over the `uid` field, so when two instances are equal (`k1 == k2`) their hashes are necessarily equal (`hash(k1) == hash(k2)`). This keeps equality and hashing consistent and avoids unexpected results in hash containers.

```rust
// 当相等性、排序或散列在不同应用场景下具有特定定义，或因字段类型未实现相关特型而无法使用derive
// 自动派生时，可通过impl手动实现对应特型。
use std::hash::{Hash, Hasher};
#[derive(Eq)]
struct Employee {
    uid: u32,
    name: String,
```

<!-- PDF page 24 -->

```rust
}
impl PartialEq for Employee {
    fn eq(&self, other: &Self) -> bool {
        self.uid == other.uid
    }
}
impl Hash for Employee {
    fn hash<H: Hasher>(&self, state: &mut H) {
        self.uid.hash(state)
    }
}
```

Negative example: Derive `Hash` and `Eq` for `Employee`, so hashing uses both `uid` and `name`, while the manually implemented `PartialEq` compares only `uid`. Equality and hashing are therefore inconsistent.

```rust
#[derive(Hash, Eq)]
struct Employee {
    uid: u32,
    name: String,
}
impl PartialEq for Employee {
    fn eq(&self, other: &Self) -> bool {
        self.uid == other.uid
    }
}
```

### Rule 11.2 A trait shall have a single responsibility, and each of its methods shall implement a single function around that responsibility.

Positive example: The `Clone` trait has the single responsibility of "defining copy behaviour for a type": `clone` creates a copy of the current instance, and `clone_from` copies the contents of a source instance into the current one. Both methods serve the copy responsibility, keeping the trait cohesive and its semantics clear.

```rust
pub trait Clone: Sized {
    // 创建当前实例的复制
    fn clone(&self) -> Self;  // 将源实例的内容复制并赋值到当前实例
    fn clone_from(&mut self, source: &Self) {
        ...
    }
}
```

Negative example: The trait `DataProcessor` has two responsibilities — data persistence and data formatting. A type that only needs formatting still has to implement an unrelated persistence method, producing redundant code.

```rust
trait DataProcessor {
    // 职责1：数据持久化（保存到文件） fn save_to_file(&self, path: &str) -> std::io::Result<()>;
    // 职责2：数据格式化（转为JSON），与职责1无直接关联
    fn to_json(&self) -> String;
}
```

### Rule 11.3 A default implementation of a trait shall use only the trait's own methods and associated types, methods and associated types of supertraits, or functions and methods from the standard library.

Positive example 1: The default implementation of `Iterator::fold` uses the trait's own `next` method and associated type `Item`, with no external functions or variables.

```rust
pub trait Iterator {
    type Item;
    fn next(&mut self) -> Option<Self::Item>;
    fn fold<T, F>(mut self, init: T, mut f: F) -> T
    where Self: Sized,
    F: FnMut(T, Self::Item) -> T,
```

<!-- PDF page 25 -->

```rust
{
    let mut accum = init;
    while let Some(x) = self.next(){  // 仅使用特型Iterator中定义的方法next和关联类型Item
        accum = f(accum, x);
    }
    accum
}
}
```

Positive example 2: The default implementation of `BufRead::has_data_left` uses the trait's own `fill_buf` method and the `map` method from the standard library, with no external functions or variables.

```rust
pub trait BufRead: Read {
    fn fill_buf(&mut self) -> Result<&[u8]>;
    fn has_data_left(&mut self) -> Result<bool> {
        self.fill_buf().map(|b| !b.is_empty())  // 仅使用自身定义的fill_buf方法和标准库中的map方法
    }
}
```

Positive example 3: The default implementation of `StringProcessor::print_upper` calls `get_str` from the supertrait `GetString` and `to_uppercase` from the standard library, with no external functions or variables.

```rust
// 获取字符串
trait GetString {
    fn get_str(&self) -> &str;
}
// 实现字符串的大写转换与打印
trait StringProcessor: GetString {
    fn print_upper(&self) {  // 仅调用了超特型GetString的get_str方法和标准库中的to_uppercase方法
        let upper = self.get_str().to_uppercase();
        println!("大写结果：{}", upper);
    }
}
```

### Rule 11.4 A trait shall have only the supertrait dependencies necessary to implement its own functionality.

Positive example: See positive example 3 of Rule 11.3. `StringProcessor` implements uppercase conversion and printing, and depends on `GetString::get_str` to obtain the original string. `GetString` is therefore the only necessary supertrait dependency.

### Rule 11.5 When adding bounds to a generic, add only the traits necessary to implement the corresponding function or method.

Positive example 1: The generic function `print_to_string` only requires `t` to have a `to_string()` method, which is provided by `ToString`. Only the `ToString` bound is added; there is no redundancy and reusability is improved.

```rust
fn print_to_string<T: ToString>(t: T) {  // 仅保留必需的ToString约束
    println!("{}", t.to_string());  // 若不添加ToString约束，则无法调用to_string方法，编译报错
}
```

Positive example 2: The generic struct `ListHead` represents a node of an intrusive linked list. Its `owner` method computes the address of the struct containing the node. This depends on the `Adapter` trait, so the generic parameter `A` is bounded by `Adapter`. No other redundant dependency is added.

```rust
pub trait Adapter<T> {
    fn offset() -> usize;  // 计算链表节点相对持有该节点的结构体首地址的偏移
}
// 侵入式链表节点结构体
pub struct ListHead<T, A: Adapter<T>> {  // 为实现owner方法的功能，需要对泛型参数A添加Adapter依赖 prev: Option<NonNull< ListHead<T, A>>>,
    tail: Option<NonNull< ListHead<T, A>>>,
```

<!-- PDF page 26 -->

```rust
}
impl<T, A: Adapter<T>> ListHead<T,A> {
    // 根据链表节点的地址，计算出持有该节点的结构体的首地址
    pub fn owner(&self) -> &T {
        let ptr = self as *const _ as *const u8;
        // # Safety
        let base = unsafe {
            ptr.sub(A::offset()) as *const T
        };  // 依赖特型Adapter的约束
        unsafe {
            &*base
        }
    }
    ... ...
}
```

Negative example: `print_to_string` only requires `to_string()`, but adds redundant `Debug` and `Clone` bounds, which restrict the function's applicability.

```rust
// 添加了Debug + Clone 冗余约束
fn print_to_string<T: ToString + std::fmt::Debug + Clone>(t: T) {
    println!("{}", t.to_string());
}
```

### Rule 11.6 Implement the `From` trait for type conversions, and use the `Into` trait in generic bounds.

Positive example: Implement `From` for `UserId`, and use `Into` to bound the generic `T` in `register`. The interface is open to various convertible types and the conversion logic is centralized.

```rust
struct UserId(String);
impl From<&str> for UserId {
    fn from(value: &str) -> Self {
        UserId(value.to_string())
    }
}
impl From<String> for UserId {
    fn from(value: String) -> Self {
        UserId(value)
    }
}
fn register<T: Into<UserId>>(id: T) {
    let user_id: UserId = id.into();
    println!("Register user: {}", user_id.0);
}
fn main() {
    register("alice");  // &str 自动转换
    register(String::from("bob"));  // String 也可转换}
```

Negative example: The generic bound uses only `From<&str>` instead of `Into<UserId>`, restricting the conversion direction and reducing flexibility for callers.

```rust
struct UserId(String);
impl From<&str> for UserId {
    fn from(value: &str) -> Self {
        UserId(value.to_string())
    }
}
// 错误示例
fn register<T: From<&str>>(id: T) {
    let user_id = T::from("alice");
    println!("Register user");
}
```
