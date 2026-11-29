---
name: code-review-skill
description: Review code changes for correctness, security, architecture, performance, accessibility, and maintainability. Use before accepting a feature, refactor, phase, or pull request.
---
# Code Review

## Review method
1. Read the task/specification and identify acceptance criteria.
2. Inspect the full diff and surrounding code, not only changed lines.
3. Trace affected user flows, data paths, permissions, and failure states.
4. Run relevant tests or clearly state why they could not run.
5. Report findings by severity with file and line references.

## Review checklist
- Type safety and input validation.
- Correct error handling and useful user feedback.
- Authentication, authorization, and ownership checks.
- Database query correctness, integrity, and migration safety.
- Upload validation and private-file handling.
- Performance, bundle size, and unnecessary rendering.
- Accessibility, keyboard behavior, and responsive layouts.
- Dead code, duplicate logic, hardcoded business content, and maintainability.
- Test coverage and documentation.

## Blocking findings
Do not approve changes with data exposure, missing authorization, destructive data changes without a safe plan, broken core functionality, false success states, unsafe uploads, fake features, dead buttons, severe performance regressions, or major accessibility failures.

## Output
Separate blockers, important issues, and suggestions. Include evidence and a practical fix. Do not invent findings or claim tests passed without execution.