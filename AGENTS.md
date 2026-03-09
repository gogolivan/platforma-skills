# AGENTS.md

## Structure of a skill
Every skill must follow this directory structure:

```
skill-name/
├── SKILL.md              # Required: Metadata + core instructions (<500 lines)
├── scripts/              # Executable code
├── references/           # Supplementary context (schemas) 
└── assets/               # Templates or static files used in output
```

## SKILL.md
```md
---
name: skill-name
description: 
---
```

- **name**: Must be 1–64 characters and contain only lowercase letters, numbers, and hyphens.
- **description**: Max 1,024 characters. 
Maximum of 1,024 characters. Describe the capability in the third person and include positive and negative triggers such as `Use when...` and `Don't use it for...`.

Bad: "Skill." (Too vague)
Good: "Use when the user wants to ... . Don't use it for ... ."

### Rules
- Keep SKILL.md lean by limiting the file to <500 lines
- Use Flat Subdirectories
- Explicit Path by always use relative paths with forward slashed `/`