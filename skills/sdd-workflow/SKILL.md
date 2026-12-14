---
name: sdd-workflow
description: >-
  Spec-Driven Development (SDD) workflow for agent-agnostic repositories. Use when
  bootstrapping or updating docs/constitution/ (mission.md, tech-stack.md,
  roadmap.md), planning a Feature Phase spec (docs/features/fp-XX-*/spec.md),
  implementing a vertical slice via TDD, validating and delivering it through a
  pull request, or replanning between phases.
---

# SDD Workflow

Lightweight, iterative Spec-Driven Development workflow built on human–agent co-creation. The human directs product scope, priorities, and decisions; the agent interviews to surface gaps, maintains all project documents, implements vertical slices, and keeps repository truth current.

## Core Rules

- **Agent-agnostic governance:** Keep all project governance, specs, and planning in plain Markdown under `docs/` so any agent or human can continue work seamlessly across tools.
- **English artifacts:** Write **every persistent repository artifact** (`mission.md`, `tech-stack.md`, `roadmap.md`, `spec.md`, source code, tests, code comments, commit messages and pull requests) strictly in **English**. Converse with the user in their preferred language.
- **Agreements in their natural home:** Record every agreed decision directly in its matching document (`mission.md` for product/domain, `tech-stack.md` for engineering/ADRs, `roadmap.md` for scope/priority, `spec.md` for feature behavior) so future phases inherit the full context. Technical decisions follow [Technical Decisions](#technical-decisions).
- **Vertical incremental delivery:** Analyze scope as **Functional Blocks**, then implement one small **Feature Phase** (`fp-XX-<name>`) at a time—a single user story or *tracer bullet* vertical slice from spec to validated code.
- **Ask, never assume:** The user makes every design decision. Before writing a spec or code, list each decision not explicitly agreed (however small: a database constraint, an error format, a CLI flag), briefly explain any unfamiliar concept, give a recommendation, and ask. Never settle a detail alone and report it afterwards.
- **Surface structural choices:** When planning, name each non-obvious structural choice (a new layer, abstraction, dependency or split), explain why it is or is not needed, and recommend the simplest option that still holds up, using the `codebase-design` vocabulary when that skill is installed (deletion test, depth, seams).
- **Only what is needed now:** Each Feature Phase adds only what its own behavior uses. Anything meant for a later phase goes into that phase's spec, not into the code ahead of time. Temporary tooling stays minimal.
- **Stop between steps:** After a step the user must review (a spec, a phase, a merge), report the result and stop. Start the next step only when the user says so.

## Repository Structure

```text
<project-root>/
├── docs/
│   ├── constitution/
│   │   ├── mission.md        # WHY: vision, problem, audience, MVP scope, domain agreements
│   │   ├── tech-stack.md     # HOW: this project's technical decisions, ADRs, constraints
│   │   └── roadmap.md        # WHAT & WHEN: Functional Blocks -> dependency-ordered Feature Phases
│   ├── adr/
│   │   └── NNNN-<slug>.md    # Full ADR for a major technical decision, indexed in tech-stack.md
│   └── features/
│       ├── fp-XX-<name>/
│       │   └── spec.md       # Feature Phase plan, flows, edge cases, acceptance criteria
│       └── fp-YY-<name>/     # Feature Phase split into sub-phases
│           ├── overview.md   # Phase objective, sub-phase breakdown, phase-wide out-of-scope
│           └── fp-YYa-<name>/
│               └── spec.md   # Sub-phase plan, flows, edge cases, acceptance criteria
└── ...                       # Project code; its layout is a technical decision, outside this workflow
```

| Document | Formalizes | Captures |
| :--- | :--- | :--- |
| `docs/constitution/mission.md` | **WHY** — vision, problem, target audience, explicit MVP in/out boundaries | Product agreements, business rules, ubiquitous domain language |
| `docs/constitution/tech-stack.md` | **HOW** — this project's stack, architecture, code style and testing strategy. Only project-specific technical decisions: process (branches, pull requests, commits) is defined by this workflow and not repeated here | Engineering decisions, the ADR index, pending technical decisions and known technical constraints |
| `docs/adr/NNNN-<slug>.md` | **WHY THIS WAY** — one major technical decision in full | Context, options weighed, consequences and sources behind a decision whose rules live in `tech-stack.md` |
| `docs/constitution/roadmap.md` | **WHAT & WHEN** — Functional Blocks decomposed into dependency-ordered Feature Phases (`fp-01-...`) | Prioritization, scope cuts, phase ordering, current status |
| `docs/features/fp-XX-<name>/spec.md` | **SLICE** — concrete behavior for one Feature Phase (or one sub-phase, at `fp-XX-<name>/fp-XXa-<name>/spec.md`) | User flows, edge cases, testable acceptance criteria |
| `docs/features/fp-XX-<name>/overview.md` | **PHASE MAP** — only for a phase split into sub-phases | Phase objective, ordered sub-phases with links, out-of-scope items shared by all sub-phases |

## Technical Decisions

An open technical decision is settled with the user through the `tech-debate` skill, at any stage. This section is where its outcome goes.

- **Pending decisions** stay in the `tech-stack.md` section they will change, marked `**Pending decision — <topic>:**` with one line on what is open. The marker is the backlog: search for it to list what is pending. Closing the debate replaces the marker with the agreed rule.
- **Two ADR tiers.** When the debate closes, agree the tier with the user:
  - **Full ADR** for a major engineering decision (one weighed against several options with real trade-offs, backed by research, shaping many phases): `docs/adr/NNNN-<slug>.md` with status, context, decision, considered options with pros and cons, consequences and sources. Its index row links to the file.
  - **Brief ADR**: the index row alone, for smaller decisions, including a rejected change (status *Rejected*), so the debate is not reopened unknowingly.
- **ADR index:** the ADR table in `tech-stack.md` holds one row per ADR of either tier, numbered in one sequence (`ADR-012` ↔ `docs/adr/0012-<slug>.md`).
- **Rules stay in `tech-stack.md`.** The operational rules a decision sets go in their `tech-stack.md` section, which links to the full ADR; the ADR explains why.
- **Delivery:** a decision taken inside a Feature Phase ships in that phase's pull request; one taken outside a phase ships in its own `docs/<name>` pull request.

## Selecting the Stage

Inspect `docs/constitution/` and `docs/features/` before acting:

1. **Constitution missing or incomplete** → run **Stage 0: Constitution**.
2. **Constitution ready, working on a Feature Phase (`fp-XX`)** → enter **Stage 1: Feature Phase** at the active step (`Specification` → `Implementation` → `Validation` → `Delivery`).
3. **Feature Phase merged, preparing the next phase** → run **Stage 2: Replanning**.

## Stage 0: Constitution

**Goal:** Establish baseline `docs/constitution/` context before feature work begins.

1. Read any existing repository docs and code first.
2. Interview the user with the `grilling` skill across three areas, challenging assumptions and surfacing gaps:
   - **Product (`mission.md`):** vision, problem, target audience, MVP boundaries, domain vocabulary, and business rules.
   - **Engineering (`tech-stack.md`):** tech stack, architecture patterns, code style, testing strategy, technical constraints, and ADRs, limited to what is specific to this project.
   - **Planning (`roadmap.md`):** Functional Blocks broken down into small, dependency-ordered vertical Feature Phases (`fp-01-<name>`, `fp-02-<name>`, ...).
3. Draft `mission.md`, `tech-stack.md`, and `roadmap.md` in English under `docs/constitution/` and review them with the user.

**Done when:** All three files in `docs/constitution/` exist in English, capture every agreed scope boundary and constraint, and are approved by the user.

## Stage 1: Feature Phase

Execute one `fp-XX-<name>` vertical slice through four sequential steps. A **sub-phase** (`fp-XXa-<name>`) is a Feature Phase in its own right: it runs all four steps on its own spec, branch and pull request.

**Sub-phases.** When a phase is too large for one reviewable pull request, split it into dependency-ordered vertical sub-phases, each delivering something runnable on its own (e.g. provision → login → protected route), never a horizontal layer:

- `docs/features/fp-XX-<name>/overview.md` holds the phase objective, the sub-phase table, and the out-of-scope list shared by every sub-phase. Sub-specs link to it instead of repeating it.
- `docs/features/fp-XX-<name>/fp-XXa-<name>/spec.md` holds each sub-phase spec.
- `roadmap.md` lists each sub-phase as its own row with status and dependencies.

### 1. Specification

- **Inputs:** `docs/constitution/mission.md`, `tech-stack.md`, and the target phase entry in `roadmap.md`.
- **Steps:**
  0. Create the phase branch `feat/fp-XX-<name>` from an up-to-date `main`. The spec is its first commit.
  1. Interview the user with the `grilling` skill, scoped strictly to this Feature Phase, to resolve user flows, edge cases, and acceptance boundaries.
  2. Draft `docs/features/fp-XX-<name>/spec.md` in English with concrete flows, edge cases, and testable acceptance criteria.
  3. Size the slice: if it exceeds one reviewable pull request, propose a sub-phase split to the user and, once agreed, restructure into `overview.md` plus one spec per sub-phase.
  4. Confirm the spec(s) with the user before writing code.
- **Done when:** `docs/features/fp-XX-<name>/spec.md` is written in English with unambiguous flows, edge cases, and acceptance criteria approved by the user.

### 2. Implementation

- **Inputs:** `docs/features/fp-XX-<name>/spec.md` and `docs/constitution/tech-stack.md`.
- **Steps:**
  1. Identify the technical areas the slice touches (e.g. backend, frontend) and follow each area's implementation skill when installed, plus `tech-stack.md`. The area skill defines how to build and test in that area.
  2. Build test-first in a red → green loop, one behavior per cycle, unless the spec records an agreed exception (e.g. a throwaway prototype):
     - **Red:** write one test for the next behavior and watch it fail for the expected reason. Test through the seams the spec's acceptance criteria name, and ask the user before testing at any other seam (e.g. an internal helper). Take expected values from the spec or a known literal, independent of how the code computes them.
     - **Green:** write just enough code to pass it, then start the next cycle.
     - Refactoring belongs to Validation step 1, outside the loop.
- **Done when:** Every acceptance criterion in `spec.md` is implemented end-to-end across the slice with passing tests and code that follows the project's technical conventions.

### 3. Validation

Validation scales with project maturity:

1. **Code review:** Review the implementation with the `code-review` skill, against `spec.md` and the project's technical conventions. Present every finding to the user with a recommendation, then apply each one the user accepts in its own commit (`refactor:` for a structural change), keeping the tests green.
2. **Test suite:** Run the full unit and integration test suite and verify every test passes.
3. **Local end-to-end check** *(once a minimal end-to-end flow exists)*: Boot the application/services locally and verify the complete flow end-to-end.
4. **Closing updates:** On the phase branch, update `roadmap.md` with the phase (or sub-phase) status and any priority, scope, or dependency adjustments for upcoming phases. Propagate newly discovered business rules or domain terms into `mission.md`, and new technical constraints or ADRs into `tech-stack.md`.
5. Report findings and deviations to the user.

**Done when:** All deviations are resolved, the full test suite passes (plus local e2e verification once available), the closing updates are committed, and the user agrees to open the pull request.

### 4. Delivery

Every change reaches `main` through a pull request. Each Feature Phase or sub-phase has exactly one, carrying its spec, its code and its closing updates. Changes outside a phase use a `fix/<name>` or `docs/<name>` branch and follow the same rules.

- **Commits:** the repository's commit convention; Conventional Commits (`feat:`, `fix:`, `test:`, `docs:`, `chore:`, `refactor:`).
- **Steps:**
  1. Push the branch and open the pull request with `pr open`, which also starts `pr watch` to wait for the review.
  2. The user reviews it. Address every review comment with `pr address`, which pushes and waits for CI. Repeat until the user approves.
  3. The user's approval is the request to merge: once the pull request is approved and CI is green, `pr watch` merges it with `pr merge`. `main` receives one squashed commit per pull request.
- **Done when:** The pull request is merged and the local `main` is up to date.

## Stage 2: Replanning

**Trigger:** Right after a Feature Phase pull request is merged, before starting the next `fp-XX`.

1. Review the updated `roadmap.md` with the user and agree on the next Feature Phase.
2. Stop. Start the next phase only when the user says so.

**Done when:** The next Feature Phase is agreed.

## Required Skills

The workflow calls these skills at the steps named above. If one is missing, tell the user and stop instead of improvising the step.

| Stage | Skill | Source |
| :--- | :--- | :--- |
| Constitution, Specification | `grilling` | `mattpocock/skills` |
| Validation | `code-review` | `mattpocock/skills` |
| Technical Decisions | `tech-debate` | `charliemc/agent-skills` |
| Delivery | `pr` | `charliemc/agent-skills` |

Install them globally:

```bash
npx skills add mattpocock/skills --skill grilling -g
npx skills add mattpocock/skills --skill code-review -g
npx skills add charliemc/agent-skills --skill pr -g
npx skills add charliemc/agent-skills --skill tech-debate -g
```
