# AGENTS.md

Guidelines for AI agents working in this repository.

## Repository Overview

This repository contains an **Agent Skill** for logo design following the [Agent Skills specification](https://agentskills.io/specification.md).

- **Name**: Logo Design Skill
- **License**: MIT

## Repository Structure

```
logo-design-skill/
├── skills/
│   └── logo-design/
│       └── SKILL.md        # Main skill file
├── CLAUDE.md               # This file
├── LICENSE
└── README.md
```

## Agent Skills Specification

Skills follow the [Agent Skills spec](https://agentskills.io/specification.md).

### Required Frontmatter

```yaml
---
name: logo-design
description: What this skill does and when to use it.
metadata:
  version: 2.0.0
---
```

### Frontmatter Field Constraints

| Field         | Required | Constraints                                                      |
|---------------|----------|------------------------------------------------------------------|
| `name`        | Yes      | 1-64 chars, lowercase `a-z`, numbers, hyphens. Must match dir.   |
| `description` | Yes      | 1-1024 chars. Describe what it does and when to use it.          |
| `license`     | No       | License name (default: MIT)                                      |
| `metadata`    | No       | Key-value pairs (author, version, etc.)                          |

## Git Workflow

### Commit Messages

- `feat: description` — new features
- `fix: description` — bug fixes
- `docs: description` — documentation changes
