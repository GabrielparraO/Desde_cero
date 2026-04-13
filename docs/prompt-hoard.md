# Prompt Hoard

This file stores prompts and prompt fragments that have proven useful more than once.

Add new entries only after they work in a real task.

## Task Framing

### Small scoped change

```
Implement the smallest change that satisfies this request.
Before editing, summarize assumptions, affected files, and how you will validate the result.
Keep the diff reviewable and avoid unrelated cleanup.
```

### Research before coding

```
Use read-only exploration first.
Find the files, current patterns, constraints, and likely change points.
Return a concise summary and only then propose the edit sequence.
```

## Review And Validation

### Findings-first review

```
Review this change for bugs, behavioral regressions, and missing validation.
List findings first, ordered by severity.
Keep summaries short and identify any assumptions explicitly.
```

### Ready for review check

```
Decide whether this change is ready for another human to review.
Require concrete evidence: tests run, manual checks, scope size, known risks, and any areas left unverified.
```

## Retrospective

### Capture reusable improvement

```
Based on this completed task, identify what should be promoted into the framework.
Prefer one of: new prompt, skill update, instruction update, checklist update, or decision log entry.
Only recommend changes that would help with future tasks.
```

## Anti-Patterns To Avoid

- asking for planning, implementation, testing, and review in one unstructured prompt
- sending agents into broad edits without success criteria
- accepting confident output without evidence
- storing prompts that have never worked in practice