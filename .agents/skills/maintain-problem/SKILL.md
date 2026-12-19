---
name: maintain-problem
description: Create, review, or update a research problem and its separate aspect files under docs/problems/. Use to maintain the aspect index, numbered implementation steps, validation, findings, evidence, and code links.
---

# Maintain a subproblem

Read [AGENTS.md](../../../AGENTS.md) for permissions and the
[problem template](../../../templates/PROBLEM.md) for document structure
and field meanings. Work from the repository root. For a review or proposal,
leave files unchanged and give the exact suggested edits.

## 1. Locate the problem

Match the requested ID or title to `ROADMAP.md`. Check the row, link,
filename, and heading where present. Resolve conflicts before editing.
Read the problem and only the supporting records needed for the request.

Reuse the existing or planned ID. For a new problem, follow the ID rules
in [maintain-roadmap](../maintain-roadmap/SKILL.md). If only the document
is authorized, propose the exact roadmap row or title link separately.

## 2. Keep the document proportional to the work

Inspect Git status and staged and unstaged diffs before editing. For a new
`docs/problems/<ID>.md`, create the directory if needed and copy the
[core structure](../../../templates/PROBLEM.md#core-structure). Match the ID
and title to the roadmap or planned row. Keep the return link and include
the question if known. **Question or task** alone can describe the study
while the method and evaluation remain open.

For problems and aspects, omit prompts and unused sections or fields.
Use `TBD` only for deliberately unresolved values. Keep overall status,
priorities, and dependencies between subproblems in the roadmap.

For existing documents, edit only the requested material. Preserve unrelated
text and reuse existing findings and citations on repeated requests. A
template change alone does not authorize reformatting existing documents.

### When to add problem sections

This table and the [aspect guidance](#when-to-add-aspect-sections) offer
recommendations. Sections can appear in any order as the work develops.
Add a heading when there is something to record and it helps a reader
find, understand, or reproduce the work. A sentence in an existing section
may suffice.

| Section                   | When to consider it                                                                                                |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| Question or task          | The scientific question or technical task is clear enough to state.                                                |
| Current understanding     | A summary of the findings clarifies what is known, where it applies, or what remains uncertain.                    |
| Background and motivation | A reader needs context to see why the problem matters to the main question.                                        |
| Relevant project context  | Several project premises or their roles are easier to review together.                                             |
| Problem formulation       | The problem needs explicit definitions, assumptions, units, or constraints.                                        |
| Approach                  | A method is concrete enough to explain how it addresses the problem, even during exploration.                      |
| Research aspects          | A part of the question benefits from its own explanation, calculation, or checks.                                  |
| Evaluation                | A method for evaluating the overall claim or an agreed success criterion is available.                             |
| Findings and evidence     | An observation, derivation, or result is worth preserving with its evidence, even if its implications are unclear. |
| Blocking issues           | A specific obstacle currently prevents meaningful progress.                                                        |
| Related implementation    | A stable module, public interface, or run script helps readers use the overall method.                             |

Under **Approach**, consider **Candidate approaches** when alternatives
need comparison and **Previous approaches** when a change of method needs
a record of the earlier work and the reasons for the change.

### Cite project context

Check relevant entries in `docs/PROJECT.md` against the conditions of
the problem. Cite only existing entries at the point of use or group links
under **Relevant project context**. Explain which claim, choice, or check
each entry affects.
Keep assumptions conditional. Reuse shared definitions and evidence by
reference. A result local to one study may have narrower scope than the
project as a whole.

For example, cite a fact as `[F01](../PROJECT.md#f01)` in a problem
and `[F01](../../PROJECT.md#f01)` in an aspect.
Check the destination ID, scope, and version after a move. If a premise
is missing, disputed, or newly relevant across problems, propose an edit
via [maintain-project](../maintain-project/SKILL.md). Update the shared
record only within the requested scope.

### Link related implementation

Start with the most specific record where existing code has a clear role.
**Related implementation** is optional in both problems and aspects.
Repeat an implementation link only when it serves a distinct purpose in
each record. Never copy links into a parent or the index for completeness.

- **Aspect** — Link the calculation or test and identify the equation or
  step it implements or checks. Keep agreed actions in **Implementation steps**.
- **Problem** — Link an entry point that helps readers understand or run
  the overall method, such as a shared solver or study script. Omit the
  section if it would only repeat the aspects' links.
- **Software index** — Check `docs/IMPLEMENTATION.md` first. If a capability
  merits reuse across studies and is missing, propose a row via
  [maintain-implementation](../maintain-implementation/SKILL.md).
  Update the index only when in scope.

Verify the source and link directly to stable files. Name the relevant
symbols, describe their role briefly, and leave interface details in the
code. Resolve links from the document containing them. A repository path
`libs/example.py` becomes `../../libs/example.py` in a problem
and `../../../libs/example.py` in an aspect.

For historical findings, cite the run or validation record with the
relevant code revision and configuration. Keep current code links
separate from evidence of what ran and which checks passed.

## 3. Locate or create a research aspect

Early ideas can stay in the conversation. A request to draw, zoom, or
change axes alone leaves the documents unchanged. On an authorized update,
put lasting observations and their support in **Findings and evidence**.

Use an aspect when part of the question needs its own explanation or
has an action worth tracking. Propose a separate subproblem if the work
needs its own priority or dependencies on the roadmap.

1. Check the parent's **Research aspects** table and its directory together.
   Reuse the matching file and stable local ID, even on a rename. Resolve
   ambiguous matches and conflicting destinations before editing. Qualify
   references outside the parent, e.g. `P01/A01`.
2. For a new aspect, choose an unused local ID. Create its file from the
   [aspect core](../../../templates/ASPECT.md#core-structure), e.g.
   `docs/problems/P01/A01.md` with a return link to `../P01.md`. A title
   and one question can suffice. Create the directory only when needed.
3. Keep one row in the [problem index](../../../templates/PROBLEM.md#optional-sections)
   with ID, linked title (e.g. `[Observed order](P01/A01.md)`), and brief
   objective. Escape literal pipes as `\|`. Keep the body and progress
   exclusively in the aspect file. Treat creation and indexing as a pair.
   If the requested scope excludes one side, propose the pair instead.

### When to add aspect sections

Use level-two headings for the sections that have content.

| Section                  | When to consider it                                                                                    |
| ------------------------ | ------------------------------------------------------------------------------------------------------ |
| Objective                | The target or scope needs more detail than the opening sentence provides.                              |
| Mathematical formulation | The aspect needs a local equation, derivation, or assumption beyond the shared problem definitions.    |
| Implementation steps     | At least one concrete action is known and worth tracking or reproducing.                               |
| Validation               | A known case, invariant, or reference can check the local method, even before the check runs.          |
| Findings and evidence    | A local result or derivation is worth keeping alongside the method, with its evidence and limitations. |
| Related implementation   | A specific implementation or test can be linked to this aspect's calculation.                          |

## 4. Track implementation steps

To resume work, read the relevant aspect's **Implementation steps** and
local evidence. Update that file alone for routine progress. Edit the
parent only when its index or problem-wide content changes. For an
overview, summarize the linked steps in chat.

- Record agreed actions only in the relevant aspect. Keep suggestions
  separate. Recording a plan alone does not authorize execution.
- If a step must wait for another aspect, link the prerequisite from
  the waiting step and state the condition for proceeding. Leave
  independent work in other aspects untouched.
- Put the step number after the checkbox, as in
  `- [ ] **1.** Run the reference case`. Add or revise steps as the work
  develops. When reordering steps, update the numbers and any references
  to them. Preserve completed work and unrelated plans. Keep inputs,
  conventions, and outputs with the action so the calculation remains
  reproducible.
- Match the action and conditions to a record, observed result, or explicit
  user report before marking `[x]`. A plan, a test file, or an interrupted
  attempt alone leaves the step open. Keep a partial result with its limits.
- A completed test with a failing result still completes “run the test”.
  Keep the expectation under **Validation** and the actual result and
  source under **Findings and evidence**. Record a further action only
  when known. Never infer scientific success from a checked action.
- Keep shared definitions, overall evaluation, and cross-aspect conclusions
  in the parent. Link to local evidence instead of copying lists or counts.

### Migrate existing records when requested

For a legacy inline aspect, preserve its ID, title, equations, step order,
and evidence. Reuse an existing destination after checking for conflicts.
Move the body into the aspect file, adjust heading levels, relative links,
images, and incoming anchors, then replace the parent entry with its row.
Treat old numbered procedures as instructions until execution is supported.

Distribute former **Checkpoints** by meaning. Put problem-wide criteria in
**Evaluation**, local checks in **Validation**, and actual outcomes with
their original evidence. Never mechanically copy old ticks.

In older problem notes, keep open questions with the relevant problem
or aspect. Move agreed actions and their inputs to the relevant aspect's
**Implementation steps**. Reuse matching steps and preserve any agreed
order. Retain and flag ambiguous material. Remove the old heading only
after all content and incoming links have been accounted for.

## 5. Record decisions and findings

- Explain important choices and their evidence in prose without method
  status labels. When revising older entries, preserve prior decisions
  and uncertainty.
- Keep candidates distinct from decisions. A promising result alone cannot
  authorize adopting or dropping a method. When an approved change replaces
  a method, preserve the earlier method, rationale, outcome, decision basis,
  and any conditions for revisiting it under **Previous approaches**.
- Pair each finding with its own evidence and scope. A sentence with evidence
  or a short proof can suffice. For several findings, repeat the titled
  block for each. Label the evidence source, separate observation from
  interpretation, and retain negative, conflicting, and inconclusive results.
- When in scope, update **Current understanding** and refer to the findings
  that support it. Keep it short, distinguish established results from
  tentative interpretations, and name remaining gaps. Propose changes to
  documented conclusions for approval unless explicitly authorized.

## 6. Recheck affected conditions

For confirmatory work, record the primary metrics and inclusion
rules before examining outcomes. Label analysis prompted by results as
exploratory. Never infer a threshold from observed performance.

When premises, inputs, code, methods, criteria, or evidence change, trace
which steps, checks, findings, and summaries depend on them.

- Preserve earlier results, criteria, sources, and conditions. Reassess
  applicability before using old evidence under an approved new criterion.
- When the current action must be repeated, mark it `[ ]` and explain why,
  keeping the old outcome. If the original action remains complete and a
  distinct follow-up is agreed, add a new step. Leave unaffected steps alone.
- If a needed change exceeds authorization, leave that text intact and
  report the inconsistency with a proposed correction.

## 7. Verify and report

Verify each aspect's unique local ID, three-cell row, linked filename,
matching heading, and return link. Check for orphan files, duplicate bodies,
stale references, and broken anchors. Verify step numbering, prerequisites,
and evidence for ticks and findings. Check for steps duplicated in the
parent. Inspect the final diff and Git status. Compare untracked documents
in full before and after editing. Read new files in full.

Report edits or proposals, checks performed, evidence gaps, and pending
decisions. Even a fully checked list cannot close a research question.
Propose any warranted status change as an exact roadmap edit. Apply it
through `maintain-roadmap` only with explicit authorization.
