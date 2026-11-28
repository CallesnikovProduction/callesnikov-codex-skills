---
name: stop-doc-slop
description: Create, correct, audit or verify significant JavaDoc, KDoc, Rustdoc and inline source documentation for Java, Kotlin and Rust. Use for API contracts and package/module/crate responsibilities. Exclude generic prose and coding tasks without meaningful documentation work; complement the owning implementation workflow.
---

# Stop Doc Slop

Improve information density and semantic accuracy. Technical correctness takes precedence over style, comment counts or sounding human.

## Operation and scope

- **AUDIT**: inspect and report; do not modify source.
- **DOCUMENT**: write documentation within the authorized scope.
- **VERIFY**: validate documentation without automatic repairs.

Explicit read-only requests prohibit source modifications. Artifact-producing commands must respect that boundary: use an authorized external output location or report the gap.

Reuse task context, inventories, findings and command results. Default to changed files or requested scope; exclude generated sources, retained copies, dependencies, outputs, caches and temporary worktrees unless explicitly included. Check source-set configuration and generation markers.

Within an implementation workflow, contribute scoped documentation. JVM Deslop owns architecture/refactoring; report architectural ambiguity rather than creating abstractions. Do not initiate its analyzers or another verification workflow solely to edit comments.

## Documentation contract

Read relevant implementation, callers, tests and existing contracts before describing non-obvious behavior. Distinguish guarantees, intent, assumptions and limitations. Resolve code/documentation mismatches from evidence: correct supported stale text when authorized; report ambiguous contracts or implementation defects separately. Do not silently redefine behavior.

Use **Purpose–Mechanism–Boundary** where useful: what the entity represents, how non-obvious behavior works, and which guarantees/responsibilities it owns. Start with a concise summary; add necessary explanation and caller contracts. Do not impose headings or all three parts on every declaration.

Keep the repository's documentation language. Retain qualifiers, negation, passive voice and punctuation when meaningful. Remove filler, unsupported praise, declaration repetition and obvious statement narration. No authenticity scores, word quotas or redundant private-member comments.

Read [documentation-contract.md](references/documentation-contract.md) for entity-specific contracts, inline-comment decisions and metadata integrity. Load only relevant language details:

- [Java](references/java.md): tags, inheritance and packages.
- [Kotlin](references/kotlin.md): KDoc links, coroutine semantics and Dokka.
- [Rust](references/rust.md): unsafe contracts and executable examples.
- [Examples](references/examples.md): when a concrete transformation would clarify an edit.

## Preservation and verification

Preserve production code, signatures, imports, annotations and build configuration unless separately authorized. Retain legal notices, safety/concurrency explanations, directives, suppression/generated markers and meaningful TODOs.

Review every changed hunk. Consider non-documentation token comparison only with an available trustworthy language-aware lexer/parser. Never strip comments with regex: Java Unicode escapes/text blocks, Kotlin raw strings/nested comments and Rust raw strings/doc attributes need language-aware handling. Token equality cannot prove equivalence; doctests, directives and documentation inputs can affect behavior. Disclose unavailable parser checks; use diff review and native checks without claiming more.

Use the installed Verification Loop when available: reuse applicable evidence, invalidate affected results, bound retries and integrate one report. Use existing language-specific gates; changed executable examples, directives and generated inputs need relevant checks. Prose-only edits do not automatically require a full test suite. Do not install tools, add plugins or edit manifests solely to turn a check green without authorization. Mandatory repository/user gates prevail. Documentation generation cannot prove semantic accuracy.

Report compact findings: location, problem, evidence, correction. Summarize changes and verification, distinguishing reused results, unavailable checks and semantic review. Never claim READY with missing, failed, stale or blocked mandatory evidence, or code preservation without sufficient checks.
