# 13 Modules

### Rule 13 Use a module-name prefix or a defined alias to import program items from a module; avoid importing with a wildcard (`*`) directly.

NOTE 1: When a crate provides a `prelude` module, all of its program items are imported with `prelude::*`.

NOTE 2: Common types from the standard library (such as `Arc`, `Rc`, `Cell` and `HashMap`) are used without a module-name prefix.

Positive example 1: Import `std::ptr` and `std::mem` separately, and call the same-named functions as `ptr::replace` and `mem::replace`. The origin of `replace` is immediately clear, avoiding ambiguity or conflict from importing `replace` directly into the current namespace.

```rust
// import the module itself, not replace, to avoid namespace pollution
use std::mem;
use std::ptr;
```

<!-- PDF page 28 -->

```rust
fn main() {
    let mut values = [1_i32, 2_i32, 3_i32];
    // # Safety
    // values.as_mut_ptr() points to the initialized, valid, aligned first element
    // so ptr::replace is safe here
    let old_first = unsafe {
        ptr::replace(values.as_mut_ptr(), 10)
    };
    // call with module prefix mem::replace to show origin
    let old_second = mem::replace(&mut values[1], 20);
    println!("old_first: {}", old_first);
    println!("old_second: {}", old_second);
    println!("values: {:?}", values);
}
```

Positive example 2: Use `std::ptr::replace` and `std::mem::replace` respectively to replace a character and an array of characters. Because the two functions do different things, a module prefix makes the origin of each `replace` explicit.

```rust
// import only needed items to avoid namespace pollution
use std::ptr;
use std::mem;
use std::sync::Arc;
fn main() {  // `Arc` is a common std type; prefix may be omitted by convention
    let mut rust = Arc::new(vec!['r', 'u', 's', 't']);
    let a = rust.clone();
    // # Safety
    let b = unsafe {
        // call via imported module `ptr`; origin is clear
        ptr::replace(Arc::make_mut(&mut rust).as_mut_ptr(), 'r')
    };
    println!("{:?}", b);
    // call via imported module `mem`; origin is clear
    let _ = mem::replace(&mut rust, a);
    println!("{:?}", rust);
}
```

Negative example: Importing with a wildcard such as `use std::ptr::*` makes the origin of `replace` unclear. Wildcard imports hide where functions come from and cause compilation errors and maintenance difficulties.

```rust
use std::ptr::*;
use std::mem::*;
use std::sync::Arc;
fn main() {
    // `Arc` is a common std type; prefix may be omitted
    let mut rust = Arc::new(vec!['b', 'u', 's', 't']);
    let a = rust.clone();
    // # Safety
    let b = unsafe {
        // not called via imported `ptr`; origin is unclear
        replace(Arc::make_mut(&mut rust).as_mut_ptr(), 'r')
    };
    println!("{ }", b);
    let _ = replace(&mut rust, a);
```

<!-- PDF page 29 -->

```rust
println!("{:?}", rust);
}
```
