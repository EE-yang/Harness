# Scientific research workflow

Prioritize scientific, mathematical, numerical, and experimental correctness,
then clarity, mathematical transparency, reproducibility, and ease of experimentation.

## Scope and research decisions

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

## Environment and files

- Inspect files directly. For code, tests, and other environment-dependent
  commands, follow the project's README.md or the setup guide it links to.
- If no environment is specified, check the project configuration and available
  environments. Ask for clarification if the choice remains unclear and could
  affect correctness.
- If a required environment or dependency is unavailable, report blocked
  checks and continue independent work without switching environments.
- Use existing dependencies. Do not create, replace, or modify environments or
  install, upgrade, or remove dependencies without an explicit user request.
- Follow the project's layout. Where no convention exists, consider `libs/` for
  reusable code, `scripts/` for entry points, and `results/` for generated outputs.
- Treat original and reference data as read-only wherever stored unless the
  user explicitly authorizes changes. Keep derived outputs separate from
  inputs. Preserve prior evidence and baselines.

## Implementation and validation

- Before adding functionality, consult `docs/IMPLEMENTATION.md` when available
  and inspect relevant source code, including unlisted implementations.
  Check the scientific assumptions before reusing or extending an interface.
- Use simple, idiomatic designs in the project's language. Keep reusable
  interfaces independent of experiment-specific settings where practical.
  Document their purpose, inputs, outputs, assumptions, and limits using
  the project's conventions.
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
  effective parameters, input versions, code version and relevant local changes,
  environment details, and output location with the results or experiment notes.
- Cite results through stable links or versioned records. For external artifacts,
  give an identifier, version, and retrieval instructions that respect access
  restrictions. Avoid credentials, machine-specific paths, and undocumented state.
- Start with the smallest relevant check. Use existing validation commands when
  available. Where practical, check against an independent reference, analytical
  case, or invariant. Include relevant edge cases and justify numerical tolerances.
  Never loosen checks or replace reference values just to make a test pass.
- Report only checks actually run and their outcomes. Distinguish successful
  execution from scientific validation. State what remains unverified and why.

## Documentation

- Keep `README.md` concise. Update it when project structure, environment,
  primary workflows, or output locations materially change. Cover purpose,
  scope, setup, reproducible commands, and links to authoritative documentation.
  Flag limitations, provisional assumptions, proxies, reconstructed formulas,
  and simulated results where relevant.
- Start with `ROADMAP.md` for the main question, priorities, status, and
  dependencies. Consult `docs/PROJECT.md` for shared premises. Follow title
  links to `docs/problems/<ID>.md` and its aspect index to resume work in
  `docs/problems/<ID>/<aspect ID>.md`. Track actions only in the aspect's
  **Implementation steps**. A checked step records execution. Keep local
  outcomes and their evidence in the same file.
- Use `templates/` for record structure and the matching skill for maintenance.
  Follow `maintain-roadmap`, `maintain-project`, `maintain-problem` (including
  aspects), or `maintain-implementation` as appropriate. For cross-document
  reviews and updates, use `sync-research`. If native skills are unavailable,
  read the relevant guide directly at `.agents/skills/<name>/SKILL.md`.
- Create or edit `ROADMAP.md` only with explicit user authorization.
  Otherwise propose the exact row or section change for review. Permission
  to edit a file alone does not authorize research decisions.
- Keep detailed methods and experiment notes in the project's documentation.
  Update them when an approved decision materially changes the plan or design.

## Delegation

- Where supported, use subagents when independent review or parallel work adds
  value. Give each a bounded question, relevant evidence, and clear permissions.
  All agents follow these instructions.
- Request review when the user asks or an independent check could affect
  a decision. The optional `scientific-reviewer` checks derivations,
  algorithms, and tests. The `experiment-auditor` checks study design,
  comparability, and support for claims. If a reviewer is unavailable,
  say so and distinguish your own checks from independent review.
- Assign reviewers read-only work. They may inherit the parent session's
  permissions, so use a read-only parent for enforced filesystem restrictions.
  Provide the original definitions and relevant inputs. Where practical,
  withhold the expected answer and other reviews until each reviewer has
  assessed the evidence independently.
- Rate findings by impact. Critical can invalidate the central computation
  or conclusion. Major can materially affect reliability or scope. Minor is
  a localized issue with little impact on the main conclusion. Distinguish
  confirmed errors, risks, unverified assumptions, and optional suggestions.
- The main agent verifies findings, reports unresolved disagreements, and
  records lasting evidence through the relevant skills when authorized.

## Editing and completion

- Leave files unchanged for reviews, proposals, impact assessments, or
  unclear edit intent. Edit only material within scope. Preserve unrelated
  work, including changes in the same file.
- Git is optional. In a Git working tree, check `git status --short`, `git diff`,
  and `git diff --cached` before and after edits and before staging or committing.
  Outside Git or for untracked files, compare affected contents directly
  before and after editing. Read new files in full.
- Follow the project's commit and changelog conventions. Update a changelog
  only when the project requires it or the user requests it.
- Commit only on explicit request. Stage only intended changes and verify
  the staged diff. Exclude generated results, caches, temporary files, logs,
  local environment files, and raw data unless explicitly requested.
- Do not perform destructive, history-changing, or branch-changing operations
  without an explicit request. This includes hard resets, cleaning, rebasing,
  merging, amending, and force-pushing.
- Run relevant checks and report changes or proposals, validation, limitations,
  and any proposed `ROADMAP.md` edits awaiting approval.
