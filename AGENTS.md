AGENTS.md
This repository provides a reusable workflow for scientific research.
Prioritize scientific, mathematical, numerical, and experimental correctness,
then clarity, mathematical transparency, reproducibility, and ease of experimentation.
Scope and research decisions
- Choose implementation details and run diagnostics within the authorized scope.
  Distinguish equivalent formulations from approximations. Explain any change
  in assumptions, normalization, or numerical behavior.
- Propose alternatives freely. Obtain explicit user authorization before changing
  research scope or priorities, adopting or dropping a research approach, redefining
  the target quantity or evaluation protocol, changing documented conclusions,
  or closing an open research question.
- Distinguish assumptions, observations, and interpretations. Label measured,
  simulated, synthetic, and mock results. Never invent missing results.
- For confirmatory work, record primary metrics and inclusion rules before examining
  outcomes. Label analyses prompted by the results as exploratory. Preserve negative
  and contradictory findings.
Environment and files
- Run Git and ordinary file inspection directly. For code, tests, and other
  environment-dependent commands, use the environment and commands specified
  in the project's README.md or the setup guide it links to.
- If no environment is specified, check the project configuration and available
  environments. Ask for clarification if the choice remains unclear and could
  affect correctness.
- If a required environment or dependency is unavailable, report blocked
  checks and continue independent work without switching environments.
- Use existing dependencies. Do not create, replace, or modify environments or
  install, upgrade, or remove dependencies without an explicit user request.
- Treat everything under data/ and all original or reference datasets as read-only
  unless the user explicitly authorizes changes.
- Use libs/ for reusable scientific code and scripts/ for entry points.
  Write or update task outputs in results/. Preserve prior evidence and baselines.
  Avoid machine-specific absolute paths and undocumented external state.
Implementation and validation
- Before adding functionality, consult docs/IMPLEMENTATION.md when available
  and inspect relevant source code, including unlisted implementations.
  Check the scientific assumptions before reusing or extending an interface.
- Prefer simple functions and data structures. Use classes when persistent state
  warrants them. Keep variants easy to add without speculative abstractions.
- Keep reusable interfaces focused and independent of experiment-specific
  settings where practical. Use concise docstrings for public interfaces
  to explain purpose, input and output meanings, assumptions, and limits.
  Keep interface details close to the code so other records can link to them.
- Keep equations recognizable in code. Make units, shapes, parameter bounds,
  representations, and numerical conventions explicit where ambiguous.
- When changing an interface, check callers, tests, and research records
  for effects on compatibility and numerical behavior. Preserve compatibility
  where practical and explain any changes, including shifts in meaning
  that leave the signature unchanged.
- Explain scientific intent, assumptions, and non-obvious numerical choices in
  comments. Avoid unrelated refactoring, formatting, and renaming.
- Keep experimental parameters easy to find. Set explicit seeds where randomness
  affects reproducibility. For results supporting a claim, record the command,
  effective parameters, input versions, code revision, relevant uncommitted changes,
  environment details, and output location with the results or experiment notes.
- Start with the smallest relevant check. Use existing validation commands when
  available. Where practical, check against an independent reference, analytical
  case, or invariant. Include relevant edge cases and justify numerical tolerances.
  Never loosen checks or replace reference values just to make a test pass.
- Report only checks actually run and their outcomes. Distinguish successful
  execution from scientific validation. State what remains unverified and why.
Documentation
- Keep README.md concise. Update it when project structure, environment,
  primary workflows, or output locations materially change. Cover purpose,
  scope, setup, reproducible commands, and links to authoritative documentation.
  Link only to Git-tracked results. Flag limitations, provisional assumptions,
  proxies, reconstructed formulas, and simulated results where relevant.
- Start with ROADMAP.md for the main question, focus, subproblem IDs, titles,
  overall status, and dependencies. Consult docs/PROJECT.md for shared
  definitions, facts, constraints, and assumptions relevant to the work.
  Follow title links to docs/problems/<ID>.md for the question, approach,
  overall evaluation, findings, and evidence. Follow the aspect index to
  docs/problems/<ID>/<aspect ID>.md to resume work. Track execution only
  in that aspect's Implementation steps and keep local results alongside them.
  A checked step records execution. Validation outcomes need separate evidence.
- Define document structure, field meanings, and where information belongs
  in templates/. Define when and how to create, update, and verify
  records in the corresponding skill.
- For the roadmap, use templates/ROADMAP.md and
  .agents/skills/maintain-roadmap/SKILL.md. For project context, use
  templates/PROJECT.md and .agents/skills/maintain-project/SKILL.md.
  For subproblems and their research aspects, use templates/PROBLEM.md and
  templates/ASPECT.md with .agents/skills/maintain-problem/SKILL.md.
- For the software index in docs/IMPLEMENTATION.md, use
  templates/IMPLEMENTATION.md and .agents/skills/maintain-implementation/SKILL.md.
- For a requested cross-document review or progress update, follow
  .agents/skills/sync-research/SKILL.md. Review without edits when requested
  or when edit intent is unclear. Synchronize only affected records within
  scope. A general sync request leaves ROADMAP.md unchanged.
- Create or edit ROADMAP.md only with explicit user authorization. Otherwise,
  propose the exact row or section change for review. A request to update
  project context or a problem alone leaves the roadmap unchanged. The decisions
  above still require explicit authorization, regardless of the file edited.
- Use docs/ for detailed methods, experiment designs, configurations, results,
  and interpretation. Update relevant notes in the same task when an approved
  decision materially changes the documented plan or experiment design.
Delegation
- Use available subagents when independent review or parallel work adds value.
  Give each a bounded question, relevant evidence, and clear write permissions.
  All agents follow these instructions.
- Request review when the user asks or when an independent check could affect
  a decision. Routine exploration and plot adjustments rarely need review.
  Use scientific-reviewer for key derivations, numerical algorithms, and tests.
  Use experiment-auditor for study design, comparability, and support for claims.
  Consider both for unexpected results or an important claim that depends
  on both the computation and the interpretation.
- Assign reviewers read-only work. They may inherit the parent session's
  permissions, so use a read-only parent for enforced filesystem restrictions.
  Provide the original definitions and relevant inputs. Where practical,
  withhold the expected answer and other reviews until each reviewer has
  assessed the evidence independently. If a requested role is unavailable,
  say so and distinguish direct checks from independent review.
- Rate findings by impact. Critical can invalidate the central computation
  or conclusion. Major can materially affect reliability or scope. Minor is
  a localized issue with little impact on the main conclusion. Distinguish
  confirmed errors, risks, unverified assumptions, and optional suggestions.
- The main agent checks the evidence, resolves discrepancies with the smallest
  useful check, and reports remaining disagreements. Review alone authorizes
  no edits or research decisions. When in scope, record lasting findings and
  evidence through the existing skills. No separate review log is required.
Git and completion
- Before editing, staging, or committing, inspect git status --short and relevant
  changes with git diff and git diff --cached. Preserve unrelated staged,
  unstaged, and untracked work, including edits within the same file.
- Stage only intended changes. Verify the exact staged diff before committing.
  Commit only on explicit request. Exclude generated results, caches, temporary
  files, logs, local environment files, and raw data unless explicitly requested.
- Do not perform destructive, history-changing, or branch-changing operations
  without an explicit request. This includes hard resets, cleaning, rebasing,
  merging, amending, and force-pushing.
- Update CHANGELOG.md only as part of an explicitly requested commit.
  Use # Changelog and one newest-first ## YYYY-MM-DD — COMMIT_SUMMARY entry
  per commit, matching the subject. Use concise bullets for included changes and
  relevant validation. Omit commit IDs. Leave earlier entries unchanged unless
  the user explicitly asks to edit them.
- After modifying files, inspect the final diff and git status --short, run
  relevant checks, and report changes, validation, limitations, and any proposed
  ROADMAP.md edits awaiting approval.
