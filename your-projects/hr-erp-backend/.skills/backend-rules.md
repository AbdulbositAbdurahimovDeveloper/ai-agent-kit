# Backend Development Rules

Use these rules for any backend project.

## General Backend Rules

* Keep business logic in the service layer.
* Keep controllers thin.
* Keep repositories focused on persistence.
* Use DTOs for API input/output.
* Do not expose database entities directly.
* Validate input at API boundaries.
* Handle errors through centralized exception handling.
* Use transactions explicitly for write operations.
* Use read-only transactions for read operations.
* Support pagination for list endpoints.
* Keep code deterministic and easy to debug.

## Create Operation Flow

Recommended flow:

1. Validate request DTO.
2. Check required related entities.
3. Check business constraints.
4. Map request DTO to entity.
5. Set relations manually if needed.
6. Save entity.
7. Map saved entity to response DTO.
8. Return response.

## Update Operation Flow

Recommended flow:

1. Find existing entity.
2. Validate request DTO.
3. Check related entities if relation fields are changed.
4. Apply changes to the existing entity.
5. Save if needed.
6. Return response DTO.

Do not create a new entity for update when existing entity must be preserved.

## Delete Operation Flow

Prefer soft delete when the project has status fields or audit requirements.

Use physical delete only when the business explicitly requires it.

## List and Filter APIs

List APIs should usually support:

* page
* size
* sort
* search
* status
* date range
* parent relation filters when needed

Do not return large unpaginated lists unless the data is guaranteed to be small.

## Validation Rules

Use request DTO validation.

Examples:

* Required text: `@NotBlank`
* Required object: `@NotNull`
* Required list: `@NotEmpty`
* Email: `@Email`
* Positive number: `@Positive`
* Min/max constraints when needed

Do not rely only on frontend validation.

## Error Handling

Use existing project exceptions.

Do not return raw error strings.

Bad:

```java
return "Employee not found";
```

Good:

```java
throw new ResourceNotFoundException("Employee not found");
```

Follow the project's actual exception style.

## Logging

Log useful technical details.

Do not log:

* passwords
* access tokens
* refresh tokens
* secret keys
* full personal sensitive data
* large request bodies without reason

## Security

Never trust client input.

Always validate:

* user permissions
* ownership
* company/tenant access
* role-based access
* status-based restrictions

Do not implement authorization by frontend assumptions.
