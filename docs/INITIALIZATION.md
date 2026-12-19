# Initialize a new research project with Harness

Set up a new research project. Make changes only in the current workspace.
Preserve existing files and flag conflicts. Git and native agent integrations
are optional.

Use the Harness source and revision I specify. Otherwise use the local
copy or repository and revision that supplied this guide. Only if no
source is known, use <https://github.com/EE-yang/Harness/tree/main>.
Keep the source read-only and use the same revision throughout. If the
selected source is unavailable, report the blocker without switching.

1. Copy `AGENTS.md`, `templates/`, and the Markdown skill guides
   (`.agents/skills/*/SKILL.md`). They work as plain text. Add client
   metadata and read-only reviewer definitions only when requested and
   supported. Adapt paths and links together for the target client.
2. Create `ROADMAP.md` and `docs/PROJECT.md` from their core templates.
   Link them to each other. Use the supplied question and objective,
   leaving either as `TBD` if unknown. Start with an empty subproblem table.
   Defer `docs/problems/` until the first problem document and
   `docs/IMPLEMENTATION.md` until the first reusable software entry.
3. Write a short README linking the local records. Include any supplied
   setup, run, and test instructions. If no environment is specified,
   continue without choosing one. Only copy `docs/WORKFLOW.md` and its
   figures on request. Keep teaching examples out of research records.
4. Follow `sync-research` to check consistency and local links. Link only
   to files that exist. Verify discovery of enabled integrations where
   possible. Fix issues in scope.

Do not invent findings or decisions, run experiments, change the
environment, initialize Git, commit, or push.

Summarize the source and revision used, files created, path mappings,
checks performed, and any limitations or unresolved issues.
