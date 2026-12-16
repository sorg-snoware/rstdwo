# 10 函数

### 规则10.1 内存占用大的变量不应以内存复制的方式进行传递。

注： 一般认为基础数据类型（包括i32、u64、f32、bool等，占用1-8字节）、轻量结构体（如struct Point { x: i32,
y: i32 }，占用 8字节）等，占用内存较小；占用内存较大的通常是分配在堆上的动态数据类型（如String、
Vec<T>、HashMap<K,V>等）及栈上体积较大的复合数据类型。
正例1：针对分配在堆上、内存占用较大的String类型，定义print_str函数接收&str字符串引用作为参数，在main函数
中创建String实例my_str后，通过传递其引用&my_str调用函数，既避免了对String底层堆内存中字符数据的
复制，减少内存开销与性能损耗，又因仅对数据进行借用、未发生所有权转移，保证原始my_str在函数调用
后仍可正常使用。 fn print_str(s: &str) {

```rust
println!("{}", s);
}
fn main() {
    let my_str = String::from("Hello, world!");
    print_str(&my_str);  // 将字符串引用传递给函数，避免了复制字符串的内容
    println!("{}", my_str);  // 原始数据没有被移动或修改}
```

<!-- PDF 页 21 -->

正例2：构建结构体LargeStruct，其中包含了一个拥有1000个i32类型元素的数组data。构建init_large_struct函数将下
标作为值赋予对应的data数组元素，函数参数为LargeStruct的可变引用。当数据量较大时，通过传地址给函 数避免复制整个数据结构，可节约大量的内存和时间。

```rust
struct LargeStruct {
```

data: [i32; 1000], // 包含复制代价大的数组

```rust
}
fn init_large_struct(large: &mut LargeStruct) {  // 可变引用作为参数
    for (i, elem) in large.data.iter_mut().enumerate() {
        *elem = i as i32;
    }
}
fn main() {
    // 定义可变的结构体LargeStruct的实例large
    let mut large = LargeStruct {
        data: [0; 1000],
    };
    init_large_struct(&mut large);  // 以large的可变引用作为参数
    for i in 0..10 {
        println!("Element at index {}: {}", i, large.data[i]);
    }
}
```

反例：构建传值的pass_by_value函数，输出传入的数组所占用的内存空间；构建传地址的pass_by_reference函数，输
出传入的数组所占用的内存空间。main函数中分别调用两个函数，发现传值和传地址效果相同，但传值所占
内存空间比传地址大得多。

```rust
use std::mem;
fn pass_by_value(arr: [i32; 1000]) {
    println!("Size of array passed by value: {} bytes", mem::size_of_val(&arr));
}  // 将整个数组传递给函数
fn pass_by_reference(arr: &[i32; 1000]) {
    println!("Size of array passed by reference: {}bytes", mem::size_of_val(&arr));
}  // 按数组的地址传递给函数
fn main() {
    let arr: [i32; 1000] = [0; 1000];
    pass_by_value(arr);  // 输出：Size of array passed by value: 4000 bytes
    pass_by_reference(&arr);  // 输出：Size of array passed by reference: 8 bytes
}
```

### 规则10.2 应使用Result 类型承载具有成功失败语义的函数返回值。

正例：构建divide函数进行两数相除，返回值为result类型。如果除数为0返回错误，其余返回两数相除的结果。使用
Result类型可以使调用者清楚地知道函数可能会失败，并对失败情况作出处理。

```rust
// 通过Result类型封装函数返回值，显式指明函数可能执行失败，引导调用者主动处理返回值
// 从而避免无意识忽略返回值的问题
fn divide(dividend: i32, divisor: i32) -> Result<i32, String> {
    if divisor == 0 {
        Err("Cannot divide by zero".to_string())
    }
    else {
        Ok(dividend / divisor)
    }
}
fn main() {
    match divide(10, 0) {
        Ok(result) => println!("Result: {}", result),
        Err(e) => println!("Error: {}", e),
```

<!-- PDF 页 22 -->

```rust
}
}
```

### 规则10.3 对实现Future、Iterator 或具有延迟计算 trait 的类型，和其他返回关键信息的类型和函数

应添加#[must_use = "具体原因"]属性。
注： 关键信息包括运行状态、错误信息、计算结果、业务决策依据等。
正例：定义承载Rust项目接口返回结果的BusinessResponse结构体，并为其添加带自定义提示的#[must_use]属性，同
时实现了构造、业务成功/失败的关联方法，以及模拟API请求的全局函数。在main中展示了该属性的3个场景，
隐式忽略结构体返回值会触发自定义编译警告，正常接收使用或通过let _ = 接收语句显式忽略则无警告，实 现了编译期的使用规范约束。

```rust
// 直接标注#[must_use]在结构体上，添加自定义警告提示（团队协作推荐）
// 提示语明确忽略该结构体的风险，比默认通用提示更易理解
#[must_use = "该结构体承载接口返回结果，忽略会丢失状态码、业务数据/错误信息"]
#[derive(Debug, Clone)]
pub struct BusinessResponse {
    // 业务状态码（200=成功，非200=失败） pub code: u32,
    // 业务提示消息
    pub msg: String,
    // 业务返回数据（JSON序列化前的原始数据）
    pub data: Option<String>,
}
impl BusinessResponse {
    // 结构体关联方法：返回BusinessResponse实例（受#[must_use]约束）
    pub fn new(code: u32, msg: &str, data: Option<&str>) -> Self {
        Self {
            code,
            msg: msg.to_string(),
            data: data.map(|s| s.to_string()),
        }
    }  // 结构体方法：模拟业务成功返回（受#[must_use]约束）
    pub fn success(data: &str) -> Self {
        Self::new(200, "操作成功", Some(data))
    }
    // 结构体方法：模拟业务失败返回（受#[must_use]约束）
    pub fn error(code: u32, msg: &str) -> Self {
        Self::new(code, msg, None)
    }
}
// 普通全局函数：模拟API接口请求，返回BusinessResponse（受#[must_use]约束）
pub fn get_user_info(user_id: u64) -> BusinessResponse {
    // 模拟业务逻辑：用户ID为0则返回失败，否则返回成功
    if user_id == 0 {
        BusinessResponse::error(400, "用户ID不合法")
    }
    else {
        BusinessResponse::success(&format!("用户{}的信息：name=test, age=20", user_id))
    }
}
fn main() {
    // 场景1：隐式忽略返回值 → 触发编译警告（约束效果）
    // 以下3行代码都会弹出自定义的#[must_use]警告
    BusinessResponse::success("测试数据");
    BusinessResponse::error(500, "服务器内部错误");
    get_user_info(10086);
```

<!-- PDF 页 23 -->

```rust
// 场景2：正常使用返回值 → 无警告（符合预期的使用方式） let res = get_user_info(10086);
if res.code == 200 {
    println!("请求成功：{:?}", res.data);
}
else {
```

eprintln!("请求失败：{}", res.msg);

```rust
}
// 场景3：显式忽略返回值 → 无警告（确有理由忽略时的标准写法） // 用let _ = 接收，表明开发者是主动选择忽略，非无意遗漏
let _ = get_user_info(0);
let _ = BusinessResponse::new(200, "忽略无影响的结果", None);
}
```

### 规则10.4 使用关键字extern 指定外部函数时，应指定ABI 标识。

正例：利用extern关键字标注ABI类型为“C”，导入C标准库中的strlen函数。

```rust
use std::os::raw::c_char;
// Rust edition 2024及以上需添加unsafe关键字
// # Safety
unsafe extern "C" {
    fn strlen(s: *const c_char) -> usize;
}
```

反例：在 extern 后未指定 ABI 标识。Rust 规定省略 ABI 时默认使用 "C"，当前编译器会给出 missing_abi
警告（extern declarations without an explicit ABI are deprecated）；显式标注 ABI（如 "C"）主要用于
提高可读性并保证后续兼容性，而非避免不可预测行为。

```rust
use std::os::raw::c_char;
// Rust edition 2024及以上需添加unsafe关键字
// # Safety
unsafe extern {
    fn strlen(s: *const c_char) -> usize;
}
```
