# Agent Skills

A curated collection of reusable AI agent skills, workflows, and engineering conventions designed to keep agentic coding structured, explicit, and deterministic across projects.

## Overview

Rather than relying on ad-hoc prompts or opaque instructions, each skill lives in its own directory with a `SKILL.md` file defining clear rules, inputs, and expected outputs. The repository starts with a Spec-Driven Development (`sdd-workflow`) skill and grows organically as new patterns and automations prove useful in real projects.

## Repository Structure

```text
agent-skills/
├── README.md
└── skills/
    ├── sdd-workflow/
    │   └── SKILL.md
    ├── pr/
    │   ├── SKILL.md
    │   └── references/
    └── tech-debate/
        └── SKILL.md
```

## Available Skills

| Skill | Source | Description |
| :--- | :--- | :--- |
| `sdd-workflow` | `charliemc/agent-skills` | Two-tier Spec-Driven Development workflow separating constitutional project docs (`mission.md`, `tech-stack.md`, `roadmap.md`) from iterative feature phases (`spec.md`, implementation, and validation). |
| `pr` | `charliemc/agent-skills` | Pull request lifecycle on GitHub through four subcommands: `open`, `address` (apply and answer review comments), `watch` (react to review, CI and merge events) and `merge` (squash with a commit-list body, once the user approves). Used by `sdd-workflow` (Delivery). |
| `tech-debate` | `charliemc/agent-skills` | Structured debate on a technical decision: agree the research mode (inline or `deep-research`), gather inputs, research primary sources, weigh the options with pros and cons, and let the user decide. Records the outcome where the project's workflow says, or in an optional Markdown file. |

## Third-party Skills Used

Skills from other authors that the skills in this repository call. They are not stored here; install them from their source.

| Skill | Source | Used by |
| :--- | :--- | :--- |
| `grilling` | `mattpocock/skills` | `sdd-workflow` (Constitution, Specification) |
| `tdd` | `mattpocock/skills` | `sdd-workflow` (Implementation) |
| `code-review` | `mattpocock/skills` | `sdd-workflow` (Validation) |
| `codebase-design` | `mattpocock/skills` | `tdd` |
| `deep-research` | Anthropic, built into Claude (`anthropic-skills`) | `tech-debate` (optional research mode, when installed) |

## Installation

Install all skills globally using `npx skills`:

```bash
npx skills add charliemc/agent-skills -g
```

Or install a specific skill:

```bash
npx skills add charliemc/agent-skills --skill sdd-workflow -g
```

Install the third-party skills they use:

```bash
npx skills add mattpocock/skills --skill grilling tdd code-review codebase-design -g
```

Without `-a`, the CLI installs for the agents it detects, or the ones you picked last time. Pass `-a` to choose them: one or more separated by spaces (`-a claude-code antigravity`), or `-a '*'` for every supported agent.

## Conventions

* **English-first artifacts:** Specifications, documentation, code, comments, and commits are written in English for consistency and clarity.
* **Explicit over implicit:** Skills favor clear boundaries, testable criteria, and predictable execution over hidden magic.