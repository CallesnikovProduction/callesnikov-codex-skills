# JavaDoc

Match the project's actual JDK, doclet and conventions. Do not migrate to newer syntax merely because the locally installed JDK supports it.

- Start with a useful summary. Use `{@code ...}` for code/literals and `{@link Type#member}` for resolvable symbols; check overloaded signatures, imports and visibility.
- Use `@param name` and `@param <T>` for meaningful value/type parameters; names must match. Use `@return` for a meaningful non-void result and `@throws` for evidenced caller-relevant exceptions. Do not invent parameters or exception behavior.
- Preserve inherited contracts; use `{@inheritDoc}` only in contexts supported by the selected JDK/doclet, rather than replacing inherited guarantees with narrower implementation prose.
- Use `@see` where useful. Add `@author` only for supported, established attribution; `@since` only for known introduction releases. Use `@version` only when policy requires current-release metadata and the declaration supports it (standard JDK 21 doclet: module/package/type/overview, not individual methods).
- Use `package-info.java` for package documentation and `module-info.java` documentation for named module responsibility. Preserve package annotations and other compiler inputs.

Verification: reuse configured Javadoc/DocLint tasks and warning policy. If none exists, consider scoped installed `javadoc` with the project's source level/classpath and external output for read-only sources. Do not assume generation compiles or executes snippets, or establishes contract truth. Inspect unresolved links, invalid tags/parameters and markup diagnostics.

Reference: [JDK 21 standard doclet specification](https://docs.oracle.com/en/java/javase/21/docs/specs/javadoc/doc-comment-spec.html). Use the matching specification for other toolchains.
