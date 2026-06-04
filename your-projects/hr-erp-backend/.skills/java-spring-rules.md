# Java Spring Boot Rules

Use these rules for Java Spring Boot projects.

## Java Style

* Use meaningful English names.
* Use camelCase for methods and variables.
* Use PascalCase for classes and interfaces.
* Use UPPER_SNAKE_CASE for constants.
* Keep methods small and focused.
* Avoid duplicated logic.
* Avoid unnecessary static methods.
* Avoid magic numbers and magic strings.
* Use `final` where it improves safety and readability.
* Prefer immutable DTOs when the project style supports it.

## Spring Rules

* Use constructor injection.
* Do not use field injection.
* Use `@Service` for business services.
* Use `@Repository` for persistence components when needed.
* Use `@RestController` for REST controllers.
* Use `@Transactional` on service methods, not controller methods.
* Use `@Transactional(readOnly = true)` for read-only methods.
* Keep controllers thin.
* Do not inject repositories into controllers.
* Do not inject controllers into services.

## Controller Rules

Controller should:

* Accept request.
* Validate DTO.
* Call service.
* Return response.

Controller should not:

* Contain business logic.
* Call repository.
* Manually build complex entities.
* Handle transactions.
* Perform complex mapping.

## Service Rules

Service should:

* Validate business rules.
* Check entity existence.
* Check permissions when required.
* Manage transactions.
* Call repositories.
* Call mappers.
* Return DTOs or domain results.

## Repository Rules

Repository should:

* Use Spring Data methods when simple.
* Use `@Query` only when needed.
* Use Specification/Criteria for dynamic filters.
* Avoid business logic.

## DTO Rules

Request DTO:

* Contains client input.
* Has validation annotations.
* Does not contain entity logic.

Response DTO:

* Contains only data needed by API consumer.
* Does not expose internal fields unless required.

## Entity Rules

Entity should:

* Represent database table.
* Contain relations.
* Contain persistence annotations.

Entity should not:

* Be returned directly from API.
* Contain API-specific logic.
* Depend on DTOs.
* Depend on controllers or services.

## Mapper Rules

Use MapStruct if the project already uses it.

Mapper should:

* Convert Entity to DTO.
* Convert DTO to Entity.
* Update existing entity using `@MappingTarget` when needed.

Mapper should not:

* Call repository.
* Contain business validation.
* Hide complex business logic.
* Guess relations.

## MapStruct BaseMapper

Generic BaseMapper is acceptable only for common methods:

```java
public interface BaseMapper<E, D> {

    D toDto(E entity);

    E toEntity(D dto);
    
}
```

## Update Mapping

For update operations:

```java
void updateEntityFromRequest(EmployeeRequest request, @MappingTarget Employee entity);
```

Do not replace an existing persistent entity with a new object unless explicitly required.

## Exception Rules

Use the existing exception mechanism.

Common examples:

* Resource not found
* Bad request
* Conflict
* Access denied
* Validation error

Do not create new exception types if existing ones already solve the case.

## Testing Rules

For important logic, add or update tests.

Prefer:

* Unit tests for pure business logic.
* Repository tests for custom queries.
* Integration tests for critical API flows.
