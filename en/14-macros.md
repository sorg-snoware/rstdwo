# 14 Macros

### Rule 14.1 Private identifiers defined inside a procedural macro should be wrapped in an independent lexical scope to limit their visibility.

Positive example: When defining the procedural macro `my_hygienic_macro`, wrap private identifiers such as variables and functions defined inside it in their own braces. Macro-internal identifiers then do not overlap with identifiers at the call site, effectively avoiding name conflicts. The following macro is defined in crate `my_macros/lib.rs`.

```rust
use proc_macro::TokenStream;
use quote::quote;
#[proc_macro]
pub fn my_hygienic_macro(_input: TokenStream) -> TokenStream {
    // private items use the _my_hygienic_ prefix for isolation
    let expanded = quote! {
        {  // independent lexical scope
            let _my_hygienic_x = 999;
            let _my_hygienic_local = "hello from hygienic macro";
            fn _my_hygienic_internal_helper() -> i32 {
                42
            }
            println!("macro variable _my_hygienic_x: {}", _my_hygienic_x);
            println!("macro variable _my_hygienic_local: {}", _my_hygienic_local);
            println!("macro helper result: {}", _my_hygienic_internal_helper());
        }
    };
    expanded.into()
}
```

### Rule 14.2 A declarative macro shall interact explicitly with the outside only as needed.

Positive example: A developer may deliberately break Rust's macro hygiene. For example, the `$x:ident` metavariable of a declarative macro directly refers to the syntax context of the call site, so when `overwrite_var` is expanded, the inner `x` shadows the outer `x`. This is a typical intentional bypass of hygiene and is a controllable behaviour by design in Rust.

```rust
macro_rules! overwrite_var {
    ($var_name:ident) => {
        // ident carries the call-site syntax context, not the macro's
        let $var_name = 99;
        println!("overwritten inside macro {}: {}", stringify!($var_name), $var_name);
    };
}
fn main() {
    let x = 10;  // outer x, SC = call site
```

overwrite_var!(x); // macro defines x at call site, shadowing outer x

```rust
println!("x: {}", x);  // prints x: 99; macro x shadows main's x
}
```

### Rule 14.3 When defining a declarative macro, identifiers that need to be adapted dynamically shall be passed in as parameters rather than hardcoded.

NOTE 1: Common identifier kinds passed to macros as parameters include type names, functions, method names, variable names, traits, constants, enum variants and module paths.

NOTE 2: Rust uses fragment specifiers to precisely identify and capture specific syntactic elements passed at the call site, so that a macro accepts valid input in different scenarios and gains reusability. Common fragment specifiers are shown in Table 5.

| Fragment specifier | Purpose | Usage example |
| --- | --- | --- |
| ident | Matches and captures a Rust identifier passed in (variable name, function name, type name, trait, generic name, etc.) | `$n:ident` |
| expr | Matches and captures any Rust expression passed in (literal, arithmetic expression, function call, method call, etc.) | `$a:expr` |
| lifetime | Matches and captures a lifetime identifier passed in ('a, 'static, 'b, etc.) | `$lt:lifetime` |
| tt | Matches and captures any token tree passed in; a general-purpose specifier | `$t:tt` |
| ty | Matches and captures any Rust type passed in (primitive, user-defined, generic, etc.) | `$t:ty` |
| path | Matches and captures a path passed in (module path, type path, function path, etc.) | `$p:path` |
| pat | Matches and captures a pattern passed in (variable destructuring, literal pattern, wildcard `_`, etc.) | `$p:pat` |
| meta | Matches and captures attribute metadata passed in (contents inside `#[...]`, such as `derive(Debug)`) | `$m:meta` |
| item | Matches and captures an item passed in (function, struct, module, trait definition, etc.) | `$i:item` |
| vis | Matches and captures a visibility modifier passed in (`pub`, `pub(crate)`, `pub(in mod)`, etc.) | `$v:vis` |
| stmt | Matches and captures a single Rust statement passed in (assignment, function call, `let` binding, etc., ending with `;` or a block) | `$s:stmt` |
| block | Matches and captures a code block passed in (arbitrary code enclosed in `{}`) | `$b:block` |

<!-- PDF page 30 -->

Positive example 1: Define a general `generic_ref` macro that takes a lifetime, a generic type, a variable name and an initial value as parameters, and dynamically creates a generic reference variable with the specified lifetime to fit different scenarios.

```rust
macro_rules! generic_ref {
```

( // match pattern: lifetime + generic type + variable name + initial value
$lt:lifetime, // capture lifetime (e.g. 'a, 'static)
$gen:ty, // capture generic type (e.g. i32, String, Vec<i32>)
$name:ident, // capture variable name (external identifier)
$val:expr // capture initial value expression

```rust
) => {
    // macro logic: create a generic reference with lifetime
    let $name: &$lt $gen = &$val;
    println!("lifetime: {}, generic type: {}, variable {}={:?}", stringify!($lt), stringify!($gen),
    stringify!($name),$name);
};
}
// define a function with lifetimes 'a and 'b
fn demonstrate_lifetimes<'a, 'b>(n: &'a i32, s: &'b str) {
    println!("\n--- entering demonstrate_lifetimes ---");
    generic_ref!('a, i32, n_ref, *n);
    generic_ref!('b, str, s_ref, *s);
}
fn main() {
    // scenario 1: use wildcard lifetime '_ for inference
    let num = 100;
```

generic_ref!('_, i32, num_ref, num); // scenario 2: 'static requires static data

```rust
let text = "hello rust";
generic_ref!('static, str, text_ref, *text);
// scenario 3: nested generics
let vec = vec![1, 2, 3];
```

generic_ref!('_, Vec<i32>, vec_ref, vec); // scenario 4: call function with explicit lifetime

```rust
let num = 999;
```

<!-- PDF page 31 -->

```rust
let hello = "Hello explicit lifetimes";
demonstrate_lifetimes(&num, hello);
}
```

Positive example 2: Define a general `generic_ref` macro that takes an expression (`$val`), a lifetime identifier (`$l`) and a target type (`$t`) as parameters. Inside the macro it dynamically creates a reference-wrapping function adapted to the specified lifetime and type, then returns and prints the result. `main` calls it in two different scenarios, adapting to different lifetimes and data types.

```rust
macro_rules! generic_ref {
    ($val:expr, $l:lifetime, $t:ty) => {
        {
            // define function using $l as lifetime parameter
            fn wrap<$l, T>(v: &$l T) -> &$l T {
                v
            }
            // call with T=$t and argument $val
            let result = wrap::<$t>($val);
            println!("parameterised macro result: {:?}", result);
            result
        }
    };
}
fn main() {
    // scenario 1: 'a as lifetime, i32 as type
    let x = 42;
    generic_ref!(&x, 'a, i32);
    // scenario 2: 'b as lifetime, string slice as type
    let s = "hello";
    generic_ref!(&s, 'b, &str);
}
```

Negative example: Define `hardcoded_bad` with a `wrap` function inside the macro body that hardcodes the unconstrained generic identifier `T`, and call `wrap` explicitly. Because `T` is a hygienic identifier generated by macro expansion, it is isolated from the outer scope; the caller cannot supply a type argument and inference cannot resolve it, so type resolution fails at compile time.

```rust
macro_rules! hardcoded_bad {
    ($val:expr) => {
        {
            // hardcoded: define generic in macro and specify T at call site
            fn wrap<'a, T>(v: &'a T) -> &'a T {
                v
            }
            // key error: T is a hygienic identifier isolated from outer scope
            // caller cannot specify or infer T; type resolution fails
            let _r = wrap::<T>($val);
            println!("{:?}", _r);
        }
    };
}
fn main() {
    let s = "hello".to_string();
    // compile error: hardcoded T is an isolated identifier and cannot be inferred
    hardcoded_bad!(&s);
}
```

### Rule 14.4 When a macro refers to program items from the standard library or an external library (functions, types, traits, structs, enums, etc.), absolute paths shall be used.

NOTE: An absolute path starts with `::` and locates an item directly from the crate root. It is not affected by imports or type aliases at the call site, so the macro works stably in any context. A relative path depends on the call site's imports and can fail or behave unexpectedly because of missing imports or alias conflicts.

Positive example: The declarative macro `create_vec_abs` takes any number of expressions, creates an empty `Vec` through an absolute path, fills it with the given values and returns it. `main` tests two contexts — no imports and an explicit import of the standard prelude — showing that the absolute path frees the macro from call-site context.

```rust
// macro definition: use absolute path to Vec
```

<!-- PDF page 32 -->

```rust
macro_rules! create_vec_abs {
```

($($val:expr),*) => {{ // absolute path ::std::vec::Vec::new(); no context dependency

```rust
let mut v = ::std::vec::Vec::new();
$(v.push($val);
)*
v
}
};
}
fn main() {
    // scenario 1: no imports at call site -> works
    let v1 = create_vec_abs!(1,2,3);
    println!("v1: {:?}", v1);  // prints: v1: [1,2,3]
    // scenario 2: explicit std prelude import -> still works
    // absolute path works regardless of call-site context
    use std::prelude::v1::*;
    let v2 = create_vec_abs!(4,5,6);
    println!("v2: {:?}", v2);  // prints: v2: [4,5,6] }
```

Negative example 1: Define the declarative macro `new_map!`, which refers to `HashMap` from `std::collections` by a relative path. `main` does not import `HashMap` in its scope, so the compiler cannot resolve the expanded name and reports an unresolved-name error.

```rust
// macro uses relative path to HashMap::new
macro_rules! new_map {
```

() => { // relative path is resolved at call site, not definition site

```rust
HashMap::new()
};
}
fn main() {
    // compile error: HashMap is not imported in this scope, so it cannot be resolved
    // HashMap, unresolved name error // import: use std::collections::HashMap;
    let mut m = new_map!();  // macro expands here; HashMap is not imported, so compilation fails
    m.insert("key", "value");
    println!("{:?}", m);
}
```

Negative example 2: The declarative macro `create_vec_alias` takes any number of expressions and creates an empty `Vec` through a relative path named `std`. If the call site renames the standard library (for example `use std as my_std;`) or defines a local module named `std`, `std::vec::Vec` inside the macro binds to the wrong item, causing a type mismatch or compilation failure.

```rust
// relative paths are resolved at the call site and may bind incorrectly
// macro definition: relative path std::vec::Vec
macro_rules! create_vec_alias {
    ($($val:expr),*) => {
        {
            // relative path std::vec::Vec fails if a local std exists
            let mut v = std::vec::Vec::new();
            $(v.push($val);
            )*
            v
        }
    };
}
fn main() {
    // scenario 1: no local std -> works
    let v1 = create_vec_alias!(1, 2, 3);
    println!("{:?}", v1);
    // scenario 2: local module std -> expansion fails
```

<!-- PDF page 33 -->

```rust
mod std {
    pub mod vec {
        pub struct Vec;
    }
    // compile error: resolves to local std::vec::Vec
    // let v2 = create_vec_alias!(4, 5, 6);
}
}
```

### Rule 14.5 When defining a macro for use by external modules, annotate it with `#[macro_export]` to export it to the root of the current crate.

NOTE: Macros in Rust are by default usable only in the module where they are defined. `#[macro_export]` marks a macro as publicly exported, enabling use across modules and crates.

Positive example: Define the macro `inner_helper` in module `utils`, annotate it with `#[macro_export]`, exporting it to the crate root. `main` can then call it directly.

```rust
// exported macro defined in crate inner_macros, module utils: mod utils {
#[macro_export]
macro_rules! inner_helper {
    ($x:expr) => {
        $x * 2
    };
}
}
fn main() {
    println!("{}", inner_helper!(5));  // prints 10; works
}
```

Negative example: In crate `a`, define the macro `helped`, which calls the `helper` macro without a `$crate` prefix. When crate `b` imports and calls `helped`, the compiler looks for `helper` in the scope of crate `b` rather than crate `a` and reports a compilation error.

```rust
// crate a
#[macro_export]
macro_rules! helped {
    () => {
```

helper!() // call without $crate prefix

```rust
};
}
#[macro_export]
macro_rules! helper {
    () => {
        {
            ("help")
        }
    };
}
// crate b uses two macros from crate a 
use a::helped; // import helped from crate a
fn unit() {
```

helped!(); // compile error: macro helper not found

```rust
}
```

### Rule 14.6 When defining a macro, refer to a macro in the same crate as `$crate::macro_name`; for a macro in another crate, import it with `use crate_name::macro_name`.

Positive example: Define two cooperating macros in crate `helper_macro`: `helped` computes the maximum of several values and `helper` compares two values. Both are annotated with `#[macro_export]`. Inside `helped`, `helper` is called as `$crate::macro_name`. In crate `use_help`, `use helper_macro::helped` imports `helped`.

```rust
// define helped and helper in crate helper_macro
#[macro_export]
```

<!-- PDF page 34 -->

```rust
macro_rules! helped {
    ($($a:expr),*) => {
        {
            let mut max = i32::MIN;
```

$(max = $crate::helper!(max, $a);)* // use $crate::macro_name for same-crate macros

```rust
max
}
};
}
#[macro_export]
macro_rules! helper {
    ($a:expr, $b:expr) => {
        {
            if $a >= $b {
                $a
            }
            else {
                $b
            }
        }
    };
}  // the following is in crate use_help
use helper_macro::helped; // import helped with use crate_name::macro_name
fn main() {
    println!("{}", helped!(1,2,3,4,5,1,1,1,3,8,9,0));  // call the macro by name
}
```

Negative example: See the negative example under Rule 14.5. In crate `a`, `helped` directly calls `helper` without a `$crate` prefix. When crate `b` imports and calls `helped`, the compiler looks for `helper` in the root of crate `b` and reports a compilation error.
