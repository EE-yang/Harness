---
name: maintain-implementation
description: Discover reusable research code, assess interface changes, or create, review, and update the capability index in docs/IMPLEMENTATION.md. Use to find existing implementations, link public entry points to checks, and trace effects on callers and research records.
---

# Maintain research implementations

Work from the repository root. Read [AGENTS.md](../../../AGENTS.md) for
permissions and the [implementation template](../../../templates/IMPLEMENTATION.md)
for structure and field meanings.

## 1. Identify the request

- For discovery, review, or impact assessment alone, leave files unchanged.
  Report suitable interfaces, gaps, and any exact proposed edits.
- For an update, inspect Git status and staged and unstaged diffs first.
  Preserve unrelated work. An index update alone leaves code, tests,
  research records, and the roadmap unchanged.

## 2. Discover existing implementations

Read `docs/IMPLEMENTATION.md` if present. Search the source as well,
including relevant modules, scripts, callers, tests, and documentation.
Search by scientific operation as well as symbol name. The index may
omit a usable implementation.

Compare the intended computation with how each candidate actually behaves.
Check definitions, units, shapes, ordering, defaults, normalization, and
handling of invalid inputs where relevant. Explain whether to reuse an
interface, extend it, or implement a distinct operation. Identify any
conversion or assumption needed for reuse.

## 3. Decide what merits a row

Index an existing, independently callable entry point when its scientific
purpose makes reuse across studies likely. A module with several helpers
may offer one public capability. A reusable script can qualify. Keep
private helpers, scratch calculations, and one-off plots out of the index.

Running a study-specific script repeatedly or linking it from several
aspects does not by itself justify a row. Describe its role under
[Related implementation](../maintain-problem/SKILL.md#link-related-implementation)
where it is used. When another study uses an indexed capability, reuse
the existing row and keep the study's details in its own records.

If a requested interface is missing or ambiguous, report what is missing
or which candidates conflict. Never create code or reorganize files just
to populate the table.

## 4. Maintain the index

- For a new index, use the [core structure](../../../templates/IMPLEMENTATION.md#core-structure).
  Add a category only for a real entry. Reuse existing categories.
- Match by operation and public entry point before adding a row. Update
  an existing row in place, including after a confirmed rename. Leave a
  correct row unchanged on repeated requests.
- Link the public name to a stable file or documentation path relative
  to `docs/`. Keep the purpose brief. Escape literal pipes as `\|`.
- Link actual checks or supporting records and describe their scope.
  Use `—` if none is available. A test file alone gives no pass result.
  Preserve known failures and limitations when summarizing evidence.
- For a removed interface, check callers and references before proposing
  a replacement or removing its row. Preserve historical run records.

## 5. Check interface documentation

Compare the signature, docstring, implementation, and examples with the
intended use. Flag mismatches or missing assumptions. Keep details beside
the code. Suggest a module README only when readers need guidance across
interfaces, such as call order or choosing among methods.

## 6. Assess the impact of changes

1. Compare the previous and proposed behavior, even if the name and
   signature are unchanged. A new denominator can change an error metric.
2. Trace callers, tests, index rows, problem and aspect links, and the
   steps, validations, or findings that depend on the implementation.
   Identify affected versions, actions that need repeating, and which
   earlier results remain comparable. State any gaps in coverage.
   After a move or rename, repair affected current links and symbol names
   within scope. An internal refactor needs no documentation edits if
   existing references and descriptions remain accurate.
3. Propose the smallest useful recheck. Preserve the original code revision,
   configuration, and evidence for historical runs. A current source link
   cannot identify the code that produced a past result.
4. Coordinate authorized research edits through
   [maintain-problem](../maintain-problem/SKILL.md) and shared premise
   changes through [maintain-project](../maintain-project/SKILL.md).
   Follow the research decision rules in AGENTS.md before changing a
   target, evaluation protocol, method choice, or documented conclusion.

## 7. Verify and report

Check four cells per row, unique entries, relative links, and that each
named symbol or command exists at its destination. Check that validation
links cover the intended operation. When testing is in scope, run the
smallest relevant checks under the project environment rules.

Inspect the final diff and Git status. For an untracked index compare its
full contents before and after. Report edits or proposals, checks actually
run, remaining uncertainties, and any affected records awaiting review.
