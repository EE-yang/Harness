---
name: sync-research
description: Review consistency or synchronize research records after a discussion, run, code change, or shift in project premises. Use when the user asks to save progress across related aspects, problems, shared context, the software index, or the roadmap.
---

# Synchronize research records

Work from the repository root. Follow [AGENTS.md](../../../AGENTS.md) and
the relevant maintenance skills. Coordinate one set of changes across the
affected records. Keep the summary in chat.

## 1. Determine scope and permissions

- For a review, impact assessment, proposal, or unclear edit intent, leave
  files unchanged. Describe the exact proposed edits and their grounds.
- A request to synchronize progress authorizes factual documentation updates
  within the stated scope. Respect limits on files, problems, time periods,
  and evidence. A skill name alone grants no write permission.
- Edit `ROADMAP.md` only when explicitly authorized. Honor decisions already
  given. Never infer a change in priorities, scope, method, target, evaluation
  protocol, documented conclusion, or closure from progress alone. These
  decisions require explicit authorization even during a project-wide sync.
- A documentation sync alone leaves code, data, experiments, and Git history
  untouched. Inspect Git status and staged and unstaged diffs before editing.
  Preserve unrelated work, including edits in the same file.

## 2. Identify what actually changed

Compare the conversation, user decisions, and relevant diffs, logs, outputs,
and records with the current text. Separate completed actions, observed
outcomes, proposed explanations, and agreed next steps. Flag missing or
conflicting evidence. Exclude illustrative examples from live research.

Start with the named problem or change. Follow links, qualified IDs such as
`P01/A01`, shared premises, and implementation references to find actual
dependents. For a full consistency review, also look for unlinked files.
Identify what, if anything, each record needs. A local action may affect
only one file.

## 3. Coordinate the affected records

Read and apply the relevant skills below within the same authorization.
Plan linked changes together. Reuse matching entries and leave correct
records untouched.

- [maintain-problem](../maintain-problem/SKILL.md) owns problems and their
  aspects. Keep local steps, validation, evidence, and
  [implementation links](../maintain-problem/SKILL.md#link-related-implementation)
  in the relevant aspect. A completed check may have failed. Edit the
  parent only if its aspect index or problem-wide content also changes.
  Link to local evidence and keep step lists in the aspect files.
- [maintain-project](../maintain-project/SKILL.md) owns shared definitions,
  facts, constraints, and assumptions. Trace affected uses and revisit only
  the dependent steps and interpretations. Keep local observations local
  unless their wider scope is established.
- [maintain-implementation](../maintain-implementation/SKILL.md) owns the
  reusable software index and assesses interface changes. Coordinate any
  affected research links or rechecks with the problem skill. Preserve the
  versions and evidence underlying historical results.
- [maintain-roadmap](../maintain-roadmap/SKILL.md) owns the main question,
  focus, subproblem entries, status, and dependencies. For each affected
  problem, check whether its title, link, overall status, or prerequisites
  need updating in the roadmap. For a new problem, plan the ID before
  creating the document and verify the target before linking it.
  Never derive status from the number of completed steps.
  Without authorization, propose any warranted row or section edit verbatim.

If a linked change would leave an inconsistent pair, such as a renamed
problem with an out-of-scope roadmap title, propose that pair together.
Continue independent authorized updates.

## 4. Verify and report

Run the relevant skills' checks on the proposed or edited records. Verify
IDs, two-way links, anchors, evidence for actions and outcomes, and any
prerequisites recorded with the affected steps. Preserve failed
checks and prior results when work must be repeated.

Check affected records for missing or stale implementation links. Judge
duplication by the role each link explains. For example, the index can
link a test as a check of a reusable capability while an aspect explains
which equation it checks. The parent needs no matching link. Verify that
repeating the sync would add no duplicate links, rows, steps, or findings.

Inspect the final diff, Git status, and contents of new files. Summarize
the changes or proposals, the checks performed, and any evidence gaps or
decisions still needed. If nothing needs updating, say so.
