---
name: grill-me
description: On explicit request, discuss a research idea, model, unexpected observation, or stalled investigation. Challenge assumptions in short rounds and identify a useful next check while leaving scientific unknowns open.
---

# Explore a research question

Use this skill only when the user asks for this discussion. Follow
[AGENTS.md](../../../AGENTS.md). By default, read relevant material and
discuss it in chat. Invoking this skill alone grants no permission to edit
files, run experiments, change priorities, or adopt a method.

## 1. Start from the evidence

Use the user's language. A rough idea is enough to begin. If the user names
a problem or aspect, follow its links from `ROADMAP.md` and check the relevant
premises in `docs/PROJECT.md`. Respect any limits on sources or time periods.
An existing record or problem ID is optional.

Separate the observation and its source from the proposed explanation.
Distinguish established facts, constraints, working assumptions, and open
questions. Keep synthetic examples and exploratory results labeled. Flag
conflicting evidence, including evidence against your own interpretation.

## 2. Decide what needs an answer now

For each uncertainty that could change the next step, identify how to
resolve it.

- **Available fact** — inspect the relevant definition, code, configuration,
  data description, or existing record. Cite what you found. Ask for a
  missing source only if the user can supply it and it would matter.
- **Researcher's choice** — ask about the objective, scope, trade-off, or
  practical constraint that determines which path to explore.
- **Scientific unknown** — identify the derivation, observation, or test
  needed to distinguish explanations. Leave the answer open until there
  is evidence. A preference cannot establish a scientific result.

## 3. Ask in short rounds

Ask the question whose answer would most change what to do next. Usually
ask one question. Group a few only when they are independent. Explain why
the distinction matters and wait for the reply before asking follow-ups
that depend on it. Reconsider the next question after each answer.

Look for assumptions in the user's reasoning and your own that could change
the interpretation. When plausible alternatives exist, compare what each
predicts and what would weaken it. Recommend an option only when you can
explain the basis and limits. Accept “unknown” or a deferred decision
without pressing for a guess.

## 4. Stop at a useful next step

If the objective is already clear and further progress needs evidence,
skip the interview. Stop when the user pauses, the question is sufficiently
clear, or one feasible next check would teach more than another question.
Leave unrelated decisions for later.

Briefly state what is supported, what remains open, and the smallest useful
next step if known. Say which input it needs and how different outcomes
would affect the interpretation. Distinguish a proposed action from one
the user agreed to or a check that actually ran. When new evidence arrives,
revisit the affected assumption and resume from there.

## 5. Keep follow-up work in scope

Leave the discussion in chat unless further action is requested. Honor
explicit instructions already given. If the user wants a record, preserve
only the relevant decisions, evidence, uncertainties, or agreed next action.
For an authorized update across records, use
[sync-research](../sync-research/SKILL.md). For a focused request, use
the corresponding maintenance skill.

- [maintain-problem](../maintain-problem/SKILL.md) for a problem or aspect.
  Put agreed actions in the relevant aspect's **Implementation steps**
  and observations with their sources in **Findings and evidence**.
- [maintain-project](../maintain-project/SKILL.md) for shared premises.
- [maintain-roadmap](../maintain-roadmap/SKILL.md) for explicitly authorized
  changes to the main question, focus, or subproblem index.
- [maintain-implementation](../maintain-implementation/SKILL.md) for reusable
  code, its checks, or the impact of an interface change.
