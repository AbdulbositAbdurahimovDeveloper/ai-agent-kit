# AI Agent Kit Instructions

This repository stores reusable AI agent instruction templates and project-specific agent configurations.

The purpose of this repository is to help the user keep consistent coding rules, architecture rules, review rules, and workflow instructions for different software projects.

## Repository Structure

```text
ai-agent-kit/
├── universal/
│   ├── AGENTS.md
│   └── .skills/
├── your-projects/
│   └── <project-name>/
├── AGENTS.md
└── README.md
```

## Directory Meaning

### `universal/`

This directory contains the base universal agent template.

It should be reusable for any project.

Do not modify files inside `universal/` unless the user explicitly asks to update the universal template.

### `your-projects/`

This directory contains project-specific copies of the universal template.

Each project directory may have its own customized:

* `AGENTS.md`
* `.skills/`
* `project-specific-rules.md`
* additional project documentation

Project-specific changes must be made inside the requested project directory only.

Example:

```text
your-projects/hr-erp-backend/
├── AGENTS.md
└── .skills/
```

## Core Rule

Never modify `universal/` unless the user explicitly says one of the following:

* update universal
* change universal
* modify universal template
* add this rule to universal
* make this default for all projects

If the user asks to customize rules for a specific project, modify only that project directory under `your-projects/`.

## Scope Safety

Before making any change, identify the requested target directory.

If the target is unclear, ask a clarification question before editing files.

Examples:

Good clarification:

```text
Which target should I update: universal template or your-projects/hr-erp-backend?
```

Do not guess the target folder.

## Refactor Rules

When the user asks to refactor agent rules or skills:

1. Confirm the target directory.
2. Read existing files in that directory.
3. Preserve the structure unless a change is requested.
4. Modify only the relevant files.
5. Do not rewrite unrelated files.
6. Do not delete existing rules unless explicitly requested.
7. Keep the rules practical and project-focused.

## Creating New Project Template

When creating a new project-specific template:

1. Copy from `universal/`.
2. Create a new directory inside `your-projects/<project-name>/`.
3. Keep the same structure:

    * `AGENTS.md`
    * `.skills/`
4. Add project-specific rules only inside that project directory.
5. Do not modify `universal/`.

## Creating New Skill Files

When adding a new skill:

1. Determine whether it belongs to `universal/` or a specific project.
2. If it is useful for all projects, add it to `universal/.skills/` only when explicitly requested.
3. If it is project-specific, add it to `your-projects/<project-name>/.skills/`.
4. Skill files must be focused and small.
5. One skill file should cover one topic.

Good skill file examples:

```text
database-rules.md
mapper-rules.md
security-rules.md
testing-rules.md
deployment-rules.md
project-specific-rules.md
```

Bad skill file examples:

```text
all-rules.md
misc.md
random.md
notes.md
```

## Skill File Style

Skill files must be written as clear instructions for AI agents.

Rules should be:

* direct
* practical
* specific
* production-oriented
* easy to follow
* not overly theoretical

Avoid vague instructions.

Bad:

```text
Write good code.
```

Good:

```text
Do not put repository calls inside controllers. Controllers must call services only.
```

## Project-Specific Rules

For each project, prefer adding a dedicated file:

```text
.skills/project-specific-rules.md
```

This file should include:

* project architecture
* main domain model
* naming conventions
* deprecated modules
* forbidden changes
* existing patterns that must be followed
* project-specific workflow rules

## Editing Policy

When editing this repository:

* Do not change unrelated folders.
* Do not change multiple project templates unless requested.
* Do not update universal and project-specific templates together unless requested.
* Do not remove existing instructions without explaining why.
* Do not create duplicate rules if an existing skill file already covers the topic.
* Keep Markdown clean and readable.

## Final Response Format

After completing changes, respond with:

1. Target directory changed.
2. Files changed.
3. What was added or updated.
4. Whether `universal/` was touched.
5. Any manual step the user should do next.
