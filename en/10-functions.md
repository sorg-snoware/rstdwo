# 10 Functions

### Rule 10.1 Variables with large memory footprints shall not be passed by copying.

NOTE: Basic data types (such as `i32`, `u64`, `f32`, `bool`, occupying 1–8 bytes) and lightweight structs (such as `struct Point { x: i32, y: i32 }`, occupying 8 bytes) are generally considered small. Large objects are typically dynamically allocated types on the heap (such as `String`, `Vec<T>`, `HashMap<K, V>`) and large composite types on the stack.

Positive example 1: For a heap-allocated `String` with a large memory footprint, define `print_str` to take a `&str` reference. In `main`, create `my_str` and call the function with `&my_str`. This avoids copying the character data in the heap memory, reduces memory and performance overhead, and — because the data is only borrowed and ownership is not transferred — leaves `my_str` usable after the call. `fn print_str(s: &str) {`

```rust
println!("{}", s);
}
fn main() {
    let my_str = String::from("Hello, world!");
    print_str(&my_str);  // pass a string reference, avoiding copying its contents
    println!("{}", my_str);  // original data is not moved or modified}
```

<!-- PDF page 21 -->

Positive example 2: Define `LargeStruct` containing a `data` array of 1000 `i32` elements. Define `init_large_struct`, which assigns the index as the value of the corresponding array element and takes a mutable reference to `LargeStruct`. For large amounts of data, passing an address instead of copying the whole data structure saves considerable memory and time.

```rust
struct LargeStruct {
```

data: [i32; 1000], // array that is expensive to copy

```rust
}
fn init_large_struct(large: &mut LargeStruct) {  // mutable reference as parameter
    for (i, elem) in large.data.iter_mut().enumerate() {
        *elem = i as i32;
    }
}
fn main() {
    // define mutable LargeStruct instance large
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
}  // pass the whole array to the function
fn pass_by_reference(arr: &[i32; 1000]) {
    println!("{}", mem::size_of_val(&arr));
}  // pass the array address to the function
fn main() {
    let arr: [i32; 1000] = [0; 1000];
    pass_by_value(arr);  // prints: Size of array passed by value: 4000 bytes
    pass_by_reference(&arr);  // prints: Size of array passed by reference: 8 bytes
}
```

### Rule 10.2 The `Result` type shall be used for the return value of functions with success/failure semantics.

Positive example: Define `divide` to divide two numbers and return a `Result`. If the divisor is zero it returns an error; otherwise it returns the quotient. This makes the caller handle failure explicitly.

```rust
// wrap the return value in Result to indicate failure and make callers handle it
// avoid accidentally ignoring the result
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
// annotate the struct with #[must_use], add a custom warning message(recommended for team collaboration)
// the message clarifies the risk of ignoring the struct, clearer than the default generic message
#[must_use = "carries API result; ignoring loses status, data or error info"]
#[derive(Debug, Clone)]
pub struct BusinessResponse {
    // business status code (200=success, non-200=failure) pub code: u32,
    // business message
    pub msg: String,
    // business data (raw data before JSON serialization)
    pub data: Option<String>,
}
impl BusinessResponse {
    // associated method returning BusinessResponse (subject to #[must_use])
    pub fn new(code: u32, msg: &str, data: Option<&str>) -> Self {
        Self {
            code,
            msg: msg.to_string(),
            data: data.map(|s| s.to_string()),
        }
    }  // struct method simulating success (subject to #[must_use])
    pub fn success(data: &str) -> Self {
        Self::new(200, "operation succeeded", Some(data))
    }
    // struct method simulating failure (subject to #[must_use])
    pub fn error(code: u32, msg: &str) -> Self {
        Self::new(code, msg, None)
    }
}
// global function simulating API request, returning BusinessResponse (subject to #[must_use])
pub fn get_user_info(user_id: u64) -> BusinessResponse {
    // simulate business logic: user ID 0 fails, otherwise succeeds
    if user_id == 0 {
        BusinessResponse::error(400, "invalid user ID")
    }
    else {
        BusinessResponse::success(&format!("user {} info: name=test, age=20", user_id))
    }
}
fn main() {
    // scenario 1: implicit ignore triggers warning (enforcement)
    // the following three lines trigger the custom #[must_use] warning
    BusinessResponse::success("test data");
    BusinessResponse::error(500, "internal server error");
    get_user_info(10086);
```

<!-- PDF page 23 -->

```rust
// scenario 2: normal use, no warning (expected usage) let res = get_user_info(10086);
if res.code == 200 {
    println!("request succeeded: {:?}", res.data);
}
else {
```

eprintln!("request failed: {}", res.msg);

```rust
}
// scenario 3: explicit ignore, no warning (standard when justified) // bind with let _ = to show deliberate ignore, not omission
let _ = get_user_info(0);
let _ = BusinessResponse::new(200, "ignored result has no effect", None);
}
```

### Rule 10.4 When an external function is declared with the `extern` keyword, the ABI shall be specified.

Positive example: Use `extern` to declare the ABI as `"C"` and import `strlen` from the C standard library.

```rust
use std::os::raw::c_char;
// Rust edition 2024+ requires the unsafe keyword
// # Safety
unsafe extern "C" {
    fn strlen(s: *const c_char) -> usize;
}
```

Negative example: No ABI is specified after `extern`, so `strlen` is compiled according to the compiler's default rules. Even if it compiles, behaviour may be unpredictable, and both robustness and readability are reduced.

```rust
use std::os::raw::c_char;
// Rust edition 2024+ requires the unsafe keyword
// # Safety
unsafe extern {
    fn strlen(s: *const c_char) -> usize;
}
```
