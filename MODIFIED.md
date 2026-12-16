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

Compare with the original transcription:

    git diff pure..modified
