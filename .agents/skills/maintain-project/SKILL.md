---
name: maintain-project
description: Create, review, or update shared research context in docs/PROJECT.md. Use for project objectives, system descriptions, shared definitions, facts, constraints, assumptions, and tracing the impact of changed premises on problems and aspects.
---

# Maintain project context

Read [AGENTS.md](../../../AGENTS.md) for permissions and the
[project template](../../../templates/PROJECT.md) for structure and meanings.
Work from the repository root.

## 1. Establish the scope

- Read the main question in `ROADMAP.md`, the existing `docs/PROJECT.md` if
  present, and the sources relevant to the request. Identify which premises
  apply to the project and which belong to a single problem or aspect.
- For a review, proposal, or impact assessment alone, leave files unchanged.
  Report findings and exact suggested edits. For an update, inspect Git
  status and staged and unstaged diffs first. Preserve unrelated work.
- To initialize a missing record, use the template's
  [core structure](../../../templates/PROJECT.md#core-structure). Keep the
  objective unresolved until known. Expand on the roadmap question without
  redefining it. Flag discrepancies for resolution.
- Edit only the requested material. Changing scope, adopting or dropping
  methods, changing priorities, redefining a target or evaluation protocol,
  and revising conclusions require explicit authorization.
  Propose any needed index change separately through
  [maintain-roadmap](../maintain-roadmap/SKILL.md).

## 2. Choose the relevant sections

Add only material that helps interpret the project or is shared across
problems. A short statement can suffice. Omit prompts and unused fields.
Use `TBD` only for deliberately unresolved values.

| Section                         | When to consider it                                                    |
| ------------------------------- | ---------------------------------------------------------------------- |
| Research objective              | The main question needs a more precise target or explanation.          |
| Background and motivation       | Readers need context to understand the research gap.                   |
| Scope and boundaries            | Inclusions or exclusions affect how the results can be used.           |
| System description              | Components, interfaces, or operating conditions affect the study.      |
| Mathematical formulation        | Multiple analyses rely on the same definitions, units, or model.       |
| Established facts and results   | A supported result serves as a premise for other work.                 |
| Constraints                     | A binding requirement or physical limit restricts feasible solutions.  |
| Assumptions                     | An analysis depends on a premise whose validity remains open.          |
| Evaluation and success criteria | An evaluation method or agreed criterion applies to the whole project. |
| References                      | Several records rely on the same source or supporting note.            |

## 3. Record the basis of each premise

- **Fact (F)** — Cite evidence and state the conditions under which it
  supports the claim. Identify measured, derived, simulated, or synthetic
  results. Include applicable dataset, configuration, version, units, and
  uncertainty where known. Flag missing support and leave unsubstantiated
  claims out of the established facts.
- **Constraint (C)** — Cite the authority or derivation and the conditions
  under which the requirement binds. A measured baseline alone cannot
  establish a limit or a success criterion.
- **Assumption (H)** — State what is being assumed, why, and where it
  might fail. Preserve contrary evidence. Repeated use alone cannot turn
  an assumption into a fact.

Start with prose. Check for an existing entry before adding one. When an
entry needs a stable reference, reuse its ID or choose an unused ID with
the appropriate prefix. Keep the ID alone as a heading, e.g. `### H01`.
Keep IDs stable across wording changes and never recycle them. For a
different claim or category, link a new entry to the earlier one and
preserve the old anchor, evidence, and scope.

Keep detailed derivations and experiment records at their source. When
detail obscures the project overview, link to a separate note and keep the
premise, scope, and source link in `docs/PROJECT.md`.

## 4. Trace the impact of a change

1. Compare the old and proposed statements, sources, versions, and scope.
   Separate new evidence from any decision to revise the premise. Preserve
   earlier results under their original conditions, including conflicts.
2. Search `docs/` for the affected IDs, anchors, terms, and symbols. Inspect
   actual uses in problems, their aspect files, and linked notes.
   Exclude illustrative examples from the list of research dependencies.
   Follow dependent findings and checks even when they cite only an
   intermediate result. Report gaps if coverage is uncertain.
3. For each affected record, give its path or ID, the dependent equation,
   step, validation, or conclusion, why it may change, and the smallest useful
   recheck. Distinguish unaffected results from those needing review.
4. Apply the [problem skill's recheck guidance](../maintain-problem/SKILL.md#6-recheck-affected-conditions)
   even in a review. A derivation can remain valid under its assumptions
   while the assumptions fail for the observed system. Performing a check
   and meeting its criterion are separate claims.
5. Apply only authorized downstream edits. Otherwise propose corrections.
   A change of premise alone does not authorize rerunning experiments,
   dropping methods, revising conclusions, or changing the roadmap.

## 5. Verify and report

Check that the objective agrees with the main question, each cited ID
resolves to one entry of the intended kind, and relative links and sources
resolve from the citing document. Check for duplicate or dangling references
after moves. Inspect the final diff and Git status, including the full text
of untracked documents. Report changes, checks, remaining evidence gaps,
and decisions requiring review.
