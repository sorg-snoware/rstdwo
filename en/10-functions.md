# 10 Functions

### Rule 10.1 Variables with large memory footprints shall not be passed by copying.

NOTE: Basic data types (such as `i32`, `u64`, `f32`, `bool`, occupying 1–8 bytes) and lightweight structs (such as `struct Point { x: i32, y: i32 }`, occupying 8 bytes) are generally considered small. Large objects are typically dynamically allocated types on the heap (such as `String`, `Vec<T>`, `HashMap<K, V>`) and large composite types on the stack.

Positive example 1: For a heap-allocated `String` with a large memory footprint, define `print_str` to take a `&str` reference. In `main`, create `my_str` and call the function with `&my_str`. This avoids copying the character data in the heap memory, reduces memory and performance overhead, and — because the data is only borrowed and ownership is not transferred — leaves `my_str` usable after the call. `fn print_str(s: &str) {`

```rust
println!("{}", s);
}
fn main() {
    let my_str = String::from("Hello, world!");
    print_str(&my_str);  // 将字符串引用传递给函数，避免了复制字符串的内容
    println!("{}", my_str);  // 原始数据没有被移动或修改}
```

<!-- PDF page 21 -->

Positive example 2: Define `LargeStruct` containing a `data` array of 1000 `i32` elements. Define `init_large_struct`, which assigns the index as the value of the corresponding array element and takes a mutable reference to `LargeStruct`. For large amounts of data, passing an address instead of copying the whole data structure saves considerable memory and time.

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
    init_large_struct(&mut large);
    for i in 0..10 {
        println!("Element at index {}: {}", i, large.data[i]);
    }
}
```

Negative example: Define `pass_by_value`, which prints the memory occupied by the array passed by value, and `pass_by_reference`, which prints the memory occupied by the array passed by address. `main` calls both functions; the results are the same, but passing by value occupies far more memory than passing by address.

```rust
use std::mem;
fn pass_by_value(arr: [i32; 1000]) {
    println!("{}", mem::size_of_val(&arr));
}  // 将整个数组传递给函数
fn pass_by_reference(arr: &[i32; 1000]) {
    println!("{}", mem::size_of_val(&arr));
}  // 按数组的地址传递给函数
fn main() {
    let arr: [i32; 1000] = [0; 1000];
    pass_by_value(arr);  // 输出：Size of array passed by value: 4000 bytes
    pass_by_reference(&arr);  // 输出：Size of array passed by reference: 8 bytes
}
```

### Rule 10.2 The `Result` type shall be used for the return value of functions with success/failure semantics.

Positive example: Define `divide` to divide two numbers and return a `Result`. If the divisor is zero it returns an error; otherwise it returns the quotient. This makes the caller handle failure explicitly.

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

<!-- PDF page 22 -->

```rust
    }
}
```

### Rule 10.3 Types and functions that implement `Future`, `Iterator` or traits with lazy evaluation, and other types and functions that return critical information, shall be annotated with `#[must_use = "specific reason"]`.

NOTE: Critical information includes execution status, error information, computation results, and decision-making data.

Positive example: Define `Structure` carrying the result of an API response and annotate it with a custom `#[must_use]` message. Associated constructors and business success/failure methods are provided, along with a global function that simulates an API request. `main` demonstrates three scenarios: silently ignoring the return value triggers the custom warning; normal use or explicit `let _ =` produces no warning. This enforces a compile-time rule for usage.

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

<!-- PDF page 23 -->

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

### Rule 10.4 When an external function is declared with the `extern` keyword, the ABI shall be specified.

Positive example: Use `extern` to declare the ABI as `"C"` and import `strlen` from the C standard library.

```rust
use std::os::raw::c_char;
// Rust edition 2024及以上需添加unsafe关键字
// # Safety
unsafe extern "C" {
    fn strlen(s: *const c_char) -> usize;
}
```

Negative example: No ABI is specified after `extern`, so `strlen` is compiled according to the compiler's default rules. Even if it compiles, behaviour may be unpredictable, and both robustness and readability are reduced.

```rust
use std::os::raw::c_char;
// Rust edition 2024及以上需添加unsafe关键字
// # Safety
unsafe extern {
    fn strlen(s: *const c_char) -> usize;
}
```
