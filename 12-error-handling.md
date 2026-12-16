# 12 错误处理

<!-- PDF 页 27 -->

### 规则12 处理Option 或Result 返回类型应显式处理返回结果，可使用 ? 运算符、match 语句或 unwrap_or() 等组合子；仅在失败不可恢复或属逻辑错误时使用 unwrap()/expect()。

注： 当返回值为None或Err表明程序存在逻辑错误无法继续执行时，使用unwrap()或expect()立即触发panic。

正例1：使用match 语句对fs::read_to_string 返回的Result 进行模式匹配，针对不同错误类型（如文件未找到、权
限不足等）采取相应处理，避免了直接使用unwrap()导致的panic，提升了错误处理的精确性和程序健壮
性。

```rust
pub fn main() {
    // 使用match对不同情况做出针对性处理，有利于定位问题
    // CONFIG_PATH为本地用于输入的配置文件路径
    let config_content = match std::fs::read_to_string(CONFIG_PATH) {
        Ok(content) => content,
        Err(e) => {
            use std::io::ErrorKind;
            match e.kind() {
                ErrorKind::NotFound => {
                    // 处理文件未找到的情况
                }
                ErrorKind::PermissionDenied => {
                    // 处理文件权限不足的情况
                }
                _ => {
                    // 处理其他错误
                }
            }
            return;
        }
    };
}
```

正例2：当确认操作不会失败时（如已知字符串“42”可以安全解析为整数），使用unwrap()可以直接获取结果，简
化代码结构。

```rust
fn main() {
    // 在确认解析成功的情况下，可以使用unwrap()
    let number_str = "42";
    let number = number_str.parse::<i32>().unwrap();
    println!("Parsed number is: {}",number);
}
```

正例3：在返回 Result 的函数中，使用 `?` 运算符将错误向上传播，避免层层手写 match。

```rust
fn parse_port(s: &str) -> Result<u16, std::num::ParseIntError> {
    let port: u16 = s.trim().parse()?;
    Ok(port)
}
```

反例：对文件创建、写入等出错后可进行容错处理的操作使用unwrap()，会将可处理的错误忽略，触发panic导致
程序异常退出，从而降低了程序的健壮性与容错能力。

```rust
use std::fs::File;
use std::io::Write; fn write_config() {
let mut file = File::create("config.txt").unwrap();  // 若无写权限将 panic
file.write_all(b"mode=release").unwrap();  // 若磁盘已满将 panic
}
```
