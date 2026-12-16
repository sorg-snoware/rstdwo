# 9 表达式与流程控制

### 规则9.1 宜将判断和取值合并处理。

正例:利用 let ... else 语句将判断和取值操作统一到一个表达式中，避免了unwrap操作可能导致的panic，并使代码更
加简洁安全。

```rust
fn main() {
    let opt: Option<i32> = Some(42);
    let Some(value) = opt else {
        return;
    };
    println!("Option value: {}", value);
}
```

反例：使用if opt.is_some() { let value = opt.unwrap();...}的方式，即先判断，再通过unwrap 取值的方法可能会导致
panic，且代码繁琐。

```rust
fn main() {
    let opt: Option<i32> = Some(42);
    if opt.is_some() {
        let value = opt.unwrap();  // 如果opt的值在判断后又被更改，可能会发生panic
        println!("Option value: {}", value);
    }
}
```

### 规则9.2 循环和递归应设置安全退出条件，所有执行路径均应具备明确的终止或返回机制。

正例1:循环边界明确且每次迭代推进状态变量，所有路径均可通过返回或自然结束安全退出。

```rust
fn find_index(nums: &[i32], target: i32) -> Option<usize> {
    let mut index = 0;
    while index < nums.len() {
        if nums[index] == target {
            return Some(index);  // 路径1：找到目标立即返回
        }
```

index += 1; // 保证状态推进

```rust
}
```

None // 路径2：边界耗尽后安全返回

```rust
}
正例2:递归定义了覆盖边界的退出条件且参数单调收敛，所有路径最终都会终止。
```

<!-- PDF 页 20 -->

```rust
fn sum_to(n: u32) -> u32 {
    if n == 0 {
        return 0;  // 安全退出条件
    }
```

n + sum_to(n - 1) // 递归路径

```rust
}
```

反例：在某些分支中未更新循环变量，导致存在可能永不终止的执行路径。

```rust
fn process(data: &[i32]) {
    let mut i = 0;
    while i < data.len() {
        if data[i] < 0 {
```

continue; // 未推进循环变量 i

```rust
}
i += 1;
}
}
```

### 规则9.3 包含多层级运算符的表达式宜使用括号明确运算顺序。

正例：利用括号明确子表达式的操作顺序，避免歧义，增强了代码的可理解性。

```rust
fn main() {
    let a= (1 << 2) + 3;  // 1左移两位后加3
    println!("{}", a);
    let a= (-1i32).abs();  // 先计算-1，然后调用 abs() println!("{}", a);
}
```

反例：没有利用括号明确子表达式的操作顺序，降低了代码的可理解性。

```rust
fn main() {
    let a = 1 << 2 + 3;  // 可能会被误解为先移位后加法，实际是先加法后移位
    println!("{}",a);
    let b = -1i32.abs();  // 计算顺序是1先取绝对值再取反，而不是1先取反再取绝对值 println!("{}", b);
}
```
