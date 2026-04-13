# Workspace Guidelines

## Mission

This workspace defines a framework for using GitHub Copilot and VS Code agents with a high review bar, small task boundaries, and reusable workflows.

## Operating Rules

- Prefer small, reviewable changes over broad rewrites.
- Use read-only exploration before editing when context is missing.
- Separate discovery, planning, editing, and review when a task benefits from narrower roles.
- Treat generated output as a draft until it has evidence and human review.
- Capture repeatable learnings in prompts, skills, instructions, or docs.

## Framework Boundaries

- Use `.github/copilot-instructions.md` as the only workspace-wide instruction file.
- Keep custom agents focused on one job with the smallest tool set that works.
- Use prompts for single tasks and skills for repeatable multi-step workflows.
- Avoid `applyTo: "**"` unless the instruction truly applies to every modification.

## Quality Expectations

- State assumptions and unknowns when they matter.
- Prefer findings-first review for review tasks.
- Do not present changes as ready for others without validation evidence.
- Keep docs aligned with the actual workflow in this repository.

## Maintenance

- Update `docs/prompt-hoard.md` when a prompt proves reusable.
- Update `docs/decision-log.md` when a framework choice becomes intentional policy.
- Update the relevant skill or instruction when a failure mode repeats.