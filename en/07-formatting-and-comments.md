# 7 Formatting and Comments

### Rule 7.1 Line width, line breaking, continuation of expressions, blank lines, indentation and similar formatting shall be consistent within a project, including:

- Specify line width uniformly through `max_width` in `rustfmt.toml` at the project root; generally no more than 100 characters;
- Break lines at boundaries of code structures such as long parameter lists, multi-line imports and struct definitions;
- When an expression must span multiple lines, start each continuation line with an operator and indent it four spaces relative to the previous line;
- Use blank lines to separate modules, functions and other logical units;
- Use spaces rather than tabs for indentation in both documentation and code.

### Rule 7.2 Necessary comments shall be written in code, including:

- Comment on the functionality and purpose of code; comments shall be concise, unambiguous and not redundant;
- Update comments when the corresponding code is changed;
- Use one language for comments within the same project;
- Keep the comment style consistent for the same kind of language component within a project;
- Add a comment such as `// # Safety` to an `unsafe` block inside a function.

<!-- PDF page 14 -->

### Rule 7.3 APIs intended for external use shall have documentation comments, including:

- Add a comment such as `///# Safety` to an `unsafe` function or trait;
- Add a comment such as `/// # Errors` to a function that returns `Result`;
- Add a comment such as `/// # Panics` to a function that may panic.

Positive example: Three APIs intended for external use are defined. `read` returns a `Result`, so `/// # Errors` documents the conditions under which an error may occur; `divide_by` may panic, so `/// # Panics` documents the conditions for the panic; `from_utf8_unchecked` is an `unsafe` function, so `/// # Safety` documents the preconditions for calling it safely. `use std:: {fs, io, mem};`

```rust
/// read file contents and store them as a String
/// # Errors
/// invalid file path, permission denied for the file, file content is not valid UTF-8will returnio::Error
pub fn read(filename: &str) -> io::Result<String> {
    fs::read_to_string(&filename)
}
/// compute the result of dividing two integers
/// # Panics
/// when divisor is zero, the function will panic
/// # parameters
/// - `x`: dividend
/// - `y`: divisor
/// # return value
/// result of dividing two integers: pub fn divide_by(x: i32, y: i32) -> i32{
if y == 0 {
    panic!("Cannot divide by 0")
}
else {
    x / y
}
}
/// # Safety/// convert a byte array to a string slice, precondition for safely calling this function: vis a valid UTF-8 byte slice
pub const unsafe fn from_utf8_unchecked(v: &[u8]) -> &str {
    unsafe {
        mem::transmute(v)
    }
}
```

### Rule 7.4 File-header comments should include copyright, a description of functionality, author, creation date, cautions and similar information.
