# 11 泛型与 trait

### 规则11.1 在实现相等性、排序和散列类 trait 时，比较逻辑应保持一致。

正例1：为结构体Employee使用derive属性宏自动派生Hash、PartialEq和Eq trait，由编译器统一生成各 trait 的实现， 保证它们基于相同的字段和顺序定义语义，从而实现相等性、排序与散列行为的一致性，避免因手动实现
不一致而导致的逻辑错误。

```rust
#[derive(Hash, PartialEq, Eq)]
struct Employee {
    uid: u32,
    name: String,
}
```

正例2：通过impl为结构体Employee手动实现PartialEq与Hash trait，使其能够按照业务语义进行相等性判断和散列计

算。两个 trait 均基于uid字段定义其行为，保证当两个Employee实例相等（k1 == k2）时，其散列值也必然相
等(hash(k1) == hash(k2))，由此保证相等性与散列语义的一致性，避免在使用散列容器时产生非预期结果。

```rust
// 当相等性、排序或散列在不同应用场景下具有特定定义，或因字段类型未实现相关 trait 而无法使用derive
// 自动派生时，可通过impl手动实现对应 trait。
use std::hash::{Hash, Hasher};
#[derive(Eq)]
struct Employee {
    uid: u32,
    name: String,
```

<!-- PDF 页 24 -->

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

反例：为结构体Employee使用derive属性宏自动派生Hash和Eq 2种 trait，使散列值计算基于uid与name字段，而通过
impl手动实现的PartialEq仅基于uid字段定义相等性，这会导致相等性与散列行为不一致。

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

### 规则11.2 trait 应具有单一职责，且其内部每个方法应围绕该职责实现单一功能。

正例：trait Clone的职责是“为类型定义复制行为”，其中clone方法仅用于创建当前实例的复制，clone_from方法仅用
于将源实例的内容复制并赋值到当前实例自身。两个方法均围绕复制职责展开，使 trait 语义清晰、职责内聚。

```rust
pub trait Clone: Sized {
    // 创建当前实例的复制
    fn clone(&self) -> Self;  // 将源实例的内容复制并赋值到当前实例
    fn clone_from(&mut self, source: &Self) {
        ...  // 伪代码：省略实现
    }
}
```

反例：trait DataProcessor具有“数据持久化”和“数据格式化”两项职责。对于仅需数据格式化的类型，在为其实现 trait DataProcessor时，还需要额外实现不相关的数据持久化方法，造成代码冗余。

```rust
trait DataProcessor {
    // 职责1：数据持久化（保存到文件） fn save_to_file(&self, path: &str) -> std::io::Result<()>;
    // 职责2：数据格式化（转为JSON），与职责1无直接关联
    fn to_json(&self) -> String;
}
```

### 规则11.3 trait 的默认实现应仅使用 trait 自身的方法和关联类型、超 trait 的方法和关联类型或标准库

中的函数方法。
正例1：trait Iterator的fold方法的默认实现使用自身定义的next方法和关联类型Item，未引入外部函数或变量。

```rust
pub trait Iterator {
    type Item;
    fn next(&mut self) -> Option<Self::Item>;
    fn fold<T, F>(mut self, init: T, mut f: F) -> T
    where Self: Sized,
    F: FnMut(T, Self::Item) -> T,
```

<!-- PDF 页 25 -->

```rust
{
    let mut accum = init;
    while let Some(x) = self.next(){  // 仅使用 trait Iterator中定义的方法next和关联类型Item
        accum = f(accum, x);
    }
    accum
}
}
```

正例2：trait BufRead的has_data_left方法的默认实现使用自身定义的fill_buf方法和标准库中的map方法，未引入任何 外部函数或变量。

```rust
pub trait BufRead: Read {
    fn fill_buf(&mut self) -> Result<&[u8]>;
    fn has_data_left(&mut self) -> Result<bool> {
        self.fill_buf().map(|b| !b.is_empty())  // 仅使用自身定义的fill_buf方法和标准库中的map方法
    }
}
```

正例3：trait StringProcessor的print_upper方法的默认实现调用了超 trait GetString中的get_str方法和标准库中的to_uppercase
方法，未引入任何外部函数或变量。

```rust
// 获取字符串
trait GetString {
    fn get_str(&self) -> &str;
}
// 实现字符串的大写转换与打印
trait StringProcessor: GetString {
    fn print_upper(&self) {  // 仅调用了超 trait GetString的get_str方法和标准库中的to_uppercase方法
        let upper = self.get_str().to_uppercase();
        println!("大写结果：{}", upper);
    }
}
```

### 规则11.4 应仅为 trait 添加实现自身功能所必需的超 trait 依赖。

正例：见规则11.3 的正例3，trait StringProcessor 实现字符串的大写转换与打印功能，依赖 trait GetString 提供的
get_str 方法来获取原始字符串，因此仅为StringProcessor 添加GetString 实现自身功能所必需的超 trait 依
赖。

### 规则11.5 为泛型添加约束时，应仅添加实现其相应函数或方法功能所必需的 trait。

正例1：泛型函数print_to_string仅要求泛型变量t具备to_string()方法，而该方法由 trait ToString提供，因此只需为泛 型添加实现功能所必需的 trait ToString约束，无冗余，能够提升泛型函数print_to_string的复用性。

```rust
fn print_to_string<T: ToString>(t: T) {  // 仅保留必需的ToString约束
    println!("{}", t.to_string());  // 若不添加ToString约束，则无法调用to_string方法，编译报错
}
```

正例2：泛型结构体ListHead表示侵入式链表的节点。该结构体的owner方法的功能是根据链表节点的地址，计算出
持有该节点的结构体的首地址。该功能的实现依赖于 trait Adapter，因此需要为结构体中的泛型参数A添加
Adapter依赖。除了 trait Adapter之外，无其他冗余依赖，能够在实现功能的同时提升可复用性。

```rust
pub trait Adapter<T> {
    fn offset() -> usize;  // 计算链表节点相对持有该节点的结构体首地址的偏移
}
// 侵入式链表节点结构体
pub struct ListHead<T, A: Adapter<T>> {  // 为实现owner方法的功能，需要对泛型参数A添加Adapter依赖 prev: Option<NonNull< ListHead<T, A>>>,
    tail: Option<NonNull< ListHead<T, A>>>,
```

<!-- PDF 页 26 -->

```rust
}
impl<T, A: Adapter<T>> ListHead<T,A> {
    // 根据链表节点的地址，计算出持有该节点的结构体的首地址
    pub fn owner(&self) -> &T {
        let ptr = self as *const _ as *const u8;
        // # Safety
        let base = unsafe {
            ptr.sub(A::offset()) as *const T
        };  // 依赖 trait Adapter的约束
        unsafe {
            &*base
        }
    }
    // 伪代码：省略其余实现
}
```

反例：泛型函数print_to_string 仅要求泛型变量t 具备to_string()方法，却额外为泛型添加了Debug 和Clone 两个 trait 约束。Debug 和Clone 属于冗余约束，会限制泛型函数print_to_string 的适用范围。

```rust
// 添加了Debug + Clone 冗余约束
fn print_to_string<T: ToString + std::fmt::Debug + Clone>(t: T) {
    println!("{}", t.to_string());
}
```

### 规则11.6 类型转换时宜为类型实现 trait From，宜在泛型限定上使用 trait Into。

正例：为结构体UserId实现from trait，在函数register的定义中，使用Into trait 对泛型T进行约束，接口对多种可转换
类型开放且转换逻辑集中统一。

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

反例：在泛型限定中仅使用了From<&str>，而没有使用Into<UserId>，限制了转换方向并削弱了调用方的灵活性。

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
