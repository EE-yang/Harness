---
name: maintain-roadmap
description: Initialize, review, or update the research index in ROADMAP.md. Use for the main question, current focus, subproblem IDs, titles and links, overall status, or dependencies.
---

# Maintain the research index

Work from the repository root. Read [AGENTS.md](../../../AGENTS.md) for
permissions and the [roadmap template](../../../templates/ROADMAP.md) for
the structure and field meanings. For a question about current state,
read `ROADMAP.md` directly.

## 1. Identify the requested change

- **Initialize** — For an authorized new `ROADMAP.md`, copy the template's
  [core structure](../../../templates/ROADMAP.md#core-structure). Leave the
  table empty until distinct subproblems are known. Preserve existing roadmaps.
- **Review** — Report inconsistencies and propose exact row or section edits.
  Leave files unchanged.
- **Update** — Apply only explicitly authorized changes to `ROADMAP.md`.
  Otherwise show the proposed text. A skill invocation alone grants no
  permission to edit files or make research decisions.

## 2. Prepare the index

Inspect Git status and staged and unstaged diffs before editing. Read the
current table and any affected problem records. Check proposed progress
against the relevant evidence. Never infer a research result, decision, or
closure from a successful run or a fully checked list of aspect steps.
Aspect IDs belong in the parent problem's index. Only subproblems receive
roadmap rows.

- Replace the main question's `TBD` only with an established question.
  Check the question against `docs/PROJECT.md` when present. Flag conflicts
  and route detailed context changes to
  [maintain-project](../maintain-project/SKILL.md). When authorized to link
  an existing project record, put `[Project context](docs/PROJECT.md)` once
  below the main question.
- Keep priorities separate from the project context.
  Add **Current focus** before **Subproblems** only for user-established
  priorities. List the relevant IDs and any explicit ordering. Never infer
  priority from an ID, row position, or `active` status.
- Give each distinct issue one row. Reuse its ID across title changes.
  For a new problem, choose an unused ID after checking the index and
  `docs/problems/`. Preserve unrelated entries and escape literal pipes
  in titles as `\|`.
- Record supported progress and direct prerequisites only. Use `—` for
  confirmed absence of dependencies and `TBD` for deliberately unresolved
  status or dependencies. Never guess to complete a row. Only subproblem
  IDs belong in dependency lists. Cite facts, constraints, and assumptions
  in the problems or aspects that use them.
- When the user requests both a row and a document, plan the row first,
  create the document with [maintain-problem](../maintain-problem/SKILL.md)
  using that ID, then link its title in the table. For an index-only request,
  link existing documents and use plain titles for undocumented problems.
- Keep technical details in the individual document. If a rename would
  leave its heading inconsistent, include the matching heading change in
  the proposal and respect the scope of the user's authorization.

## 3. Verify and report

Check the proposed index before writing. Verify unique IDs, four cells per
row, valid status values, and valid focus and dependency references.
Reject self-dependencies and cycles. Check that the optional context link
resolves to `docs/PROJECT.md`. For each linked problem, verify the path
from the repository root and match its filename, heading, and row.
Flag existing unrelated issues separately.

Withhold changes that would introduce inconsistencies. Apply only the
necessary edits and leave already correct entries untouched. Inspect Git
status and the final diff. If the index is untracked, compare its full text
before and after the edit. Report changes, supporting evidence, checks, and
any proposals awaiting approval.
