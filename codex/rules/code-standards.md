# Code standards

These standards apply to Java backend code unless the project documents a more specific constraint.

- Do not add comments or Javadoc unless they explain a decision that cannot be expressed clearly in code.
- Use clear names that express intent and preserve the project's established language convention for domain identifiers.
- Follow the configured formatter. If none exists, use two-space indentation, braces for all control-flow statements, no wildcard imports, and a 100-column target.
- Keep classes/files at or below 100 lines and methods at or below 30 lines where practical.
- Prefer guard clauses over deeply nested conditionals.
- Keep methods and constructors to three parameters or fewer; group related data in a named record or value object.
- Prefer immutable fields and values. Do not mutate received parameters, collections, or shared state without a clear reason.
- Use `==` for primitives and enums; use `equals` or `Objects.equals` for objects.
- Return empty collections instead of `null`. Use `Optional` for absent return values, not parameters, fields, or collections.
- Do not use raw types or `Object` as a generic escape hatch. Do not modify source collections inside streams.
- Extract business constants, status codes, limits, and messages into named constants.
- Use specific runtime exceptions and preserve causes when wrapping errors.
- Use constructor injection, SLF4J placeholders, and never log secrets or sensitive data.

