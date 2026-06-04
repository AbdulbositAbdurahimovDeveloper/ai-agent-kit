# AI Agent Kit Promptlar

Bu fayl `ai-agent-kit` repository bilan ishlaganda AI agentga beriladigan tayyor promptlar uchun.

Bu promptlar quyidagi holatlar uchun ishlatiladi:

* `universal/` template’ni yangilash
* yangi skill qo‘shish
* `your-projects/<project-name>/` uchun project-specific agent template yaratish
* mavjud project template’ni refactor qilish
* `README.md`, `AGENTS.md`, `.skills/*.md` fayllarni tartibga keltirish

---

## Har bir prompt boshiga qo‘shiladigan umumiy qism

Quyidagi blokni `ai-agent-kit` ichida AI agentga task berishda har safar prompt boshiga qo‘shish tavsiya qilinadi:

```text
Before doing this task:

1. Read root AGENTS.md.
2. Understand the repository structure.
3. Do not modify universal/ unless I explicitly ask to update universal.
4. If the target folder is unclear, ask me before changing files.
5. Modify only the requested directory.
6. Do not change unrelated project templates.
7. Do not delete existing rules unless I explicitly request it.
8. Keep all Markdown files clean, readable, and practical.
9. After changes, explain:
   - target directory changed
   - files changed
   - what was added or updated
   - whether universal/ was touched
   - what I should do next
```

---

## 1. Yangi project template yaratish prompti

```text
Before doing this task:

1. Read root AGENTS.md.
2. Understand the repository structure.
3. Do not modify universal/ unless I explicitly ask to update universal.
4. Modify only the requested directory.
5. Keep all Markdown files clean, readable, and practical.

Task:

Create a new project-specific AI agent template for this project:

Project name:
[PROJECT_NAME]

Target directory:
your-projects/[PROJECT_NAME]

Requirements:

1. Copy the structure from universal/.
2. Create:
   - AGENTS.md
   - .skills/
3. Add a new file:
   - .skills/project-specific-rules.md
4. Do not change universal/.
5. Do not change other project templates.
6. Keep the project-specific rules practical and production-oriented.

Project context:

[BU YERGA PROJECT HAQIDA MA’LUMOT YOZILADI]

After finishing, explain which files were created.
```

---

## 2. Project-specific template’ni refactor qilish prompti

```text
Before doing this task:

1. Read root AGENTS.md.
2. Read the target project template files.
3. Do not modify universal/.
4. Modify only the requested project folder.
5. Do not change unrelated files.
6. If something is unclear, ask before editing.

Task:

Refactor the AI agent rules for this project template:

Target directory:
your-projects/[PROJECT_NAME]

Goal:

[BU YERGA NIMA O‘ZGARISH KERAKLIGINI YOZAMAN]

Requirements:

1. Keep the existing structure.
2. Improve clarity.
3. Remove duplicated rules if they exist.
4. Keep project-specific rules inside .skills/project-specific-rules.md.
5. Do not remove useful existing rules.
6. Do not modify universal/.
7. Do not modify other project folders.

After finishing, explain:
- changed files
- added rules
- removed duplicated rules
- any manual checks required
```

---

## 3. Universal template’ga yangi skill qo‘shish prompti

Bu prompt faqat umumiy qoida hamma projectlarga kerak bo‘lsa ishlatiladi.

```text
Before doing this task:

1. Read root AGENTS.md.
2. Read universal/AGENTS.md.
3. Read existing universal/.skills files.
4. Modify only universal/.
5. Do not modify your-projects/.
6. Do not duplicate an existing skill.
7. Keep the new skill focused and practical.

Task:

Add a new universal skill:

Skill name:
[SKILL_NAME].md

Target:
universal/.skills/[SKILL_NAME].md

Purpose:

[BU SKILL NIMA UCHUN KERAK]

Requirements:

1. The skill must be useful for many projects.
2. Write clear AI-agent instructions.
3. Avoid vague rules.
4. Use practical backend/software engineering rules.
5. Keep the file focused on one topic.
6. If existing skills already cover this topic, improve the existing skill instead of creating a duplicate.

After finishing, explain:
- whether a new file was created or existing file updated
- what rules were added
- why this belongs to universal/
```

---

## 4. Universal template’ni yaxshilash prompti

```text
Before doing this task:

1. Read root AGENTS.md.
2. Read universal/AGENTS.md.
3. Read all files inside universal/.skills.
4. Modify only universal/.
5. Do not modify your-projects/.
6. Do not remove existing useful rules.
7. Keep rules practical and reusable.

Task:

Improve the universal AI agent template.

Target directory:
universal/

Goal:

[BU YERGA NIMA YAXSHILASH KERAKLIGINI YOZAMAN]

Requirements:

1. Keep the structure clean.
2. Improve instruction clarity.
3. Remove duplicate or weak rules.
4. Do not add project-specific logic.
5. Rules must stay reusable for different backend projects.
6. Keep AGENTS.md as the main entry point.
7. Keep .skills files focused by topic.

After finishing, explain:
- files changed
- what improved
- whether any rule was removed
- how this affects future project templates
```

---

## 5. Project uchun alohida skill qo‘shish prompti

```text
Before doing this task:

1. Read root AGENTS.md.
2. Read the target project template.
3. Do not modify universal/.
4. Modify only the requested project folder.
5. Do not create duplicate skill files.
6. Keep the skill project-specific.

Task:

Add a new project-specific skill.

Project:
[PROJECT_NAME]

Target:
your-projects/[PROJECT_NAME]/.skills/[SKILL_NAME].md

Skill purpose:

[BU SKILL NIMA UCHUN KERAK]

Project context:

[PROJECT HAQIDA KERAKLI MA’LUMOT]

Requirements:

1. The skill must apply only to this project.
2. Do not add this to universal/.
3. Keep the file focused.
4. Use clear and direct rules.
5. Include forbidden actions if needed.
6. Include expected workflow if needed.

After finishing, explain:
- created file
- main rules added
- why it is project-specific
```

---

## 6. README yangilash prompti

```text
Before doing this task:

1. Read root AGENTS.md.
2. Read README.md.
3. Do not modify universal/ or your-projects/ unless required.
4. Modify only documentation files.
5. Keep README in Uzbek language.
6. Keep examples practical.

Task:

Update README.md.

Goal:

[README'DA NIMA TUSHUNTIRILISHI KERAK]

Requirements:

1. README must be Uzbek.
2. Explain usage clearly.
3. Include terminal commands where useful.
4. Include examples.
5. Explain universal/ and your-projects/ difference.
6. Keep it easy to understand for future usage.

After finishing, explain what sections were updated.
```

---

## 7. Agent qoidalarini tekshirtirish prompti

```text
Before doing this task:

1. Read root AGENTS.md.
2. Read the requested AGENTS.md and .skills files.
3. Do not edit files yet.
4. Only analyze and report problems.

Task:

Review this AI agent template:

Target:
[universal yoki your-projects/PROJECT_NAME]

Check for:

1. Duplicate rules.
2. Weak or vague instructions.
3. Conflicting rules.
4. Missing safety rules.
5. Missing project-specific rules.
6. Rules that are too generic.
7. Rules that may cause bad code generation.

Return:

1. Problems found.
2. Why each problem matters.
3. Recommended fixes.
4. Do not modify files until I confirm.
```

---

## 8. Real projectga copy qilishdan oldin tekshirish prompti

```text
Before doing this task:

1. Read root AGENTS.md.
2. Read target project template.
3. Do not modify files unless I ask.
4. Only verify readiness.

Task:

Check whether this project-specific AI agent template is ready to copy into a real project.

Target:
your-projects/[PROJECT_NAME]

Check:

1. AGENTS.md exists.
2. .skills directory exists.
3. project-specific-rules.md exists if needed.
4. Rules are not too generic.
5. Rules do not accidentally mention another project.
6. universal/ was not modified.
7. Template is safe to copy into the real project root.

Return:

- ready or not ready
- missing files
- weak parts
- recommended improvements
```

---

## Eslatma

Agar promptda target aniq bo‘lmasa, AI agent o‘zi taxmin qilmasligi kerak.

Masalan bunday prompt yaxshi emas:

```text
Skilllarni refactor qil.
```

Bunday yozish kerak:

```text
Faqat your-projects/hr-erp-backend ichidagi .skills fayllarni refactor qil. universal ichiga tegma.
```
