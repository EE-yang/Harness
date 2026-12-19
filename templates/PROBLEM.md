# Subproblem template

`docs/problems/<ID>.md` describes one subproblem. Its ID and title match
the [roadmap entry](ROADMAP.md#subproblem-rows). Priorities, overall status,
and dependencies between subproblems belong to the roadmap. All body
sections and fields are optional. `TBD` denotes a deliberately unresolved value.

## Core structure

```markdown
# P01 — <short title>

[Roadmap](../../ROADMAP.md)

## Question or task

<The specific scientific question or technical task>
```

## Optional sections

References to [project premises](PROJECT.md) can appear at the point of
use or together under **Relevant project context**. **Research aspects**
is an index of this problem's [aspect documents](ASPECT.md). Each row
gives a local ID, the linked title, and a brief objective. Track each
aspect's progress only under **Implementation steps** in its own file.
Keep local results and their evidence in that file.

```markdown
## Current understanding

<What the findings establish about the problem, where the conclusions
apply, and what remains tentative or unknown>

## Background and motivation

<Why this matters to the main research question>

## Relevant project context

- [F01](../PROJECT.md#f01) — <Which result this problem relies on>
- [C01](../PROJECT.md#c01) — <What the requirement limits here>
- [H01](../PROJECT.md#h01) — <Which inference depends on the assumption>

## Problem formulation

<Problem-specific definitions, quantities, units, assumptions, and constraints,
with links to applicable project definitions>

## Approach

<The overall method in prose, including trials, decisions, requirements,
and the rationale for important choices>

### Candidate approaches

<Alternatives under consideration and the questions that distinguish them>

### Previous approaches

<Earlier methods, their outcomes, reasons for changing course, and any
conditions for revisiting them>

## Research aspects

| ID  | Research aspect             | Objective         |
| --- | --------------------------- | ----------------- |
| A01 | [<short title>](P01/A01.md) | <Brief objective> |

## Evaluation

- **Method** — <how to evaluate the overall claim, including relevant assumptions,
  reference, metric, units, and scope>
- **Success criteria** — <the agreed condition for meeting the objective>

## Findings and evidence

### <Short finding title>

- **Observation** — <what was measured, derived, or observed and under what conditions>
- **Evidence** — <brief derivation, check, or link to the supporting record>
- **Interpretation** — <what follows from this evidence>
- **Limitations** — <uncertainty, exceptions, or limits on generalization>

## Blocking issues

<What prevents meaningful progress>

## Related implementation

<Links to existing modules, public interfaces, or run scripts and their
roles in the overall method. Omit this section if it would only repeat
the calculations and tests linked from individual aspects.>
```
