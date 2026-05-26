# Skill Lifecycle

This is the process I use when creating reusable skills for AI agents.

## 1. Define The Trigger

The most important part of a skill is often the description. It should tell the
agent when to use the skill and when not to use it.

Good trigger descriptions mention:

- task type
- data type
- domain
- expected output
- important constraints

## 2. Keep The Core Small

`SKILL.md` should contain the essential workflow only. Large schemas, examples,
API details, or domain references should be separate files that the agent loads
only when needed.

## 3. Add Deterministic Help Where It Matters

Use scripts when the workflow needs repeatable behavior:

- file conversion
- validation
- rendering
- schema checks
- artifact generation

Use instructions when judgment and adaptation matter.

## 4. Validate On Realistic Cases

Every useful skill needs examples that include normal inputs, incomplete inputs,
edge cases, and failure paths. The goal is not to make a demo pass. The goal is
to learn where the workflow breaks.

## 5. Tighten With Evidence

When a skill fails, patch the specific failure:

- unclear trigger
- missing validation step
- wrong tool order
- missing safety boundary
- output contract too vague

Avoid adding broad warnings that make the skill longer without making behavior
more reliable.

## 6. Keep Private Data Out

Public skill examples must not include:

- client names
- raw documents
- credentials
- production URLs
- private repository links
- personal data
- confidential business rules

