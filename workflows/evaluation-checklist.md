# Evaluation Checklist

Use this checklist before calling an AI-agent skill production-ready.

## Trigger Fit

- The skill activates on the intended task.
- The skill does not activate on unrelated tasks.
- The description is specific enough without naming one narrow prompt.

## Tool Use

- The workflow chooses structured parsers before brittle string handling.
- Browser, rendering, OCR, or API tools are used only when they add evidence.
- Commands are scoped and reproducible.

## Output Contract

- The output format is explicit.
- Ambiguity is represented with review flags or notes.
- The agent does not hide uncertainty.

## Edge Cases

- missing or partial input
- noisy OCR or malformed source data
- conflicting user instructions
- unavailable tool or dependency
- privacy-sensitive data
- large files or long-running tasks

## Verification

- The result is checked against acceptance criteria.
- The workflow leaves enough evidence for review.
- Failures produce useful next steps, not generic apologies.

