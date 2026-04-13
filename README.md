# VS Code Agent Framework

This repository contains a workspace-scoped framework for GitHub Copilot and VS Code agents.

The goal is to make agent-assisted work more reliable by default:
- keep tasks small and reviewable
- separate discovery, planning, and review into distinct roles
- capture reusable prompts and workflows
- require human validation before sharing changes
- improve the framework after each real task

## What Is Included

- `.github/copilot-instructions.md`: workspace-wide operating rules
- `.github/agents/`: specialist custom agents
- `.github/skills/`: reusable multi-step workflows
- `.github/prompts/`: lightweight entry points for common requests
- `.github/instructions/`: authoring guidance for future framework changes
- `docs/`: operating model, catalog, prompt library, review checklist, and decisions

## Initial Agent Set

- `repo-explorer`: read-only discovery and evidence gathering
- `task-planner`: scope, constraints, and execution plan
- `change-reviewer`: bug, regression, and readiness review

## Initial Skill Set

- `task-intake`: turn vague asks into a concrete task definition
- `change-validation`: collect evidence before handing work to review
- `compound-retro`: convert lessons learned into framework improvements

## Working Model

1. Start with a small request or reduce it into a small request.
2. Use discovery and planning before editing.
3. Keep changes small enough to review quickly.
4. Record test evidence and manual validation.
5. Capture reusable prompts, patterns, and mistakes.

## Recommended Rollout

1. Use the default agent plus the specialist agents in this repo for real tasks.
2. Run at least three dry runs across research, planning, and review.
3. Update `docs/prompt-hoard.md` and `docs/decision-log.md` after each meaningful improvement.

## Non-Goals

- No runtime multi-agent application in this first version
- No MCP integration until the base workflow proves useful
- No generic Swiss-army custom agent that duplicates the default agent

## Next Expansion Points

- add MCP-backed agents once stable workflows emerge
- add richer review automation if the team needs stricter gates
- promote reusable pieces to user-profile customizations later if needed