# Java best practices

These rules complement `code-standards.md` and apply to Java 17 or newer.

- Declare fields `private final` whenever possible and avoid unnecessary local reassignment.
- Prefer `orElseThrow`, `map`, and `ifPresent` over unchecked `Optional.get()`.
- Validate required arguments with `Objects.requireNonNull` and a named message constant.
- Use parameterized types and pattern matching with `instanceof` where supported.
- Use streams for clear transformations and loops for side effects or clearer control flow.
- Catch only exception types that can be handled; never leave a catch block empty or silently return `null`.
- Keep HTTP exception mapping in `exception/`, using `@RestControllerAdvice` with Spring.
- Name boolean methods clearly, such as `isValid`, `hasPermission`, or `canPublish`.
- Name conversion methods by source and destination, such as `toDto` and `fromEntity`.
- Name tests after the condition and expected outcome, such as `shouldThrowWhenUserDoesNotExist`.

At the end of a Java change, inspect the build files and run the project's test and static-analysis commands. Common examples are `mvn test`, `./gradlew test`, and `./gradlew check`.

