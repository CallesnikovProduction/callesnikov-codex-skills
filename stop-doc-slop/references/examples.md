# Documentation transformations

Self-contained excerpts for particular contracts, not templates for every declaration. Preserve repository language and include only useful details.

## Java: behavior and caller contract

Replace vague text such as “Efficiently handles rounding” with the observable rule established by the body:

```java
/** Converts nonnegative durations to whole minutes, rounding up. */
public final class Durations {
    private Durations() {}

    /**
     * Returns the number of whole minutes needed to cover {@code seconds}.
     *
     * @param seconds nonnegative duration in seconds
     * @return zero for zero seconds; otherwise the duration rounded up to minutes
     * @throws IllegalArgumentException if {@code seconds} is negative
     */
    public static long minutes(long seconds) {
        if (seconds < 0) throw new IllegalArgumentException("negative duration");
        return seconds / 60 + (seconds % 60 == 0 ? 0 : 1);
    }
}
```

“Nonnegative” and the negative-input condition carry contract information. No author or introduction version is known, so none is added.

## Kotlin: extension receiver without inferred scheduling

```kotlin
/**
 * Returns this text's character count.
 *
 * @receiver text to measure
 * @return the number of UTF-16 code units
 */
suspend fun String.measuredLength(): Int = length
```

The body establishes the result and contains no suspension point. `suspend` does not establish an IO dispatcher, background execution or a cancellable operation. Do not invent those guarantees.

## Rust: errors, panics and unsafe preconditions

```rust
//! Small parsing and indexing examples.

/// Parses a decimal byte using [`str::parse`].
///
/// # Errors
/// Returns the parser error for text outside the accepted `u8` syntax or range.
///
/// # Examples
/// ```
/// assert_eq!(doc_examples::parse_byte("7").unwrap(), 7);
/// ```
pub fn parse_byte(text: &str) -> Result<u8, std::num::ParseIntError> {
    text.parse()
}

/// Returns the first element.
///
/// # Panics
/// Panics if `values` is empty.
pub fn first(values: &[u8]) -> u8 {
    values[0]
}

/// Copies the byte at `ptr`.
///
/// # Safety
/// `ptr` must be aligned, valid for reading one initialized byte, and must not
/// be concurrently mutated during this read.
pub unsafe fn read_byte(ptr: *const u8) -> u8 {
    // SAFETY: The caller guarantees validity and absence of concurrent mutation.
    unsafe { *ptr }
}
```

The runnable excerpt uses crate name `doc_examples`. In a repository, use its actual crate name and edition.

## Inline rationale and preservation

Keep: `// Publish the payload before the volatile flag so readers see initialized data.` when that is the implemented visibility protocol.

Usually remove: `// Return the count.` before `return count;` when it carries no directive or additional contract.

Do not delete SAFETY explanations, suppression directives, generation markers or meaningful TODOs as filler.

## Conflicting evidence

A comment promises cancellation propagation but a catch logs all exceptions without rethrowing cancellation. Report the mismatch and inspect the intended contract. A documentation-only request authorizes neither changing the catch nor substituting an unsupported contract.
