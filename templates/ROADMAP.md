# Research roadmap template

`ROADMAP.md` contains the project's main research question, optional
priorities, and subproblem index. The [project context](PROJECT.md)
describes shared premises. Methods, evaluation, and evidence belong to
[problem records](PROBLEM.md) and their linked [aspects](ASPECT.md).

## Core structure

The main question describes what the project seeks to establish. `TBD`
denotes an intentionally unresolved value. The table has one row per
distinct scientific or technical issue.

```markdown
# Research Roadmap

## Main research question

`TBD`

## Subproblems

| ID  | Subproblem | Status | Depends on |
| --- | ---------- | ------ | ---------- |
```

## Project context link (optional)

A link below the main question points to the detailed project record.

```markdown
[Project context](docs/PROJECT.md)
```

## Current focus (optional)

This section sits between the main question and the index. It describes
explicit priorities independently of row order, IDs, and progress.

```markdown
## Current focus

<Subproblem IDs in focus and any agreed order of priority>
```

## Subproblem rows

```markdown
| P01 | [<short title>](docs/problems/P01.md) | active  | —   |
| P02 | <short title>                         | planned | P01 |
```

- **ID** — Stable, project-wide identifier such as `P01`.
- **Subproblem** — Short title linked to an existing `docs/problems/<ID>.md`
  or plain text for a problem without a document.
- **Status** — Overall progress (`planned`, `active`, `blocked`, or `complete`),
  or `TBD` if unresolved.
- **Depends on** — Comma-separated IDs of direct prerequisite subproblems
  (`P01`, `P02`), `—` for none, or `TBD` if unresolved.
