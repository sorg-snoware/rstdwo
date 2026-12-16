# 12 Error Handling

<!-- PDF page 27 -->

### Rule 12 Return values of type `Option` or `Result` shall be handled explicitly with a `match` statement or functions such as `unwrap_or()`.

NOTE: When `None` or `Err` indicates a logic error from which the program cannot continue, use `unwrap()` or `expect()` to trigger a panic immediately.

Positive example 1: Use a `match` statement to pattern-match the `Result` returned by `fs::read_to_string`, and handle different error kinds (such as file not found or insufficient permissions) appropriately. This avoids a panic from a direct `unwrap()` and improves both precision of error handling and program robustness.

```rust
pub fn main() {
    // use match for targeted handling; easier to locate issues
    // CONFIG_PATH is the local input config path
    let config_content = match std::fs::read_to_string(CONFIG_PATH) {
        Ok(content) => content,
        Err(e) => {
            use std::io::ErrorKind;
            match e.kind() {
                ErrorKind::NotFound => {
                    // handle file not found
                }
                ErrorKind::PermissionDenied => {
                    // handle permission denied
                }
                _ => {
                    // handle other errors
                }
            }
            return;
        }
    };
}
```

Positive example 2: When the operation is known not to fail (for example, the string "42" can safely be parsed as an integer), `unwrap()` can be used to obtain the result directly and simplify the code.

```rust
fn main() {
    // unwrap is fine when parsing is known to succeed
    let number_str = "42";
    let number = number_str.parse::<i32>().unwrap();
    println!("Parsed number is: {}",number);
}
```

Negative example: Using `unwrap()` for operations such as file creation and writing, where errors can be handled gracefully, ignores recoverable errors and triggers a panic that terminates the program abnormally, reducing robustness and fault tolerance.

```rust
use std::fs::File;
use std::io::Write; fn write_config() {
let mut file = File::create("config.txt").unwrap();  // panics without write permission
file.write_all(b"mode=release").unwrap();  // panics when disk is full
}
```
