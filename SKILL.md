---
name: write-code-learning-guide
description: Create detailed, beginner-friendly Markdown learning guides for real project modules. Use when the user asks to explain or document an implemented backend, frontend, full-stack, security, workflow, or data module with exact source locations, architecture flow, annotated code excerpts, and an evidence-based walkthrough.
---

# Write Code Learning Guide

Produce a repository Markdown guide that teaches how an existing module actually works. Ground every important claim in the current source rather than a generic textbook implementation.

## Workflow

### 1. Establish scope

- Identify the module, user journey, and layers in scope. Treat a named feature such as “online chat” as potentially spanning frontend, API, service, persistence, authentication, and real-time infrastructure.
- Reuse the repository’s documentation location and naming convention. If none exists, use `docs/<area>/<kebab-case-topic>-guide.md`.
- Do not modify production behavior, schemas, configuration, or tests unless the user separately asks for a code change.

### 2. Discover the actual implementation

- Read repository instructions first, including `AGENTS.md` when present.
- Search with `rg` for routes, entry components, service names, entity/table names, annotations, configuration keys, and tests. Read the smallest set of source files that proves the end-to-end path.
- Record exact file paths and line numbers for each excerpt. Preserve the distinction between confirmed implementation, configuration defaults, and external components whose code is absent.
- Never print secret values, access tokens, passwords, or production connection strings. Describe their purpose and show placeholders only.

### 3. Write for a beginner without losing accuracy

- Lead with one plain-language sentence explaining the module’s purpose.
- Add a compact text flow diagram when at least three actions or components interact.
- Add a “key file map” table early so readers can navigate the source.
- Explain concepts before showing code. Keep each code excerpt small and copied from, or faithfully derived from, the current implementation.
- Add Chinese inline comments to every meaningful line in teaching excerpts. Explain framework syntax, input/output, validation branches, security checks, transactions, and why the code is ordered that way.
- State what a method does in user language, then connect it to the code location. Prefer “the backend checks…” over unexplained framework terms.
- Use `代码位置：<repository-relative-path> 第 X–Y 行` before every important excerpt. Include a full path for the first mention of a file.

### 4. Use this guide structure by default

Adapt the sections to the module; omit only sections that do not apply.

```markdown
# <Module>: <short beginner-friendly subtitle>

> State the code boundary and whether this is documentation-only.

## 1. 先用一句话理解
## 2. 完整流程图
## 3. 关键文件地图
## 4. <data model / configuration / entry point>
## 5. <main request or event flow>
## 6. <validation, authorization, transaction, or error handling>
## 7. <frontend state / real-time / persistence when relevant>
## 8. 常见误解
## 9. 最后用人话复盘
```

For a cross-layer module, show the chain in the same order the system executes it: UI/action → request or event → controller/handler → service → mapper/database or external service → response/push → UI update.

### 5. Explain authorization at both levels

When applicable, explicitly distinguish:

- Authentication: who is the current user?
- System permission: may the user invoke this capability?
- Resource permission: may the user act on this specific document, record, group, or task?
- Client-side hiding: usability only; never the final security boundary.

### 6. Call out meaningful current behavior

- Document important implementation details that a learner could otherwise misread, including a restrictive permission, a missing filter, a fallback/demo path, a token-type distinction, or a database consistency guard.
- Use neutral, evidence-based wording: “the current implementation does X” rather than assuming intent. Do not silently propose or apply a fix in a teaching document.
- Link to other generated guides when a prerequisite is already documented.

### 7. Validate before delivery

- Verify every referenced file exists and every stated line range still contains the described logic.
- Check the new document has a title, flow, file map, annotated code, misconceptions, and recap.
- Report the document path, its scope, and that no production code changed. Do not claim runtime behavior was tested unless it was actually tested.
