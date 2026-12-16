# 8 Data Types

## Constants

### Rule 8.1.1 Constants shall not use types with interior mutability.

NOTE 1: Types with interior mutability include atomics, `Cell`, `RefCell`, `UnsafeCell`, `Mutex`, `RwLock`, `OnceLock` and others.

NOTE 2: The value of a constant is determined at compile time, whereas a type with interior mutability changes its value at run time; the two behaviours are incompatible.

Negative example: Define `CONST_ATOM` as a constant of type `AtomicUsize`. Because it has interior mutability, calling `store` to change its value compiles, but each use of a constant creates an independent temporary copy. `store` modifies one temporary copy while `load` reads a new temporary copy (still holding the initial value 12), so the modification has no effect.

```rust
use std::sync::atomic::{AtomicUsize, Ordering::SeqCst};
const CONST_ATOM: AtomicUsize = AtomicUsize::new(12);
fn main() {
    CONST_ATOM.store(6, SeqCst);
    assert_eq!(CONST_ATOM.load(SeqCst), 12);
```

<!-- PDF page 15 -->

### Rule 8.1.2 Predefined constants from the standard library should be preferred in arithmetic operations.

Positive example: Use predefined maximum values, minimum values, π and similar constants from the standard library to define constants. This helps keep code consistent and improves portability.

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

Negative example: Assign custom values to maximum values, minimum values, π and similar constants. Although the code compiles, it is not conducive to consistency.

```rust
fn main() {
    let min: i8 = -128;
    let max: u16 = 65535;
    let x = 3.14_f64;
    let y = 1_f64 / x;
}
```

## Boolean Expressions

### Rule 8.2 A Boolean variable should be used directly as the condition of a conditional expression.

Positive example: Declare the tuple `(x, y)` as `(true, false)` and use `x` and `y` directly to build the `if` conditions. The code is concise and clear and avoids unnecessary computation and logical errors.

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

Negative example: Use comparison operators to compare a Boolean variable with a Boolean constant, making the condition unnecessarily complex. For simplicity and readability, forms such as `x == true`, `x != true`, `x < true` and `x > false` are generally not used.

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

## Numbers

### Rule 8.3.1 Safe conversions such as `from` and `try_from` shall be used for arithmetic conversions.

<!-- PDF page 16 -->

NOTE: Prefer the `TryInto` trait for boundary cases. For basic conversions with no precision loss and no overflow risk, the `as` keyword may be used.

Positive example 1: When converting from a lower-precision type to a higher-precision type, prefer the `from` function because it handles boundary cases such as overflow and precision loss automatically.

```rust
fn main() {
    let c: u16 = 512;
    let p = u64::from(c);
    println!("converted value: {}", p);
}
```

Positive example 2: Use `try_from` for conversions that may fail, such as converting an `isize` value to `i8`; if the conversion fails, an error message is printed.

```rust
fn main() {
    let b: isize = 512;
    let y: Result<i8, _> = i8::try_from(b);  // b=512out of range for i8, conversion error
    println!("{:?}", y);  // prints: Err(TryFromIntError(()))
}
```

Positive example 3: Use `char::from` to convert a number to a character, and `char::from_u32` to convert a Unicode code point to a character.

```rust
// Rust char occupies 4 bytes, represents a single Unicode character
// integer-to-char conversion must keep the value in [0,0xD7FF] or [0xE000,0x10FFFF]
fn main() {
    let c = char::from(97u8);  // convert u8 data to char
    assert_eq!(c, 'a');
    let c = char::from_u32(0xDE01);  // convert a u32 Unicode code point to char
    assert_eq!(c, None);
}
```

Positive example 4: When using the `as` keyword for type conversion, fully consider precision loss and overflow risks so that the code remains correct and safe.

```rust
fn main() {
    let a: f64 = 64.0;
    let b: i64 = 10000;
    let _: f32 = a as f32;  // no precision loss
    let _: i16 = b as i16;  // no overflow risk
}
```

### Rule 8.3.2 The data type shall be stated explicitly when declaring a numeric variable.

Positive example: State the data type explicitly to improve readability and understandability.

```rust
fn main() {
    let i: u32 = 10;
    let f: f32 = 1.23;
    let i = 10u32;
    let f = 1.23f32;
}
```

Negative example: Integers default to `i32` and floating-point values default to `f64`. In this example, `x` is declared without a type; it is inferred as `i32` from 2147483647, and an overflow error occurs during the numeric computation at run time.

```rust
fn main() {
    let x = 2147483647;  // x is inferred as i32 by default, 2147483647is the i32 maximum
    let y = x + 1;  // overflow error occurs println!("y: {}", y);
}
```

### Rule 8.3.3 When using library functions that involve integer types, use the functions in Table 4 to handle overflow.

| Function name prefix | Return type | Description |
| --- | --- | --- |
| `checked_` | `Option` | Returns `None` on overflow |
| `saturating_` | integer | On overflow, returns the maximum or minimum value representable by the type |
| `wrapping_` | integer | Discards the overflowed high-order bits and returns the two's-complement result |
| `overflowing_` | (integer, Boolean) | Returns the two's-complement result and a Boolean indicating whether overflow occurred |

<!-- PDF page 17 -->

Positive example: Use library functions prefixed with `checked_`, `saturating_`, `wrapping_` and `overflowing_` to handle overflow and avoid undefined behaviour.

```rust
fn test_integer_overflow() {
    // checked_abs: non-negative returns Some(original), negative returns Some(absolute value); returns None at i32::MIN (overflow)
    assert_eq!((-5i32).checked_abs(), Some(5));
    // saturating_add: returns max on overflow, otherwise the correct result
    assert_eq!(100i32.saturating_add(1), 101);
    let x: u8 = 255;
    // wrapping_add: wraps around to 0 on overflow, avoiding an overflow error
    let y = x.wrapping_add(1);
    println!("{:?}", y);  // prints0
    // saturating_add: returns max on overflow, otherwise the correct result
    let z = x.saturating_add(1);
    println!("{:?}", z);  // prints255
    // overflowing_add: returns a tuple: result and overflow flag
    let (result, did_overflow) = x.overflowing_add(1);
    println!("{:?}, {:?}", result, did_overflow);  // prints0, true
}
```

## Arrays

### Rule 8.4.1 Iterators should be used when traversing slices and arrays.

Positive example: Traverse the array `list` with an iterator; the code is concise and readable.

```rust
fn main() {
    let list: &[&str] = &["aa", "bb", "cc"];
    for item in list {
        println! ("{}", item);
    }
}
```

Negative example: Traverse the array `list` using indexing, which may cause an out-of-bounds error.

```rust
fn main() {
    let list: &[&str] = &["aa", "bb", "cc"];
    for i in 0..list.len()+1{  // panics: index exceeds array length
        println!("{}", list[i]);
    }
}
```

### Rule 8.4.2 Use the `get` method when accessing array elements by index, to avoid out-of-bounds indexing.

NOTE: Direct indexing with `[]` is allowed when the index can be proven not to go out of bounds.

Positive example 1: Define the array `data`. Using `get` avoids a panic caused by an out-of-bounds index and improves robustness. By returning an `Option`, it forces the caller to handle the possible out-of-bounds case instead of ignoring the boundary check. `fn main() {`

```rust
let data = [100, 200, 300, 400];
```

<!-- PDF page 18 -->

```rust
let index = 5;  // possibly out-of-bounds index // get()access with a default value
let value = data.get(index).copied().unwrap_or(-1);
println!("safe access [{}] = {}", index, value);  // prints: safe access [5] = -1
// use get() with a conditional check
if let Some(&num) = data.get(2) {
    println!("valid access {}", num);  // prints: valid access 300
}
else{
    println!("out-of-bounds access will not panic");
}
// batch processing skips invalid indices
let indices = [0, 3, 99];  // includes an invalid index
for &idx in &indices {
    if let Some(&val) = data.get(idx) {
```

print!("{} ", val); // prints: 100 400 }

```rust
}
}
```

Positive example 2: For an index already guaranteed by the program logic, direct indexing reduces redundant code and is clearer.

```rust
use rand::Rng;
fn main() {
    let data = [100, 200, 300, 400];
    let idx =rand::rng().random_range(0..data.len());
    ;
    let value = data[idx];  // will not go out of bounds
    println!(" [{}]: {}",idx, value);
}
```

Negative example: Define the array `arr`. Accessing `arr` without `get` causes a panic because the index is out of bounds.

```rust
fn main() {
    fn get_index() -> usize {
        5
    }
    let arr = [1, 2, 3, 4, 5];
    let index = get_index();
    println!("{}", arr[index]);  // panics: index out of bounds
}
```

## Strings

### Rule 8.5 Recursive calls shall be avoided when implementing formatting output traits.

Positive example: Implement the `fmt::Display` trait for `Structure` so that it can be formatted with `println!` or other output macros.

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
    println!("{}", s);  // prints: 10
}
```

Negative example: Implement the `Display` trait for `Structure`; the system automatically implements `ToString` for it as well. Calling `to_string` inside the implementation of `fmt` causes recursion and eventually a stack overflow.

```rust
use std::fmt;
```

<!-- PDF page 19 -->

```rust
struct Structure(i32);
impl fmt::Display for Structure {
    fn fmt(&self, f: &mut fmt::Formatter)-> fmt::Result {
```

write!(f, "{}", self.to_string()) // self.to_string triggers recursion

```rust
}
}
```

## Smart Pointers

### Rule 8.6 Smart pointer types with different thread-safety properties, or with conflicting ownership and interior mutability, shall not be nested.

Negative example: Declare `val` as `Rc` nesting `Box`. The code compiles, but memory access is inefficient. Use `Rc<T>` or `Arc<T>` instead of `Rc<Box<T>>`.

```rust
use std::rc::Rc;
fn main() {
    let val = Rc::new(Box::new(0i32));
    println!("{val:?}");
}
```
