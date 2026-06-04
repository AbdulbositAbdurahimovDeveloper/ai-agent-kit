# Code Review Rules

Before finalizing changes, verify:

- Code compiles.
- No unused imports.
- No dead code.
- No fake fields or methods.
- No wrong package names.
- No broken mapper references.
- No entity returned directly from controller.
- No repository call inside controller.
- Transactions are correct.
- Validation is present.
- Pagination is used for list APIs.
- Existing project style is preserved.
- No unrelated files were changed.