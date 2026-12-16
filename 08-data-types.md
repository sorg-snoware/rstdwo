# 8 数据类型

## 常量

### 规则8.1.1 常量不应使用具有内部可变性的类型。

注1：具有内部可变性的类型包括atomics、Cell、RefCell、UnsafeCell、Mutex、RwLock、OnceLock等。
注2：常量的值在编译时确定，而具有内部可变性的类型的值在运行时更改，二者行为不符。
反例：定义AtomicUsize 类型常量CONST_ATOM，因其是具有内部可变性的类型，所以调用store 方法试图改变
其值时代码编译可通过，但由于每次使用常量时都会生成其独立临时副本，导致store 修改的是当前临时副
本， load 使用的是另一个新的临时副本（初始值仍为12），所以修改无效。

```rust
use std::sync::atomic::{AtomicUsize, Ordering::SeqCst};
const CONST_ATOM: AtomicUsize = AtomicUsize::new(12);
fn main() {
    CONST_ATOM.store(6, SeqCst);
    assert_eq!(CONST_ATOM.load(SeqCst), 12);
```

<!-- PDF 页 15 -->

### 规则8.1.2 算术运算时应优先选用标准库中预定义的常量。

正例：使用标准库中各数据类型预定义的最大值、最小值、π等来定义常量，有助于保持代码的一致性，并可以增
强代码的可移植性。

```rust
fn main() {
    let min: i8 = i8::MIN;
    let max: u16 = u16::MAX;
    let x = std::f64::consts::PI;
    let y = std::f64::consts::FRAC_1_PI;
    let inf = f32::INFINITY;
    let neg_inf = f32::NEG_INFINITY;
}
```

反例：赋予最大值、最小值、π等自定义常量值。虽编译通过，但不利于保持代码的一致性。

```rust
fn main() {
    let min: i8 = -128;
    let max: u16 = 65535;
    let x = 3.14_f64;
    let y = 1_f64 / x;
}
```

## 布尔表达式

### 规则8.2 条件表达式宜直接使用布尔变量进行判断。

正例：声明元组（x,y）的值为(true, false)，直接利用x和y构建if语句的条件表达式，代码简洁，逻辑清晰，避免不 必要的计算和逻辑错误。

```rust
fn main() {
    let (x, y) = (true, false);
    if x {
        println!("{}", x);
    }
    if !y {
        println!("y:{}", y);
    }
    assert!(!"a".is_empty());
}
```

反例：使用比较运算符将布尔变量与布尔常量进行比较，使得条件表达式过于复杂。 // 为了代码简洁性和易读性，一般不使用x==true、x!=true、x<true、x>false等

```rust
fn main() {
    let (x, y) = (true, false);
    if x == true {
        println!("{x}");
    }
    if y == false {
        println!("y:{}", y);
    }
    assert_eq!("a".is_empty(), false);
    assert_ne!("a".is_empty(), true);
}
```

## 数值

### 规则8.3.1 算术转换宜优先使用 from/try_from 等安全转换方式；无精度损失、无溢出风险时可以使用 as。

<!-- PDF 页 16 -->

注：优先使用TryInto trait 处理边界情况，对于无精度损失、无溢出风险的基础类型转换，可以使用as关键字。
正例1：从低精度类型转换为高精度类型时宜使用from 函数，因其会自动处理类型转换中的边界情况，比如溢出、
精度丢失等。

```rust
fn main() {
    let c: u16 = 512;
    let p = u64::from(c);
    println!("转换后的值: {}", p);
}
```

正例2：可能失败的类型转换用try_from函数，如将isize类型的数据转换为i8类型，转换失败，输出错误信息。

```rust
fn main() {
    let b: isize = 512;
    let y: Result<i8, _> = i8::try_from(b);  // b=512超出了i8类型的范围，转换出错
    println!("{:?}", y);  // 输出：Err(TryFromIntError(()))
}
```

正例3：利用char::from函数实现数值到字符的转换；利用char::from_u32实现统一码（unicode）码到字符的转换。

```rust
// Rust中的字符类型占4个字节，表示单个统一码（unicode）字符
// 整数到字符的类型转换须保证整数值在字符类型的有效范围内，即[0,0xD7FF]和[0xE000,0x10FFFF]
fn main() {
    let c = char::from(97u8);  // 将u8类型数据转换为字符类型
    assert_eq!(c, 'a');
    let c = char::from_u32(0xDE01);  // 将u32类型的统一码（unicode）转换为字符类型
    assert_eq!(c, None);
}
```

正例4：利用as关键字进行类型转换时，要充分考虑精度损失、溢出风险等问题，保障代码的正确性和安全性。

```rust
fn main() {
    let a: f64 = 64.0;
    let b: i64 = 10000;
    let _: f32 = a as f32;  // 无精度损失
    let _: i16 = b as i16;  // 无溢出风险
}
```

### 规则8.3.2 定义数值型变量时应显式声明数据类型。

正例：显式声明数据类型，以提高代码的可读性和可理解性。

```rust
fn main() {
    let i: u32 = 10;
    let f: f32 = 1.23;
    let i = 10u32;
    let f = 1.23f32;
}
```

反例：整数默认推导为i32 类型，浮点数默认推导为f64 类型。本例声明x 变量但未声明x 的类型，依据2147483647
推导出x 为i32 类型，运行时数值计算发生溢出错误。

```rust
fn main() {
    let x = 2147483647;  // 默认推导x为i32类型，2147483647是i32类型最大值
    let y = x + 1;  // 发生溢出错误 println!("y: {}", y);
}
```

### 规则8.3.3 涉及可能溢出的整数运算时，应根据语义选用表4中的函数：外部输入或错误判定用 checked_*，明确回绕用 wrapping_*，钳制到边界用 saturating_*。

| 函数名前缀 | 返回值类型 | 说明 |
| --- | --- | --- |
| `checked_` | `Option` | 发生溢出则返回 None |
| `saturating_` | 整数 | 如溢出则返回该类型可表示范围的最大值或最小值 |
| `wrapping_` | 整数 | 抛弃已经溢出的最高位并返回二进制补码结果 |
| `overflowing_` | （整数，布尔值） | 返回二进制补码结果，用布尔值表示是否发生溢出 |

<!-- PDF 页 17 -->

正例：使用checked_、saturating_、wrapping_、overflowing_为前缀的库函数处理溢出，避免未定义行为。

```rust
fn test_integer_overflow() {
    // checked_abs: 非负数返回Some(原值)，负数返回Some(绝对值)；当值为i32::MIN 时返回 None（溢出）
    assert_eq!((-5i32).checked_abs(), Some(5));
    // saturating_add: 如果加法溢出则返回最大值，否则返回正确的结果
    assert_eq!(100i32.saturating_add(1), 101);
    let x: u8 = 255;
    // wrapping_add: 如果加法溢出，结果会“绕回”到 0，从而避免溢出错误
    let y = x.wrapping_add(1);
    println!("{:?}", y);  // 输出0
    // saturating_add: 如果加法溢出则返回最大值，否则返回正确的结果
    let z = x.saturating_add(1);
    println!("{:?}", z);  // 输出255
    // overflowing_add：返回一个元组，第一个值是计算结果，第二个值表示是否发生溢出
    let (result, did_overflow) = x.overflowing_add(1);
    println!("{:?}, {:?}", result, did_overflow);  // 输出0, true
}
```

## 数组

### 规则8.4.1 在遍历切片和数组时宜使用迭代器。

正例：使用迭代器遍历数组list，代码简洁，可读性好。

```rust
fn main() {
    let list: &[&str] = &["aa", "bb", "cc"];
    for item in list {
        println! ("{}", item);
    }
}
```

反例：使用下标方式遍历数组list，可能会发生越界错误。

```rust
fn main() {
    let list: &[&str] = &["aa", "bb", "cc"];
    for i in 0..list.len()+1{  // 发生panic，下标超过了数组最大长度
        println!("{}", list[i]);
    }
}
```

### 规则8.4.2 索引可能越界时，宜使用 get 方法；使用迭代器或已能证明索引有效时可直接使用下标 [] 访问。

注： 当索引被证明不会越界时直接使用下标（[]）访问。
正例1:定义数组data，使用get 方法可以避免因索引越界而导致的panic，提高程序的健壮性；通过返回Option 类
型，强制调用者处理可能越界的情况，避免忽略边界检查。 fn main() {

```rust
let data = [100, 200, 300, 400];
```

<!-- PDF 页 18 -->

```rust
let index = 5;  // 可能越界的索引 // get()配合默认值访问
let value = data.get(index).copied().unwrap_or(-1);
println!("安全访问[{}] = {}", index, value);  // 输出: 安全访问[5] = -1
// 使用get( ) 配合条件判断
if let Some(&num) = data.get(2) {
    println!("有效访问 {}", num);  // 输出: 有效访问300
}
else{
    println!("访问越界，不会导致panic");
}
// 批量处理跳过无效索引
let indices = [0, 3, 99];  // 包含无效索引
for &idx in &indices {
    if let Some(&val) = data.get(idx) {
```

print!("{} ", val); // 输出: 100 400 }

```rust
}
}
```

正例2:对于已被代码逻辑保证的索引，直接使用下标访问，减少冗余代码更清晰。

```rust
use rand::Rng;
fn main() {
    let data = [100, 200, 300, 400];
    let idx =rand::rng().random_range(0..data.len());
    ;
    let value = data[idx];  // 不会越界
    println!(" [{}]: {}",idx, value);
}
```

反例:定义数组arr，在访问arr时因没有使用get方法导致下标越界而发生panic。

```rust
fn main() {
    fn get_index() -> usize {
        5
    }
    let arr = [1, 2, 3, 4, 5];
    let index = get_index();
    println!("{}", arr[index]);  // 发生panic，下标越界
}
```

## 字符串

### 规则8.5 实现格式化输出 trait 时，应避免递归调用。

正例:为结构体Structure实现fmt::Display trait，从而使其能够通过println!或其他输出宏进行格式化输出。

```rust
use std::fmt;
struct Structure(i32);
impl fmt::Display for Structure {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "{}", self.0)
    }
}
fn main() {
    let s = Structure(10);
    println!("{}", s);  // 输出：10
}
```

反例：为结构体Structure 实现 trait Display，同时系统会自动为其实现 trait ToString，在函数fmt 的实现中又调用
to_string 函数，这样导致递归调用，最终使得栈溢出。

```rust
use std::fmt;
```

<!-- PDF 页 19 -->

```rust
struct Structure(i32);
impl fmt::Display for Structure {
    fn fmt(&self, f: &mut fmt::Formatter)-> fmt::Result {
```

write!(f, "{}", self.to_string()) // self.to_string触发递归调用

```rust
}
}
```

## 智能指针

### 规则8.6 不应嵌套使用线程安全属性不同或所有权与内部可变性冲突的智能指针类型。

反例：声明变量val 为Rc 嵌套Box 的智能指针，编译可通过，但内存访问效率不佳。正确方式是使用Rc<T>或

Arc<T>替代Rc<Box<T>>。

```rust
use std::rc::Rc;
fn main() {
    let val = Rc::new(Box::new(0i32));
    println!("{val:?}");
}
```
