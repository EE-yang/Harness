# Harness

Harness is a Markdown workflow for scientific research with an AI agent.
Start with [ROADMAP.md](ROADMAP.md) for the main question and subproblem
index. Read [the project context](docs/PROJECT.md) for the assumptions,
evidence, and requirements behind the work.

The [research workflow guide](docs/WORKFLOW.md) uses a grid refinement
example to show how to interpret plots with an agent, record findings,
track implementation steps, and keep research records in sync.

Templates define document structure, field meanings, and where information
belongs. Maintenance skills explain when and how to create, update,
and verify records. [AGENTS.md](AGENTS.md) defines permissions and research
standards.

| Scope             | Research state                                       | Template                                      | Codex skill                                                                |
| ----------------- | ---------------------------------------------------- | --------------------------------------------- | -------------------------------------------------------------------------- |
| Research index    | [ROADMAP.md](ROADMAP.md)                             | [Roadmap](templates/ROADMAP.md)               | [maintain-roadmap](.agents/skills/maintain-roadmap/SKILL.md)               |
| Project context   | [docs/PROJECT.md](docs/PROJECT.md)                   | [Project](templates/PROJECT.md)               | [maintain-project](.agents/skills/maintain-project/SKILL.md)               |
| Subproblem        | `docs/problems/<ID>.md`                              | [Problem](templates/PROBLEM.md)               | [maintain-problem](.agents/skills/maintain-problem/SKILL.md)               |
| Research aspect   | `docs/problems/<ID>/A01.md`                          | [Aspect](templates/ASPECT.md)                 | [maintain-problem](.agents/skills/maintain-problem/SKILL.md)               |
| Reusable software | [docs/IMPLEMENTATION.md](docs/IMPLEMENTATION.md)     | [Implementation](templates/IMPLEMENTATION.md) | [maintain-implementation](.agents/skills/maintain-implementation/SKILL.md) |

The roadmap records priorities, status, and dependencies between subproblems.
Updates elsewhere leave it unchanged unless explicitly requested. Problems
and aspects cite shared facts (`F01`), constraints (`C01`), and assumptions
(`H01`) from the project context.

Each aspect has a separate file linked from its parent's **Research aspects**
table. A single question can be enough to start. To resume work, follow
the aspect link and read **Implementation steps**. Track pending and
completed actions only there. A completed test can still fail.
Keep expectations under **Validation** and actual outcomes
under **Findings and evidence**. See when to add
[problem sections](.agents/skills/maintain-problem/SKILL.md#when-to-add-problem-sections)
and [aspect sections](.agents/skills/maintain-problem/SKILL.md#when-to-add-aspect-sections).

## Initializing a new research project

Open an empty folder in your coding agent and send this prompt. You can
include your research question and objective if you know them.

```text
Read and follow these instructions to initialize a new research project here.
https://raw.githubusercontent.com/EE-yang/Harness/main/docs/INITIALIZATION.md
```

The [initialization instructions](docs/INITIALIZATION.md) leave unknown
values as `TBD` in `ROADMAP.md` and `docs/PROJECT.md` for you to fill in later.

## Upgrading an existing research project

Open the root of your existing research project in your coding agent and
send this prompt.

```text
Read and follow these instructions to upgrade this project with Harness.
https://raw.githubusercontent.com/EE-yang/Harness/main/docs/MIGRATION.md
```

The [migration instructions](docs/MIGRATION.md) tell the agent to back up
affected files and preserve your research records, code, and data. Review
the changes and any issues the agent reports.

Both prompts use the [`main` branch on GitHub](https://github.com/EE-yang/Harness/tree/main).
To use a local copy instead, replace the URL with the path to the matching
file in `docs/` and include the Harness root directory in your message.

## Development environment

The Markdown workflow requires no specific runtime or additional packages.
If your project includes code, document its runtime, dependencies, setup
steps, and commands for running code and tests in the project README
or link to an existing setup guide.

## Using the workflow

Open the repository root in Codex or follow the linked templates and skills
manually.

You can use [`$grill-me`](.agents/skills/grill-me/SKILL.md) to explore an
idea before assigning a problem ID. It runs only on explicit request.

> `$grill-me` My error curve flattens as I refine the grid. Help me decide what to check next.

The agent checks available evidence, asks focused questions, and stops
once a useful next check is clear. Running experiments or saving notes
requires a request. See the [worked discussion](docs/WORKFLOW.md#discuss-next-steps-with-grill-me).

Use [`$sync-research`](.agents/skills/sync-research/SKILL.md) to review or
update related records in one request. It coordinates the maintenance
skills below and changes only affected records in scope. See the
[worked example](docs/WORKFLOW.md#update-related-records-with-sync-research).

> `$sync-research` Record the attached test result in P01/A01. Check whether it affects P01's findings or other aspects and report any proposed changes.

For focused changes, use the relevant maintenance skill directly.

1. **Start a study.** If the roadmap is missing, ask
   `$maintain-roadmap Initialize ROADMAP.md with the known research question and an empty index.`
2. **Record shared premises.**
   `$maintain-project Record the supplied system limits with their sources and scope in docs/PROJECT.md.`
3. **Register a problem.** Supply a real title and question. For example,
   `$maintain-roadmap Add the following subproblem to ROADMAP.md and use $maintain-problem to create and link its document.`
4. **Add an aspect.** Replace the example ID with the one in your table.
   `$maintain-problem Create and link an aspect in P01 to estimate the observed order of convergence.`
5. **Record progress and evidence.**
   `$maintain-problem Check off only the actions supported by this log in P01/A01. Record the failed validation with its evidence.`
6. **Trace a changed assumption.**
   `$maintain-project Review the new evidence about H01. Identify affected claims and checks without editing files.`
7. **Review the roadmap.** `$maintain-roadmap Check title links and dependencies. Propose edits only.`

Before writing code, check the software index and relevant source files.
The index starts empty. Use `$maintain-implementation` to discover or
register reusable entry points and `$maintain-problem` to explain their
role under **Related implementation** in a problem or aspect.

Keep experiment notes in `docs/` and research outputs in `results/` as needed.

## Independent review

In a trusted Codex project, ask for either reviewer by name or let the main
agent choose one when a decision warrants a second look.

- [scientific-reviewer](.codex/agents/scientific-reviewer.toml) checks
  derivations, numerical methods, implementation, and tests.
- [experiment-auditor](.codex/agents/experiment-auditor.toml) checks
  experimental design and the conclusions supported by the evidence.

Both roles give read-only feedback. Some clients inherit the parent
session's permissions. See the [review examples and read-only CLI setup](docs/WORKFLOW.md#request-an-independent-review).
