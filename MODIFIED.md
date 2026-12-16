# modified — proposed revisions (non-official)

This branch is derived from `pure` (the verbatim transcription of the Chinese
draft standard) and applies Snoware's proposed corrections. It is **not** the
official text of the standard, and is neither submitted to nor endorsed by the
drafting group.

Applied changes (tracked in GitHub issues in the main repository):

- (#5) Rule 9.1: fixed the typo `ilet、else` -> `let ... else`.
  Rule 13: fixed the invalid format string `println!("{ }", b)` -> `println!("{}", b)`.
- (#2) Rule 6.4: counterexample 2 now uses `let x` (was `let mut x`, which compiled);
  positive example 1 output comments corrected (`str` -> `X`) and the missing closing
  brace restored.
- (#4) Rule 15.1.3: counterexample 1 now uses `b.iter()` (was `a.iter()`);
  positive examples replaced with stable public APIs (`std::ptr::read_volatile`,
  `std::alloc`).
- (#3) Rule 10.4: corrected the ABI rationale (`extern` without an ABI defaults
  to the C ABI and triggers the `missing_abi` warning).
- (#1) Terminology: FFI `外部函数调用接口` -> `外部函数接口`; Chapter 12 and TOC
  `出错处理` -> `错误处理`; `块包` -> `crate`, `特型` -> `trait`,
  `生存期` -> `生命周期`, `程序包` -> `包`, `程序项` -> `项`; added a note on
  keeping terms aligned with Rust docs.
- (#6) Rule 12: added the `?` operator to the rule and a positive example using `?`.
- (#7) Aligned style rules: added normative-verb definitions and a rustfmt/Clippy
  alignment note in Chapter 5; tempered Rules 8.3.1, 8.3.3 and 8.4.2.
- (#8) Chapter 15.4: added notes that libc/raw-pointer examples are for FFI/embedded
  boundaries, and that arena/bump allocation is an optional third-party pattern.
- (#9) Added Rule 15.1.8 on centralizing/encapsulating unsafe behind safe APIs.
- (#10) Chapter 5: examples default to Rust 2024, third-party crates should be stated;
  marked `...` placeholders in Chapter 11 as pseudo-code; moved Rule 11.2 heading out
  of the code block.

### Terminology rationale (#1)

- `rust-lang-cn/book-cn` keeps Rust terms `crate` (e.g. `src/ch07-01-packages-and-crates.md`)
  and `trait` (e.g. `src/ch10-02-traits.md`) in English, and uses `生命周期`
  (e.g. `src/ch10-03-lifetime-syntax.md`), `包` (package) and `项` (item).
- The English Rust Reference glossary (`doc.rust-lang.org/reference/glossary.html`)
  has `CRATE` and `TRAIT` entries in English; it does not define Chinese translations.
- Chinese Rust community usage commonly keeps `crate` and `trait` untranslated and
  uses `生命周期`.

Compare with the original transcription:

    git diff pure..modified
