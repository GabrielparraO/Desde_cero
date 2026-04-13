---
description: "Use when creating or editing .agent.md, .prompt.md, SKILL.md, or copilot customization files. Covers responsibility boundaries, discoverability, and frontmatter correctness."
applyTo:
  - ".github/agents/**/*.md"
  - ".github/prompts/**/*.md"
  - ".github/skills/**/SKILL.md"
  - ".github/copilot-instructions.md"
---
# Agent Authoring Rules

- Give each agent one clear job.
- Use the smallest tool set that supports that job.
- Make descriptions keyword-rich so discovery works reliably.
- Keep prompts focused on a single task.
- Use skills for repeatable multi-step workflows, not for one-off text generation.
- Quote YAML descriptions when they contain punctuation that could be misread.
- Keep names stable once other prompts or docs reference them.
- Avoid duplicating the default assistant with a custom general-purpose agent.