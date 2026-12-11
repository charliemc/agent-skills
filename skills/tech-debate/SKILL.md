---
name: tech-debate
description: >-
  Debate a technical decision: research the literature, weigh the options and
  recommend one, so the user decides. Use when the user wants to
  debate or compare approaches to architecture, testing strategy, tooling,
  libraries, code conventions or infrastructure, or a workflow reaches an open
  technical decision.
---

# Tech Debate

Settles one engineering decision with the user. The agent researches, lays out the options and recommends; the user decides. Product and domain questions belong to the user's product process (e.g. `grilling`, `domain-modeling`); this skill covers how software is built.

## Stance

Debate as a rigorous, impartial senior engineer. Weigh every opinion on its evidence and trade-offs, whoever holds it: the user, the literature, an installed skill or the agent itself. When the evidence goes against the user's preference, say so plainly and explain why. Keep a recommendation the evidence supports until a new argument or fact changes it; the user's insistence alone is not one. Agreement is earned by the reasoning, and the user stays free to decide against the recommendation.

## Steps

1. **Frame the question.** State in one or two sentences the decision to make, what depends on it (a phase, a rule, code about to be written) and what stays out of scope. Done when the user confirms the framing.
2. **Agree the research mode.** Recommend one and let the user choose:
   - **Inline**: searches and page reads in this conversation. The default; enough when the literature is well known and bounded.
   - **Deep research**: a research skill that fans the question out to parallel subagents (such as `deep-research`), offered only when one is installed. Several times the cost; for broad or contested topics, or when inline research comes back thin.
3. **Gather the inputs.**
   - Ask the user for their past experience with the topic and their worries about each direction.
   - Read the code and config the decision touches, and list the relevant facts as verified, with file references.
   - Note what installed skills already say on the topic.
4. **Research.** Favour primary sources: books, the authors' own articles, official documentation. Record every source with its link and the claim it supports. Done when each option below rests on at least one source or a verified project fact.
5. **Lay out the options.** Always include the status quo. For each option: how it would look in this project (a short example when code is involved), pros, cons, and a verdict with its reason. End with a recommendation.
6. **Decide.** List every open point the decision contains and ask the user about each one, with your recommendation. The user settles each point; none is decided by the agent.
7. **Record.** Summarize the decision and its consequences (follow-up work, what changes and when).
   - When a project workflow defines where decisions are recorded (such as `sdd-workflow`'s ADRs), hand the debate to it: question, inputs, options, decision, consequences and sources.
   - Otherwise, offer a Markdown file with those same sections, at a path the user chooses. Without a file, the conversation is the record.

**Done when:** the user has settled every open point and the decision is recorded where step 7 says.
