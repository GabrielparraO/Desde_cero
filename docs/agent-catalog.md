# Agent Catalog

This document describes when to use each custom agent, skill, and prompt.

## Agents

### repo-explorer

Use when you need read-only discovery, evidence gathering, or broad search with minimal noise in the parent context.

Best for:
- finding relevant files
- summarizing existing patterns
- collecting implementation evidence before planning

Not for:
- editing files
- running write-heavy workflows

### task-planner

Use when a request is underspecified or when the team needs a concrete scope, risks, and execution sequence before any edits.

Best for:
- translating vague requests into a work plan
- identifying assumptions and acceptance criteria
- proposing a minimal delivery sequence

Not for:
- editing
- broad exploratory research without a planning goal

### change-reviewer

Use when a change exists or a plan claims to be complete and you need findings-first review.

Best for:
- bug and regression review
- readiness review before PRs
- identifying missing validation

Not for:
- authoring the first implementation draft
- replacing human review

## Skills

### task-intake

Use for turning a rough ask into clear scope, constraints, unknowns, and success criteria.

### change-validation

Use for collecting evidence that a change is ready to share, including tests run, manual checks, and known risks.

### compound-retro

Use after finishing meaningful work to capture what should become part of the framework.

## Prompts

### start-task

Use to start a new task with structured context and an explicit expected outcome.

### review-ready

Use to check whether a change is actually ready for review and what evidence is still missing.

### capture-learning

Use to promote lessons learned into prompts, skills, instructions, or documentation.