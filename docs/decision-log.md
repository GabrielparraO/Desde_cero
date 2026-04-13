# Decision Log

## 2026-04-13 - Workspace-scoped framework

The framework lives in the workspace so it can be versioned, reviewed, and improved as a shared asset.

## 2026-04-13 - Single global instruction primitive

Use `.github/copilot-instructions.md` as the only workspace-wide instruction file. Do not mix it with `AGENTS.md` in this repository.

## 2026-04-13 - No runtime implementation in v1

The first version focuses on VS Code and Copilot customizations only. No executable multi-agent runtime is part of this repository yet.

## 2026-04-13 - Specialist agents over generalist agents

Use a small set of focused agents with minimal tools rather than a general-purpose custom agent that duplicates the default assistant.

## 2026-04-13 - Review and retrospective are mandatory concerns

The framework must support human review readiness and compound improvement from the beginning, not as a later add-on.