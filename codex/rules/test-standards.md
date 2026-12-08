# Java test standards

- Every business rule must have unit-test coverage.
- Treat 80% line coverage as the minimum when the project defines that threshold; coverage alone is not quality.
- Tests should be Fast, Independent, Repeatable, and Self-validating. The Timely principle is optional.
- Unit tests must not use databases, networks, queues, files, or external services. Use mocks or in-memory implementations.
- Do not depend on current time or randomness. Inject a `Clock` and use fixed values.
- Each test should verify one behavior with preparation, execution, and verification, using meaningful assertions.
- Use parameterized tests for one behavior across multiple inputs.
- Use `@ExtendWith(MockitoExtension.class)` for tests with mocks and `@InjectMocks` for constructor-injected classes.
- Stub only values used by the test; prefer specific arguments over broad `any()` matchers.
- Verify interactions only when they are part of the requirement; use `never()` for required non-actions.

