# Operating Model

This framework follows a simple operating model inspired by Simon Willison's guidance for agentic engineering.

## Principles

### Keep the root context clean

Use specialist agents and skills to avoid overloading the main conversation with search noise, broad plans, or verbose review output.

### Prefer small, testable changes

Agents make it cheap to produce code and documentation. That only helps if each change stays easy to review and easy to discard.

### Separate roles on purpose

Discovery, planning, editing, and review should not all be mixed into one prompt when the task benefits from narrower roles.

### Review before sharing

Never treat agent output as ready by default. A human should validate behavior, review the diff, and confirm the framing of the change before it is shared with collaborators.

### Build a reusable hoard

Every successful prompt, checklist, and pattern should be captured so future tasks can recombine proven examples instead of starting from scratch.

### Improve the framework with use

The framework should get better after each real task. If something works repeatedly, encode it in a prompt, skill, instruction, or checklist.

## Standard Loop

1. Clarify the task and define success criteria.
2. Explore the relevant context with read-only tools.
3. Produce a small plan before editing.
4. Make the smallest change that solves the problem.
5. Validate with tests, manual checks, or both.
6. Review the change for bugs, regressions, and scope drift.
7. Capture reusable learnings.

## When To Use Subagents

Use subagents when a task benefits from fresh context or from hiding verbose investigation output from the main working thread.

Good fits:
- repo exploration
- broad search across multiple files
- focused review of a change
- long validation output that should be summarized

Poor fits:
- trivial edits in one file
- tasks where the parent agent already has enough context
- roles that do not have a clear boundary

## Quality Bar

The framework should bias toward:
- changes that are easy to reason about
- explicit constraints and assumptions
- evidence-backed review readiness
- prompts and skills that do one thing well

The framework should avoid:
- vague instructions with weak discovery keywords
- agents with too many tools
- giant prompts that try to plan, edit, test, and review at once
- unreviewed output pushed onto collaborators