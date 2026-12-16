# 7 格式与注释

### 规则7.1 代码行宽、换行、表达式续行、空行设置、缩进等应保持项目内统一，包括：

- 行宽在项目根目录rustfmt.toml 文件中通过max_width 统一指定，一般不超过100 字符；
- 在代码结构（如长参数、 多行引入、结构体定义等）边界处进行换行；
- 表达式需拆分为多行时，续行以运算符开头并相对前行缩进4 个空格；
- 利用空行对模块、函数等进行逻辑分隔；
- 在文档和代码中使用空格而非制表符进行缩进。

### 规则7.2 在代码中应进行必要的注释，包括：

- 在代码的功能、目的等方面进行注释，注释内容简洁明了、无歧义、不冗余；
- 修改代码时同步修改注释；
- 在同一个项目中使用同一种语言进行注释；
- 同一个项目及同一种语言成分的注释风格保持一致；
- 函数内部的unsafe 代码块添加注释如“// # Safety”。
<!-- PDF 页 14 -->

### 规则7.3 供外部使用的API 应添加文档注释，包括：

- a) unsafe 函数或 trait 添加如“///# Safety”；

- 返回Result 类型的函数添加如“/// # Errors”；
- 可能发生panic 的函数添加如“/// # Panics”。
正例：定义3个供外部使用的API。read函数返回Result类型的值，故在其上使用“/// # Errors”，说明可能发生错误
的情况；divide_by函数可能发生panic，故在其上添加“/// # Panics”，说明发生panic的条件；from_utf8_unchecked
是unsafe函数，故在其上添加“/// # Safety”，说明安全调用该函数的前提条件。use std:: {fs, io, mem};

```rust
/// 读取文件内容并将其存储为字符串
/// # Errors
/// 文件路径不正确，文件无权限访问，文件内容不是有效UTF-8编码时将返回io::Error
pub fn read(filename: &str) -> io::Result<String> {
    fs::read_to_string(&filename)
}
/// 计算两个整数相除的结果
/// # Panics
/// 当divisor为0时，函数将会引发Panic
/// # 参数
/// - `x`: 被除数
/// - `y`: 除数
/// # 返回值
/// 两个整数相除的结果pub fn divide_by(x: i32, y: i32) -> i32{
if y == 0 {
    panic!("Cannot divide by 0")
}
else {
    x / y
}
}
/// # Safety/// 将字节数组转为字符串切片，安全调用此函数的前提是：v是有效的Utf-8字节数组切片
pub const unsafe fn from_utf8_unchecked(v: &[u8]) -> &str {
    unsafe {
        mem::transmute(v)
    }
}
```

### 规则7.4 文件头注释宜包含版权、功能介绍、作者、创建日期、注意事项等。
