# Universal AI Agent Promptlar

Bu fayl real projectlarda AI agentga task berish uchun tayyor promptlar to‘plami.

Bu promptlar `AGENTS.md` va `.skills/` qoidalaridan foydalanishga majbur qiladi.

---

## Har bir prompt boshiga qo‘shiladigan umumiy qism

Real projectda AI agentga task berishda quyidagi blokni prompt boshiga qo‘shing:

```text
Before doing this task:

1. Read AGENTS.md.
2. Read all relevant files from .skills directory.
3. Inspect the existing project structure.
4. Find similar existing implementations.
5. Follow the existing code style.
6. Do not guess fields, relations, methods, packages, or business rules.
7. Do not change unrelated files.
8. Implement only the requested task.
9. Keep changes minimal and production-ready.
10. Review your changes using .skills/code-review-rules.md.
11. If the target module or package is unclear, ask me before changing files.
```

---

## 1. Yangi feature qo‘shish prompti

```text
Before doing this task:

1. Read AGENTS.md.
2. Read all relevant files from .skills directory.
3. Inspect the existing project structure.
4. Find similar existing implementations.
5. Follow the existing code style.
6. Do not guess fields, relations, methods, packages, or business rules.
7. Do not change unrelated files.
8. Implement only the requested task.
9. Review your changes using .skills/code-review-rules.md.

Task:

Implement this feature:

[FEATURE NOMI]

Business requirement:

[BU YERGA FEATURE NIMA QILISHI KERAKLIGINI YOZAMAN]

Technical requirements:

- Use existing architecture.
- Keep controller thin.
- Put business logic in service.
- Use existing DTO, mapper, repository, and exception style.
- Add validation where needed.
- Add pagination if this is a list API.
- Use transaction where needed.
- Do not expose entity directly from API.
- Do not create unrelated files.

Expected result:

[QANDAY NATIJA KERAK]

After implementation, explain:
- changed files
- added logic
- API changes if any
- database changes if any
- manual checks required
```

---

## 2. Bug fix prompti

```text
Before doing this task:

1. Read AGENTS.md.
2. Read all relevant files from .skills directory.
3. Inspect the existing implementation.
4. Find the root cause before changing code.
5. Do not rewrite unrelated logic.
6. Keep the fix minimal.
7. Do not change public API contract unless required.
8. Review your changes using .skills/code-review-rules.md.

Task:

Fix this bug:

[BUG TAVSIFI]

Error/log:

[ERROR YOKI LOG]

Expected behavior:

[TO‘G‘RI ISHLASHI KERAK BO‘LGAN HOLAT]

Requirements:

- Find the root cause.
- Apply the smallest safe fix.
- Do not redesign the module.
- Do not change unrelated files.
- Do not hide the problem with try/catch.
- Explain why the bug happened.

After fixing, explain:
- root cause
- changed files
- why this fix is safe
- what should be tested
```

---

## 3. Refactor prompti

```text
Before doing this task:

1. Read AGENTS.md.
2. Read .skills/refactor-rules.md.
3. Read .skills/code-review-rules.md.
4. Inspect the target files.
5. Do not change behavior.
6. Do not change unrelated files.
7. If the refactor scope is unclear, ask me first.

Task:

Refactor this part:

Target:

[CLASS/PACKAGE/MODULE NOMI]

Goal:

[REFACTOR MAQSADI]

Rules:

- Preserve existing behavior.
- Keep public API contract unchanged.
- Do not change database schema unless explicitly requested.
- Do not rewrite unrelated code.
- Remove duplication only when safe.
- Improve readability and maintainability.
- Keep changes reviewable.

After refactor, explain:
- what changed
- what stayed the same
- behavior changes if any
- risks
- files changed
```

---

## 4. Code review prompti

```text
Before doing this task:

1. Read AGENTS.md.
2. Read .skills/code-review-rules.md.
3. Do not modify files.
4. Only review and report.

Task:

Review this code:

Target:

[CLASS/PACKAGE/MODULE NOMI]

Check:

- architecture violations
- business logic in wrong layer
- duplicated logic
- bad naming
- missing validation
- missing transaction
- possible NPE
- wrong mapper usage
- wrong repository usage
- performance issues
- database/index concerns
- security/permission risks
- API contract risks

Return:

1. Critical problems.
2. Medium problems.
3. Minor improvements.
4. Suggested fix plan.
5. Do not edit files until I confirm.
```

---

## 5. Database/schema analiz prompti

```text
Before doing this task:

1. Read AGENTS.md.
2. Read .skills/database-rules.md.
3. Inspect existing entities, migrations, repositories, and queries.
4. Do not change files yet.
5. Only analyze and report.

Task:

Analyze this database/schema part:

Target:

[ENTITY/TABLE/MODULE NOMI]

Check:

- table design
- entity mapping
- relations
- indexes
- unique constraints
- nullable fields
- enum usage
- query performance
- N+1 risk
- pagination risk
- migration consistency

Return:

1. Current structure summary.
2. Problems found.
3. Performance risks.
4. Recommended schema changes.
5. Recommended code changes.
6. Do not modify files until I confirm.
```

---

## 6. Mapper/DTO prompti

```text
Before doing this task:

1. Read AGENTS.md.
2. Read .skills/java-spring-rules.md.
3. Inspect existing DTO and mapper style.
4. Use existing MapStruct patterns if the project uses MapStruct.
5. Do not put business logic inside mapper.
6. Do not guess fields.
7. Do not change unrelated files.

Task:

Implement or fix mapper/DTO logic:

Target:

[MAPPER/DTO/ENTITY NOMI]

Requirement:

[NIMA QILISH KERAK]

Rules:

- Use existing mapper style.
- Use BaseMapper only if project already uses it.
- Do not force special methods into BaseMapper.
- For update, use @MappingTarget when existing entity must be updated.
- Use separate summary DTO methods only where needed.
- Do not call repository from mapper.
- Do not expose entity directly from API.

After implementation, explain:
- changed DTOs
- changed mapper methods
- mapping behavior
- fields intentionally ignored if any
```

---

## 7. API endpoint prompti

```text
Before doing this task:

1. Read AGENTS.md.
2. Read .skills/api-rules.md.
3. Read .skills/backend-rules.md.
4. Inspect existing controller and service style.
5. Do not change unrelated endpoints.
6. Do not expose entity directly.

Task:

Create or update API endpoint:

Endpoint purpose:

[API NIMA QILISHI KERAK]

Request:

[REQUEST PARAMS/BODY]

Response:

[RESPONSE QANDAY BO‘LISHI KERAK]

Rules:

- Use request DTO where needed.
- Use response DTO.
- Validate request with @Valid.
- Keep controller thin.
- Put logic in service.
- Use pagination for list APIs.
- Use existing response wrapper if project has one.
- Use existing exception handling.

After implementation, explain:
- endpoint path and method
- request format
- response format
- files changed
- validation added
```

---

## 8. Test yozish prompti

```text
Before doing this task:

1. Read AGENTS.md.
2. Read .skills/testing-rules.md.
3. Inspect existing test style.
4. Do not introduce a new testing style if one already exists.
5. Test meaningful behavior, not only mocks.

Task:

Add or update tests for:

[CLASS/MODULE/FEATURE NOMI]

Test cases:

[KERAKLI TEST HOLATLARI]

Rules:

- Follow existing test structure.
- Use unit tests for business logic.
- Use integration tests for critical API/database flows if project already supports it.
- Cover success case.
- Cover validation error.
- Cover not found case.
- Cover permission/ownership case if relevant.
- Do not write meaningless tests.

After implementation, explain:
- test files changed
- covered scenarios
- how to run tests
```

---

## 9. Performance analiz prompti

```text
Before doing this task:

1. Read AGENTS.md.
2. Read .skills/database-rules.md.
3. Inspect code before suggesting changes.
4. Do not change files yet.
5. Analyze first.

Task:

Analyze performance for:

[QUERY/API/MODULE NOMI]

Current problem:

[SEKINLIK YOKI MUAMMO TAVSIFI]

Check:

- database query performance
- missing indexes
- N+1 queries
- unnecessary joins
- unpaginated lists
- heavy mapping
- excessive memory usage
- repeated external calls
- caching opportunities
- transaction scope

Return:

1. Likely bottlenecks.
2. How to verify them.
3. Recommended fixes.
4. Index suggestions if needed.
5. Code changes needed.
6. Risk of each change.
7. Do not modify files until I confirm.
```

---

## 10. Task bajarishdan oldin projectni o‘rganish prompti

```text
Before doing this task:

1. Read AGENTS.md.
2. Read all relevant files from .skills directory.
3. Do not modify files yet.
4. Only inspect and summarize.

Task:

Study this project/module before implementation:

Target:

[PROJECT/MODULE/PACKAGE NOMI]

Find and summarize:

1. Architecture style.
2. Main packages.
3. Entity/DTO/Mapper/Service/Repository patterns.
4. Exception handling style.
5. Response wrapper style.
6. Transaction style.
7. Validation style.
8. Similar existing implementations.
9. Risks for future changes.

Return a clear summary and wait for my next instruction.
```

---

## Eslatma

Promptda har doim targetni aniq yozing.

Yomon:

```text
Buni refactor qil.
```

Yaxshi:

```text
EmployeeService va EmployeeController ichidagi employee filter flow’ni refactor qil. Public API contract o‘zgarmasin. Repository querylar va DTO nomlariga tegma.
```

Yomon:

```text
DBni to‘g‘rila.
```

Yaxshi:

```text
Company -> Branch -> DepartmentUnit -> StaffingPosition -> Employee hierarchy bo‘yicha entity relationlar, create/update flow va mapper/service ishlashini analiz qil. Hozircha file o‘zgartirma, faqat muammo va fix plan ber.
```
