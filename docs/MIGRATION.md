# Migrate this research project to Harness

Upgrade the current research project. Read Harness directly from
<https://github.com/EE-yang/Harness/tree/main> unless I provide a local
Harness directory. Treat the source as read-only. Make changes only in
this project. Back up affected files before editing.

1. Compare both projects' instructions, README, workflow guide, templates,
   skills, and subagents. Identify the local agent's native paths, formats,
   and invocation conventions. Review the project's setup documentation
   and configuration.
2. Merge the Harness updates using those conventions. Preserve local rules,
   extensions, and permission boundaries. Adapt paths, examples, and links.
   Keep the project's environment requirements and commands for running
   code and tests. Document them in the README or link to the existing
   setup guide. Flag conflicting instructions and unsupported features.
3. Migrate the roadmap, project context, problems, aspects, and implementation
   index using the reference templates and skills. Structural edits to
   `ROADMAP.md` are authorized. Preserve IDs and link each aspect's file
   from its parent. Track actions only in the aspect's `Implementation steps`.
   Remove `Current investigation` after migrating its questions, actions,
   and evidence.
4. Follow `sync-research` to check consistency, links, and evidence. Check
   whether the local agent can load the skills and subagents. Fix issues in scope.

Preserve research content, decisions, priorities, progress, and failed checks.
Keep ambiguous material intact and flag it. Never invent results. Leave
research code, data, outputs, dependencies, and the environment unchanged.
Do not commit, push, or rewrite Git history.

Proceed autonomously. Summarize changes, path mappings, checks performed,
limitations, unresolved issues, and how to restore the backup.
