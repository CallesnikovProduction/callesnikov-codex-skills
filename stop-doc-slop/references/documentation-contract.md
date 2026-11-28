# Documentation contract

Read when deciding what an entity needs or resolving metadata.

## Information worth retaining

| Entity | Document when relevant |
| --- | --- |
| Class, interface, record, object, struct, enum, trait | Role, invariants, non-obvious mechanism, responsibility boundaries, lifecycle, ownership and concurrency. |
| Method or function | Observable behavior; meaningful parameters/returns; preconditions, errors, side effects and state transitions. Include nullability, cancellation, idempotency, blocking, transactions and resource ownership when they affect callers. |
| Field or property | Meaning, units, valid range, sentinel values, ownership and lifetime. Skip redundant private-field prose. |
| Package, module or crate | Architectural responsibility and dependency boundary using native documentation mechanisms. Link existing architecture explanations rather than copying them. |
| Test | Protected behavior or regression rationale when names/assertions leave it unclear. Do not narrate assertions. |

Do not infer thread safety, atomicity, immutability, security, transactionality, non-blocking execution or resource safety from names or isolated syntax. Trace the relevant boundary, including delegation/framework behavior where necessary; qualify what evidence cannot establish.

## Inline comments

Explain the reason, protected invariant or constraint behind non-obvious ordering, synchronization/visibility, locking/transactions, cleanup, recovery/retry, security, unsafe/FFI, borrowing, platform quirks, compatibility workarounds and algorithmic trade-offs. Explain why an apparent simplification would be wrong when that is useful information.

Before removing redundancy, check whether the comment carries a directive, safety argument, legal notice, generated marker or meaningful TODO. Preserve valuable rationale. Avoid explanations of standard syntax or comments repeating assignments, branches and returns.

## Version and attribution

Use authoritative module/project metadata: Maven's resolved effective model when available, Gradle version configuration, Cargo package/workspace inheritance, explicit policy, user-provided attribution or trusted existing credits. Do not run networked metadata tasks merely to fill optional tags.

Keep current module/project release, API introduction release, dependency version, language/runtime version and toolchain version distinct. Current version does not establish `@since`. Put policy-required current-release metadata at a supported level rather than every declaration.

Never invent versions, introduction dates, identities or AI authorship. Preserve valid attribution; Git blame alone is not proof of original authorship. Omit unknown optional author/introduction metadata or report missing required values. Cargo authors do not identify every function's author.
