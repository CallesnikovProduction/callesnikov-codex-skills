# Stop Doc Slop

Source documentation for Java, Kotlin and Rust: accurate contracts with less filler.

Invoke `$stop-doc-slop` to audit, document or verify JavaDoc, KDoc, Rustdoc, inline comments and package/module/crate responsibilities. Significant documentation work can select it implicitly. Generic prose and ordinary coding without documentation work are outside scope.

- AUDIT reports findings without modifying source.
- DOCUMENT edits authorized documentation.
- VERIFY checks documentation without automatic repairs.

Language references load on demand. JVM Deslop retains architecture/refactoring ownership; Verification Loop supplies evidence reuse and readiness rules without a second workflow.

## Migration

Renamed from `callesnikov-stop-slop`. Use `$stop-doc-slop`; the generic prose entrypoint is retired rather than retained as a duplicate. No unrelated skill or configuration is changed. Install under `~/.codex/skills/stop-doc-slop`.

## Verification and tooling

Prefer existing Javadoc/DocLint, Dokka and Cargo/Rustdoc checks plus semantic/diff review. No bundled scanner or downloader: reliable cross-language analysis needs language-aware tools; regex scans misclassify strings, nested comments and directives. Report missing tooling.

## Attribution

Adapted from Stop Slop by [Hardik Pandya](https://hvpandya.com). Original prose rules were replaced for engineering documentation; the original MIT license and copyright remain in LICENSE. Historical upstream changes remain in CHANGELOG.md.
