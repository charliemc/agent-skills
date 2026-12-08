---
name: sdd-workflow
description: >-
  Spec-Driven Development (SDD) workflow for agent-agnostic repositories. Use when
  bootstrapping or updating docs/constitution/ (mission.md, tech-stack.md,
  roadmap.md), planning a Feature Phase spec (docs/features/fp-XX-*/spec.md),
  implementing a vertical slice via TDD, or running validation and replanning
  between phases.
---

# SDD Workflow

Lightweight, iterative Spec-Driven Development workflow built on human–agent co-creation. The human directs product scope, priorities, and decisions; the agent interviews to surface gaps, maintains all project documents, implements vertical slices, and keeps repository truth current.

## Core Rules

- **Agent-agnostic governance:** Keep all project governance, specs, and planning in plain Markdown under `docs/` so any agent or human can continue work seamlessly across tools.
- **Language split:** Converse, interview, brainstorm, and review with the user in **Spanish** (unless they explicitly switch language). Write **every persistent repository artifact**—`mission.md`, `tech-stack.md`, `roadmap.md`, `spec.md`, source code, tests, code comments, and commit messages—strictly in **English**.
- **Agreements in their natural home:** Record every agreed decision directly in its matching document (`mission.md` for product/domain, `tech-stack.md` for engineering/ADRs, `roadmap.md` for scope/priority, `spec.md` for feature behavior) so future phases inherit the full context.
- **Vertical incremental delivery:** Analyze scope as **Functional Blocks**, then implement one small **Feature Phase** (`fp-XX-<name>`) at a time—a single user story or *tracer bullet* vertical slice from spec to validated code.

## Repository Structure

```text
<project-root>/
├── docs/
│   ├── constitution/
│   │   ├── mission.md        # WHY: vision, problem, audience, MVP scope, domain agreements
│   │   ├── tech-stack.md     # HOW: stack, architecture, style, testing strategy, ADRs, constraints
│   │   └── roadmap.md        # WHAT & WHEN: Functional Blocks -> dependency-ordered Feature Phases
│   └── features/
│       ├── fp-XX-<name>/
│       │   └── spec.md       # Feature Phase plan, flows, edge cases, acceptance criteria
│       └── fp-YY-<name>/     # Feature Phase split into sub-phases
│           ├── overview.md   # Phase objective, sub-phase breakdown, phase-wide out-of-scope
│           └── fp-YYa-<name>/
│               └── spec.md   # Sub-phase plan, flows, edge cases, acceptance criteria
└── src/                      # Source code and tests
```

| Document | Formalizes | Captures |
| :--- | :--- | :--- |
| `docs/constitution/mission.md` | **WHY** — vision, problem, target audience, explicit MVP in/out boundaries | Product agreements, business rules, ubiquitous domain language |
| `docs/constitution/tech-stack.md` | **HOW** — stack, architecture patterns, code style, testing strategy, English-only artifact rule | Engineering decisions (lightweight ADRs) and known technical constraints |
| `docs/constitution/roadmap.md` | **WHAT & WHEN** — Functional Blocks decomposed into dependency-ordered Feature Phases (`fp-01-...`) | Prioritization, scope cuts, phase ordering, current status |
| `docs/features/fp-XX-<name>/spec.md` | **SLICE** — concrete behavior for one Feature Phase (or one sub-phase, at `fp-XX-<name>/fp-XXa-<name>/spec.md`) | User flows, edge cases, testable acceptance criteria |
| `docs/features/fp-XX-<name>/overview.md` | **PHASE MAP** — only for a phase split into sub-phases | Phase objective, ordered sub-phases with links, out-of-scope items shared by all sub-phases |

## Selecting the Stage

Inspect `docs/constitution/` and `docs/features/` before acting:

1. **Constitution missing or incomplete** → run **Stage 0: Constitution**.
2. **Constitution ready, working on a Feature Phase (`fp-XX`)** → enter **Stage 1: Feature Phase** at the active step (`Specification` → `Implementation` → `Validation`).
3. **Feature Phase validated, preparing the next phase** → run **Stage 2: Replanning**.

## Stage 0: Constitution

**Goal:** Establish baseline `docs/constitution/` context before feature work begins.

1. Read any existing repository docs and code first.
2. Interview the user step by step in Spanish across three areas, challenging assumptions and surfacing gaps:
   - **Product (`mission.md`):** vision, problem, target audience, MVP boundaries, domain vocabulary, and business rules.
   - **Engineering (`tech-stack.md`):** tech stack, architecture patterns, code style, testing strategy, technical constraints, ADRs, and the English-only repository rule.
   - **Planning (`roadmap.md`):** Functional Blocks broken down into small, dependency-ordered vertical Feature Phases (`fp-01-<name>`, `fp-02-<name>`, ...).
3. Draft `mission.md`, `tech-stack.md`, and `roadmap.md` in English under `docs/constitution/` and review them with the user.

**Done when:** All three files in `docs/constitution/` exist in English, capture every agreed scope boundary and constraint, and are approved by the user.

## Stage 1: Feature Phase

Execute one `fp-XX-<name>` vertical slice through three sequential steps. A **sub-phase** (`fp-XXa-<name>`) is a Feature Phase in its own right: it runs all three steps on its own spec, branch and pull request.

**Sub-phases.** When a phase is too large for one reviewable pull request, split it into dependency-ordered vertical sub-phases, each delivering something runnable on its own (e.g. provision → login → protected route), never a horizontal layer:

- `docs/features/fp-XX-<name>/overview.md` holds the phase objective, the sub-phase table, and the out-of-scope list shared by every sub-phase. Sub-specs link to it instead of repeating it.
- `docs/features/fp-XX-<name>/fp-XXa-<name>/spec.md` holds each sub-phase spec.
- `roadmap.md` lists each sub-phase as its own row with status and dependencies.

### 1. Specification

- **Inputs:** `docs/constitution/mission.md`, `tech-stack.md`, and the target phase entry in `roadmap.md`.
- **Steps:**
  1. Run a focused interview in Spanish scoped strictly to this Feature Phase to resolve user flows, edge cases, and acceptance boundaries.
  2. Draft `docs/features/fp-XX-<name>/spec.md` in English with concrete flows, edge cases, and testable acceptance criteria.
  3. Size the slice: if it exceeds one reviewable pull request, propose a sub-phase split to the user and, once agreed, restructure into `overview.md` plus one spec per sub-phase.
  4. Confirm the spec(s) with the user before writing code.
- **Done when:** `docs/features/fp-XX-<name>/spec.md` is written in English with unambiguous flows, edge cases, and acceptance criteria approved by the user.

### 2. Implementation

- **Inputs:** `docs/features/fp-XX-<name>/spec.md` and `docs/constitution/tech-stack.md`.
- **Steps:**
  1. Build the vertical slice incrementally using **Red-Green-Refactor** (TDD): write failing tests first, implement minimal passing code, then refactor.
  2. Follow the architecture, patterns, and code style in `tech-stack.md`, keeping all code, tests, comments, and commits in English.
  3. Consult the user in Spanish whenever an unforeseen design trade-off arises during implementation.
- **Done when:** Every acceptance criterion in `spec.md` is implemented end-to-end across the slice with passing tests and clean English code conforming to `tech-stack.md`.

### 3. Validation

Validation scales with project maturity:

1. **Code review:** Audit the implementation against `spec.md` and `tech-stack.md`, explicitly verifying that all code, comments, tests, and docs are in English.
2. **Test suite:** Run the full unit and integration test suite and verify every test passes.
3. **Local end-to-end check** *(once a minimal end-to-end flow exists)*: Boot the application/services locally and verify the complete flow end-to-end.
4. Report findings and deviations to the user in Spanish for phase sign-off.

**Done when:** All deviations are resolved, English-only compliance is verified, the full test suite passes (plus local e2e verification once available), and the user approves closing `fp-XX`.

## Stage 2: Replanning

**Trigger:** Immediately after a Feature Phase passes Validation and before starting the next `fp-XX`.

1. Update `docs/constitution/roadmap.md` in English with the completed phase (or sub-phase) status and any priority, scope, or dependency adjustments for upcoming phases.
2. Propagate newly discovered business rules or domain terms into `docs/constitution/mission.md`, and new technical constraints or ADRs into `docs/constitution/tech-stack.md` (in English).
3. Review the updated roadmap with the user in Spanish and confirm the next Feature Phase.

**Done when:** `roadmap.md` and any affected constitutional docs reflect current reality in English and the next Feature Phase is agreed.

## Companion Skills (Optional)

When installed in the environment, pair this workflow with specialized skills per artifact or stage:

| Stage / Artifact | Companion Skills |
| :--- | :--- |
| `mission.md` | `grill-me` |
| `tech-stack.md` | `grill-with-docs`, `domain-modeling` |
| `roadmap.md` | `to-tickets` *(adapted to Markdown)* |
| `spec.md` | `grill-me`, `to-spec`, `prototype` *(UI exploration)* |
| Implementation | `implement-spec`, `tdd`, `codebase-design` |
| Validation & Replanning | `code-review`, `handoff` *(across sessions/agents)* |
