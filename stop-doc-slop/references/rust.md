# Rustdoc

Use outer `///` documentation for items and inner `//!` for module/crate context, following repository conventions. Preserve equivalent existing doc attributes and included documentation. Use Markdown and resolvable intra-doc links such as [`Result`] or [`Self::method`]; do not introduce Java-style tags.

Add Examples, Errors, Panics and Safety sections only when applicable. Describe actual Result errors, panic conditions, side effects, ownership/borrowing and lifetime constraints. Do not invent Send/Sync, panic-free or memory-safety guarantees.

A newly documented public unsafe API needs a concrete Safety contract when applicable: caller preconditions making its operations valid. If that argument cannot be established, report the gap instead of guessing. Preserve SAFETY comments; revise them only when their local argument is understood. API preconditions and local unsafe-block justification serve different purposes.

Use Cargo package/workspace metadata for crate versions and established attribution; do not turn crate authors into invented per-item authors.

Verification: reuse configured `cargo doc`/Rustdoc diagnostics (including intra-doc links) and `cargo test --doc` when examples change. Select relevant package, edition, features, target and supported offline mode; do not assume cached dependencies. Cargo doc does not execute doctests. Compiler success cannot prove an unsafe precondition true.

Treat examples, `#[doc = ...]`, included files and doctest attributes as verification inputs. Never add `ignore`, `no_run`, `compile_fail`, suppressions or altered assertions merely to hide a failure. Preserve justified existing modes and explain their coverage limits.

References: [intra-doc links](https://doc.rust-lang.org/rustdoc/write-documentation/linking-to-items-by-name.html), [documentation tests](https://doc.rust-lang.org/rustdoc/write-documentation/documentation-tests.html).
