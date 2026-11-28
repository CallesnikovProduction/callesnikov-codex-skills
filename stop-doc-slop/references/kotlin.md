# KDoc

Use `/** ... */`, Markdown and Kotlin symbol links such as `[Type.member]` or `[label][Type.member]`. Resolve names in the declaration's scope; do not copy Java's `{@link ...}` or `#member` syntax.

Use relevant supported tags: `@param`, `@property`, `@constructor`, `@receiver`, `@return`, `@throws`, `@sample`, `@see`, `@author` and `@since`. Match parameter/property names and sample symbols. There is no standard KDoc `@version`; use module metadata or a documented project extension. Deprecation uses Kotlin's annotation, not a JavaDoc `@deprecated` tag; report missing annotations rather than changing them in a documentation-only task. Do not add `@suppress` to conceal failures.

Explain meaningful receiver/nullability contracts, Java interoperability, suspension, cancellation propagation, blocking work and Flow cold/hot, sharing or collection behavior. `suspend`, Flow or a coroutine builder alone proves neither dispatcher choice nor thread safety, structured ownership or cancellation guarantees. Inspect delegation and lifecycle when needed.

Follow configured Dokka module/package includes for larger responsibilities rather than adding Java package documentation to Kotlin source.

Verification: discover existing Dokka tasks, variants, includes and diagnostic policy. Check links/tags and semantics manually when Dokka is unavailable; report that gap. Kotlin compilation alone does not validate generated KDoc. Do not add plugins or alter annotations to make generation pass.

Reference: [Kotlin KDoc documentation](https://kotlinlang.org/docs/kotlin-doc.html).
