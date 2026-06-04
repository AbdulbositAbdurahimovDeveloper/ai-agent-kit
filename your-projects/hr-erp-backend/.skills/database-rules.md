# Database Rules

- Use proper foreign keys.
- Use indexes for searchable and filterable fields.
- Use unique constraints for business uniqueness.
- Avoid nullable fields unless business allows it.
- Do not duplicate data without clear reason.
- Do not create relations by guessing.
- For PostgreSQL, consider indexes on foreign keys, status fields, created_at, and frequently filtered columns.
- For case-insensitive search with lower(field), consider functional indexes if performance matters.
- If the project uses Liquibase or Flyway, create migrations instead of relying only on entity changes.
- Never change schema without checking existing migrations and entities.