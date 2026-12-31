---
name: code-review
description: Review code changes or files for bugs, security issues and risky patterns, ranked by severity with concrete fix suggestions. Use when the user asks to review, audit or check code before committing.
---

# Code Review

Review the target the user names: a git diff, staged changes, a file, or a
directory. Default to the current git diff when nothing is named.

## Procedure

1. Collect the code: `git diff` (or `git diff --staged`), else read the
   named files. Note the language and framework from imports/config.
2. Check, in order:
   - Correctness: logic errors, off-by-one, null/undefined paths, race
     conditions, unhandled errors, broken edge cases.
   - Security: injection, auth bypass, secrets in code, unsafe
     deserialization, SSRF/path traversal, missing input validation.
   - Reliability: resource leaks, missing timeouts/retries, unbounded
     loops or memory growth.
   - Maintainability: dead code, duplicated logic, misleading names —
     only when it creates real risk, not style nitpicks.
3. For each finding give: severity (critical/high/medium/low), file and
   line, what is wrong, why it matters (concrete failure scenario), and a
   minimal fix (diff snippet when short).
4. Verify before reporting: re-read the surrounding code to confirm the
   finding is real in context. Drop speculative findings or mark them
   "needs verification" with what to check.
5. End with a summary table (severity counts) and a verdict:
   ship / fix-first / needs-discussion.

## Rules

- Never invent line numbers; cite only code you actually read.
- Do not edit files unless the user asks to apply fixes.
- Keep secrets out of the report: name the location, never quote the value.
