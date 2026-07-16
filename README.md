# write-code-learning-guide

A reusable Codex Skill for creating detailed, beginner-friendly Markdown tutorials from an existing codebase.

It produces code-grounded learning guides rather than generic explanations: each guide should trace the real execution flow, identify the relevant files and lines, include compact flow diagrams, and explain code excerpts with Chinese inline comments.

## What it helps create

- Backend, frontend, and full-stack module walkthroughs
- Authentication, JWT, RBAC, API, database, WebSocket, and real-time collaboration explanations
- Beginner-oriented guides that distinguish confirmed code behavior from assumptions
- Documentation that calls out authentication, system permissions, resource permissions, transactions, and persistence where relevant

## Install

Clone this repository into your Codex skills directory. The folder containing `SKILL.md` must be named `write-code-learning-guide`.

```bash
git clone https://github.com/<your-account>/write-code-learning-guide.git \
  ~/.codex/skills/write-code-learning-guide
```

On Windows, use your Codex home directory instead, for example:

```powershell
git clone https://github.com/<your-account>/write-code-learning-guide.git `
  "$env:USERPROFILE\.codex\skills\write-code-learning-guide"
```

Restart Codex or start a new task after installation so it can discover the Skill.

## Use

Ask Codex to invoke the Skill explicitly:

```text
Use $write-code-learning-guide to document the online chat module in this repository.
```

Or describe the desired result naturally:

```text
Generate a beginner-friendly Markdown guide for this project's RBAC module.
Include real code locations, a flow diagram, and detailed Chinese code comments.
```

## Output style

The Skill instructs Codex to produce a guide with:

1. A plain-language overview
2. A compact end-to-end flow diagram
3. A key-file map
4. Small, accurate code excerpts with detailed Chinese annotations
5. Clear explanations of validation, authorization, transactions, and data flow
6. Common misconceptions and a final recap

It also requires source verification before delivery and prevents exposing secrets such as passwords, access tokens, and connection strings.

## Files

```text
.
├── SKILL.md
└── agents/
    └── openai.yaml
```

## Validation

Validate the Skill with Codex's Skill Creator helper:

```bash
python -X utf8 <codex-home>/skills/.system/skill-creator/scripts/quick_validate.py .
```
