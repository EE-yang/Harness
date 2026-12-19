# Migrate this research project to Harness

Upgrade the current research project. Make changes only in this project.
Back up affected files before editing. Git and native agent integrations
are optional.

Use the Harness source and revision I specify. Otherwise use the local
copy or repository and revision that supplied this guide. Only if no
source is known, use <https://github.com/EE-yang/Harness/tree/main>.
Keep the source read-only and use the same revision throughout. If the
selected source is unavailable, report the blocker without switching.

1. Compare local instructions, records, templates, and skills with Harness.
   Preserve local rules, permissions, directory layout, and extensions.
   Keep the project's environment requirements and commands for running
   code and tests in the README or a linked guide. Flag conflicts.
2. Merge the project instructions, templates, and Markdown skill guides.
   Keep existing integrations. Add client metadata or read-only reviewers
   only when requested and supported. Update the Harness tutorial and its
   figures if present, or copy them on request. Adapt paths and links
   together. Link only to files that exist.
3. Migrate research records with the relevant skills. Structural edits to
   `ROADMAP.md` are authorized. Preserve IDs and link each aspect's file
   from its parent. Track actions only in that aspect's `Implementation steps`.
   Preserve existing indexes. Create missing problem directories or a
   software index only when there are corresponding records to store.
4. Map legacy sections by meaning. Remove an obsolete heading only after
   verifying that its content, evidence, and incoming links have been
   preserved. Keep ambiguous material intact and flag it.
5. Use `sync-research` to check records, links, and evidence. Check enabled
   integrations where supported. Fix issues in scope.

Preserve decisions, priorities, progress, and failed checks. Never invent
results. Leave research code, data, outputs, dependencies, the environment,
and Git history unchanged. Do not initialize Git, commit, or push.

Summarize the source and revision used, changes, path mappings, checks,
limitations, unresolved issues, and how to restore the backup.
