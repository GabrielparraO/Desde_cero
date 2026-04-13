---
description: "Check whether a change is ready for human review. Use for self-review, readiness review, and evidence gathering before opening a PR."
agent: "change-reviewer"
model: "GPT-5 (copilot)"
---
Review this change for review readiness.

Focus on:
- bugs and behavioral regressions
- missing tests or manual validation
- unverified assumptions
- whether the scope is small enough for efficient review

Return findings first, then validation gaps, then a short readiness verdict.