# AI Agent Skills Portfolio

Public-safe examples of agent skills and workflow documentation.

These examples are intentionally sanitized: no client names, private repositories,
tokens, raw exports, financial records, or production credentials. The goal is to
show how I design reusable AI-agent capabilities, not to expose private systems.

## What this demonstrates

- skill structure with concise `SKILL.md` files
- trigger descriptions that help an agent decide when to use a skill
- progressive disclosure: short core instructions with optional references
- validation checklists and edge-case handling
- workflows for RAG, document processing, UI implementation, and agent QA

## Repository Structure

```text
skills/
  pdf-to-spreadsheet-review/
  agent-workflow-evaluator/
  figma-to-production-ui/
workflows/
  skill-lifecycle.md
  evaluation-checklist.md
```

## Example Use Cases

- Convert noisy PDF statements into reviewable spreadsheet outputs.
- Evaluate agent skills against realistic prompts, traces, and edge cases.
- Translate Figma nodes into production UI while preserving project conventions.

## Interview Notes

I can walk through:

- why each skill is scoped the way it is
- how the trigger description changes model behavior
- which details belong in `SKILL.md` versus references or scripts
- how I validate outputs and prevent prompt-only demos from drifting in production

