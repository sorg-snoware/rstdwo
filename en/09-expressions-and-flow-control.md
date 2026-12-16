# 9 Expressions and Flow Control

### Rule 9.1 Judgement and value extraction should be handled together.

Positive example: Use a `let ... else` statement to combine the check and the value extraction into one expression. This avoids a possible panic from `unwrap` and makes the code simpler and safer.

```rust
fn main() {
    let opt: Option<i32> = Some(42);
    let Some(value) = opt else {
        return;
    };
    println!("Option value: {}", value);
}
```

Negative example: Use `if opt.is_some() { let value = opt.unwrap(); ... }` — check first, then extract with `unwrap`. This may panic and is verbose.

```rust
fn main() {
    let opt: Option<i32> = Some(42);
    if opt.is_some() {
        let value = opt.unwrap();  // if opt is changed after the check, may panic
        println!("Option value: {}", value);
    }
}
```

### Rule 9.2 Loops and recursion shall have safe exit conditions, and every execution path shall have a clear termination or return mechanism.

Positive example 1: The loop bounds are clear and the state variable advances on every iteration; all paths exit safely either by return or by natural completion.

```rust
fn find_index(nums: &[i32], target: i32) -> Option<usize> {
    let mut index = 0;
    while index < nums.len() {
        if nums[index] == target {
            return Some(index);  // path 1: return immediately when found
        }
```

index += 1; // advance state

```rust
}
```

None // path 2: safe return after bounds exhausted

```rust
}
```

Positive example 2: Recursion defines an exit condition covering the boundary and the parameters converge monotonically; all paths eventually terminate.

<!-- PDF page 20 -->

```rust
fn sum_to(n: u32) -> u32 {
    if n == 0 {
        return 0;  // safe exit condition
    }
```

n + sum_to(n - 1) // recursive path

```rust
}
```

Negative example: Some branches do not update the loop variable, leaving execution paths that may never terminate.

```rust
fn process(data: &[i32]) {
    let mut i = 0;
    while i < data.len() {
        if data[i] < 0 {
```

continue; // loop variable i is not advanced

```rust
}
i += 1;
}
}
```

### Rule 9.3 Parentheses should be used to make the order of operations explicit in expressions with multiple levels of operators.

Positive example: Parentheses clarify the order of subexpressions, avoid ambiguity and improve understandability.

```rust
fn main() {
    let a= (1 << 2) + 3;  // 1 shifted left by two, then plus 3
    println!("{}", a);
    let a= (-1i32).abs();  // compute -1 first, then call abs() println!("{}", a);
}
```

Negative example: Parentheses are not used to make the order of subexpressions explicit, reducing understandability.

```rust
fn main() {
    let a = 1 << 2 + 3;  // may be misread as shift-then-add; actually add-then-shift
    println!("{}",a);
    let b = -1i32.abs();  // order is absolute value then negation, not negation then absolute value println!("{}", b);
}
```
