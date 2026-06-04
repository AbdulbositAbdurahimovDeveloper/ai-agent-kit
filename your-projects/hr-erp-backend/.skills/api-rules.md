# API Rules

- Use REST-style endpoints when possible.
- Use request DTOs for input.
- Use response DTOs for output.
- Validate request DTOs with @Valid.
- Use pagination for list endpoints.
- Keep response structure consistent with the project.
- Do not expose internal entity fields.
- Do not return raw strings for errors.
- Do not change existing API contracts unless requested.