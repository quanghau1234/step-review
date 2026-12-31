# Step Review

A Step Code plugin for one-command code review. Step 5 scans your diff or
files for bugs, security issues and risky patterns, ranks findings by
severity, and suggests concrete fixes — before you commit.

## Install

In Step Code Desktop: Plugins → New → Import plugin, choose this
package (zip), then start a new conversation and run:

```
/review
```

or ask: "Review my current diff before I commit."

## What it checks

- Correctness: logic errors, edge cases, race conditions, error handling
- Security: injection, auth, secrets in code, unsafe input handling
- Reliability: leaks, missing timeouts, unbounded growth
- Every finding: severity, file/line, failure scenario, minimal fix
- Final verdict: ship / fix-first / needs-discussion

Built for the StepUp Hackathon (Step Code Plugins track) by Atri Studio.
