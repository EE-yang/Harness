# Exploratory research with an AI agent

Sometimes all you know is that you want to see a plot. Start there.

> Plot the error curve using the existing data. Label the axes and units.
> Show me the plot, then stop. Leave the research records unchanged and
> hold off on new experiments.

Once you see the curve, you can zoom in, run a controlled comparison, or
pursue a different question. To decide what to record, ask yourself
**what would another agent need tomorrow to pick up this work without
seeing today's conversation?**

## How Harness organizes research

You set the research direction, choose methods, and draw conclusions.
Within the scope you authorize, the agent can run calculations, plot data,
check evidence, and suggest next steps. [AGENTS.md](../AGENTS.md) sets
out the permissions and research standards.

**Templates define what goes where.** A subproblem's `Question or task`
states what you want to answer. Each aspect tracks pending and completed
actions in its own `Implementation steps` and records outcomes and their
sources in `Findings and evidence`.

**Explore an idea with [`$grill-me`](../.agents/skills/grill-me/SKILL.md).**
You can start with a rough idea before creating a record. The agent helps
you identify what the evidence already answers, what decisions are yours,
and where you need more evidence. See the
[worked discussion](#discuss-next-steps-with-grill-me).

**Maintenance skills explain when and how to update and check records.**
After reviewing a plot, for example, ask `$maintain-problem` to record
observations worth keeping and the evidence behind them. The three rounds
below show how this works.

**Update related records with [`$sync-research`](../.agents/skills/sync-research/SKILL.md).**
Describe what you did, the evidence you have, and any next steps you agreed
on. See [how to record a failed check](#update-related-records-with-sync-research).

Open the repository root in Codex and use `$` in chat to invoke a skill.
When editing by hand, use the template to place the information, then
follow the skill to check the affected records.

| Research content                                         | Project file                                | Template                                         | Maintenance skill                                                                |
| -------------------------------------------------------- | ------------------------------------------- | ------------------------------------------------ | -------------------------------------------------------------------------------- |
| Main question, focus, overall progress, and dependencies | [ROADMAP.md](../ROADMAP.md)                 | [Roadmap](../templates/ROADMAP.md)               | [`$maintain-roadmap`](../.agents/skills/maintain-roadmap/SKILL.md)               |
| Objective, system, shared definitions, and premises      | [docs/PROJECT.md](PROJECT.md)               | [Project](../templates/PROJECT.md)               | [`$maintain-project`](../.agents/skills/maintain-project/SKILL.md)               |
| Subproblem methods, evaluation, findings, and evidence   | `docs/problems/<ID>.md`                     | [Problem](../templates/PROBLEM.md)               | [`$maintain-problem`](../.agents/skills/maintain-problem/SKILL.md)               |
| Equations, steps, and validation for one aspect          | `docs/problems/<ID>/A01.md`                 | [Aspect](../templates/ASPECT.md)                 | [`$maintain-problem`](../.agents/skills/maintain-problem/SKILL.md)               |
| Reusable computations, code entry points, and checks     | [docs/IMPLEMENTATION.md](IMPLEMENTATION.md) | [Implementation](../templates/IMPLEMENTATION.md) | [`$maintain-implementation`](../.agents/skills/maintain-implementation/SKILL.md) |

To reproduce a figure, follow the evidence links in the problem document
to the experiment notes in `docs/`, the script in `scripts/`, and the
outputs in `results/`.

For a review only, say “Suggest specific edits and leave the files
unchanged.” To update the roadmap, specify which row to change. Updating
a subproblem document does not change project priorities or close a
research question.

## When to add a section

Add sections as the work develops, in whatever order helps the reader.
The maintenance skills suggest when to add sections for the
[project](../.agents/skills/maintain-project/SKILL.md#2-choose-the-relevant-sections),
a [subproblem](../.agents/skills/maintain-problem/SKILL.md#when-to-add-problem-sections),
or a [research aspect](../.agents/skills/maintain-problem/SKILL.md#when-to-add-aspect-sections).

**Would a separate heading make this work easier for the next person to
find, understand, or reproduce?** A sentence in an existing section may be
enough. Omit unused sections and reserve `TBD` for values deliberately
left open.

> `$maintain-problem` Based on our discussion, which sections would you
> add to P01 and its aspect A01? What could fit in an existing paragraph?
> Explain your reasoning and leave the files unchanged.

## Three rounds of grid refinement

Why does the error stop decreasing as the grid gets finer? Follow one
subproblem, `docs/problems/P01.md`, through three rounds in a hypothetical
project. **All values are synthetic teaching data constructed by hand.**
No solver was run. You can try the plotting prompts directly. Use a
practice copy for prompts that create or update records so the teaching
data stay out of your research.

### Round 1. Start with a question and a plot

You can register the question now or wait until it warrants ongoing work.

> `$maintain-roadmap` Register P01, “Grid refinement and error,” as active
> with no prerequisites. Use `$maintain-problem` to create and link the
> problem document. We want to know how relative L2 error changes as we
> refine the grid.

Add one row to the index. The dash (`—`) means you have confirmed there
are no prerequisites. Use `TBD` if you deliberately left the dependencies
open. The `active` status means work is underway. Record explicit priorities
under `Current focus`.

```markdown
| P01 | [Grid refinement and error](docs/problems/P01.md) | active | — |
```

For now, `Question or task` is enough. Add `Approach` once you can describe
how you intend to answer the question. Add `Background and motivation` if
readers need to know why it matters.

```markdown
# P01 — Grid refinement and error

[Roadmap](../../ROADMAP.md)

## Question or task

How does relative L2 error change as we refine the grid?
```

Divide the unit interval into N equal parts, each of width 1/N.
The first set of teaching data uses a solver tolerance of `1e-3`.

| N                 | 16    | 32    | 64     | 128   | 256   | 512   |
| ----------------- | ----- | ----- | ------ | ----- | ----- | ----- |
| Relative L2 error | 0.016 | 0.004 | 0.0012 | 0.001 | 0.001 | 0.001 |

> Plot the teaching data from Round 1 of `docs/WORKFLOW.md` on log–log
> axes, with N on the horizontal axis and relative L2 error on the vertical
> axis. Show me the plot and leave the documents unchanged.

After inspecting the full plot, ask for a closer look.

> Zoom in on N ≥ 64 and mark the original data points.

Both requests can stay in chat. The last three points have the same error.
**The plot shows a plateau. Its cause remains unknown.**

### Round 2. Separate the observation from the next step

> `$maintain-problem` Record the plateau and the full set of teaching data
> in P01. We have yet to establish the cause.

Keep the original question and add the following sections.

```markdown
## Current understanding

The error levels off on the finer grids.

## Findings and evidence

The teaching data give relative L2 errors for N = 16, 32, 64, 128, 256, 512.
- At tolerance 1e-3, the errors are 0.016, 0.004, 0.0012, 0.001, 0.001, 0.001.
```

The data set is small enough to reproduce the plot from the values beside
the finding. For larger experiments, cite the data version and link to the
run record.

Could the solver tolerance explain the plateau? Discuss a comparison in
chat. For example, keep the grids, reference solution, and error definition
fixed and tighten the tolerance to `1e-4`. When you want to track the work,
put the agreed actions in the [relevant aspect's steps](#register-two-aspects-in-p01).

### Round 3. Let new evidence guide the next check

Suppose you now have a second set of teaching data for a tolerance of `1e-4`.

| N                 | 16    | 32    | 64    | 128     | 256    | 512    |
| ----------------- | ----- | ----- | ----- | ------- | ------ | ------ |
| Relative L2 error | 0.016 | 0.004 | 0.001 | 0.00025 | 0.0001 | 0.0001 |

> Plot both data sets from `docs/WORKFLOW.md` on the same log–log axes.
> Describe the differences you can read directly from the data, then suggest
> a check that could distinguish possible causes. Wait for me to choose
> the next step.

![Log–log plot of the two teaching data sets. At N = 256 and 512, the error for tolerance 1e-4 is one tenth of the error for tolerance 1e-3.](figures/grid-error.svg)

At both N = 256 and N = 512, the second data set shows one tenth the error
of the first. The curves alone cannot tell us why the solver stopped.
Suppose you decide to inspect the logs to see whether the solver met the
residual criterion or reached its iteration limit.

> `$maintain-problem` Keep the first data set, add the evidence from this
> comparison, and update the current understanding in P01. Leave the roadmap
> unchanged.

The diff marks removals with `-` and additions with `+`. P01 retains the
first data set. The log check will go in A02 below.

```diff
 ## Current understanding

-The error levels off on the finer grids.
+In these two teaching data sets, a tighter tolerance coincides with a lower
+error plateau. The contributions of solver error and grid discretization
+error remain uncertain.

 ## Findings and evidence

 The teaching data give relative L2 errors for N = 16, 32, 64, 128, 256, 512.
 - At tolerance 1e-3, the errors are 0.016, 0.004, 0.0012, 0.001, 0.001, 0.001.
+- At tolerance 1e-4, the errors are 0.016, 0.004, 0.001, 0.00025, 0.0001, 0.0001.
+
+At N = 256 and 512, the error in the second set is one tenth that in the first.
```

The ratio belongs in `Findings and evidence` so readers can check it
against the values. `Current understanding` explains what the curves
jointly establish and which explanations remain open. If the summary
would only repeat the observation, record the finding and evidence first.
You can add a summary later.

The question, prerequisites, and overall status of P01 stayed the same
throughout. The roadmap changed only once, when you registered P01.

## Discuss next steps with grill-me

Go back to the moment you first saw the plot in Round 1. Before you decide
to compare tolerances, a short discussion can help you choose what to do next.
Type `$grill-me` followed by your idea, then answer the questions directly.
The agent starts this discussion only when you ask for it. Routine requests
to inspect a plot, write code, or update records won't trigger it.

**Researcher**

> `$grill-me` Use only the teaching data from Round 1 of `docs/WORKFLOW.md`.
> The error seems to have stopped decreasing. I'm unsure what to study next.

**Agent**

> At N = 128, 256, and 512, the table gives a relative L2 error of 0.001.
> The solver tolerance happens to have the same numerical value, but the two
> quantities mean different things. Do you want to know how fine a grid is
> good enough, or why the error plateaus? The first question calls for an
> acceptable error threshold. The second calls for a comparison that can
> distinguish possible explanations.

**Researcher**

> I want to explain the plateau, especially whether the solver tolerance
> affects it. All I have so far is this table.

**Agent**

> This data set alone can't answer that. I'd suggest tightening the tolerance
> from `1e-3` to `1e-4` while keeping the grids, reference solution, error
> definition, and other settings fixed. Compare the unrounded errors on the
> fine grids and check why the solver stopped.
>
> If the solver meets the tighter threshold and the plateau drops noticeably,
> that would support the idea that the tolerance affects the error on these
> grids. If the plateau barely changes, that explanation becomes less likely.
> If the solver hits its iteration limit first, you'll need the actual
> residuals to judge whether the comparison is valid.

You can stop here. The cause of the plateau remains open, and the next step
requires new evidence. The agent has suggested a check without running the
solver or writing any files. If your goal is already clear, the agent can
skip the questions and identify the missing evidence directly.

If you adopt the plan and want to track it right away, create A02 in your
practice copy now. Reuse that file and its index row later in the example.

> `$maintain-problem` Create A02, “Tolerance sensitivity,” under P01 and link
> it from P01. Add a pending step in A02 to tighten the tolerance from 1e-3
> to 1e-4 with other settings fixed and compare the fine-grid errors. Preserve
> the existing findings and roadmap. Don't run the experiment yet.

Once you have the teaching data from Round 3, resume the discussion.

> `$grill-me` Given the data from Rounds 1 and 3, reassess whether the solver
> tolerance affects the error plateau. Can we tell why the solver stopped?

You can also use this discussion format for model assumptions, unexpected
results, or stalled research. Cite an existing subproblem or aspect by ID,
such as `P01` or `P01/A01`. To get an independent check of a derivation or
experimental evidence, [ask a subagent for a review](#request-an-independent-review).

## Organize multiple aspects of a subproblem

After comparing the two curves, you might want to quantify how fast the
error decreases and explain why the plateau shifts. Early ideas can stay
in the conversation. Once you decide to investigate them separately, give
each aspect [its own file](../templates/ASPECT.md). A temporary adjustment
such as zooming in on part of a curve rarely needs a record.

### Register two aspects in P01

> `$maintain-problem` Add shared notation for the grids and errors to P01.
> Register and link A01, “Observed order of convergence,” and A02, “Tolerance
> sensitivity.” Reuse existing records. Start A01 with just the question.
> In A02, add a pending step to check the solver logs for both sets of fine
> grids.

Add shared definitions and an index to `docs/problems/P01.md`. Give each
aspect one row and track its progress only in the linked file.

```markdown
## Problem formulation

Divide the unit interval into $N$ equal grid intervals, so $h=1/N$.
Let $E_\tau(N)$ denote the relative L2 error at solver tolerance $\tau$.

## Research aspects

| ID  | Research aspect                             | Objective                                   |
| --- | ------------------------------------------- | ------------------------------------------- |
| A01 | [Observed order of convergence](P01/A01.md) | Estimate error decay between adjacent grids |
| A02 | [Tolerance sensitivity](P01/A02.md)         | Compare error plateaus across tolerances    |
```

A single question is enough to start `docs/problems/P01/A01.md`.

```markdown
# A01 — Observed order of convergence

[Back to P01](../P01.md)

At a fixed tolerance, how fast does the error decrease between adjacent
levels of grid refinement?
```

If you create `docs/problems/P01/A02.md` at the end of Round 3, start with
the log check. If you already recorded the tolerance comparison, keep that
step and append the log check. The teaching data support a comparison of
the curves. They provide no evidence that anyone ran the solver.

```markdown
# A02 — Tolerance sensitivity

[Back to P01](../P01.md)

How does changing the solver tolerance affect the error plateau on fine grids?

## Implementation steps

- [ ] **1.** Check the solver logs for both tolerances at N = 256 and 512.
  Record the actual residuals and stopping reasons.
```

Aspect IDs are unique within a subproblem. P02 can have its own A01.
Use `P01/A01` across documents to identify the parent. The roadmap lists
subproblems, so individual aspects need no separate rows there.

### Add the formula and steps to A01

Suppose you decide to estimate the observed order of convergence from
adjacent grids. The earlier plot uses the number of grid intervals $N$ on
the horizontal axis. Since $h=1/N$, the observed order is the **negative
of the slope** between adjacent points on that log–log plot.

> `$maintain-problem` Record the formula below and the hand calculation for
> the first set of teaching data in P01/A01. Add a pending step to test the
> implementation with a quadratic power law and shuffled inputs. This check
> has yet to run.

Append the following sections below the question in A01. You can start
with one step and add others as you learn more.

```markdown
## Mathematical formulation

Use [P01's grid definition](../P01.md#problem-formulation). Hold the solver
tolerance, reference solution, and error definition fixed. The counts of
grid intervals $N_i$ must be distinct positive integers. Pair each count
with its error and sort the pairs by increasing count. Write $E_i=E_\tau(N_i)$.
When both adjacent errors are finite and positive, the observed order of
convergence is

$$
p_i = \frac{\log(E_i/E_{i+1})}{\log(N_{i+1}/N_i)}.
$$

If an error is missing, nonfinite, or nonpositive, mark each affected
adjacent grid pair as invalid and explain why. Preserve the original pairs.

## Implementation steps

- [x] **1.** Calculate the observed orders by hand for the first and last
  grid pairs in the first set of teaching data. Record the counts and results.
- [ ] **2.** Test the implementation with a quadratic power law and shuffled
  inputs. Record the grid pairs and observed orders it returns.

## Validation

Supply the data for $E(h)=h^2$ in the order N = 64, 16, 32.
The output should list (16, 32) and (32, 64) in that order, both with
an observed order of 2.

## Findings and evidence

This exploratory hand calculation uses
[P01's first set of teaching data](../P01.md#findings-and-evidence)
at tolerance 1e-3. From N = 16 to 32, the error ratio is 0.016 / 0.004 = 4,
giving an observed order of 2. From N = 256 to 512, the error ratio is 1,
giving an observed order of 0. These local observations cannot establish
the asymptotic order of convergence or explain the plateau.
```

Use `[x]` when evidence confirms that the action took place. Use `[ ]` if
the action is pending, unconfirmed, or needs repeating under the current
conditions. If a check stops partway through, you can record partial
results. When conditions change, reopen only affected steps and preserve
the earlier results and the conditions under which they apply.

Some Markdown viewers hide list numbers when they display checkboxes.
Put the number in the task text so it stays visible. To mark a step as
done, change `- [ ] **1.**` to `- [x] **1.**`.

## Update related records with sync-research

A discussion, calculation, or code change can affect several records.
[`$sync-research`](../.agents/skills/sync-research/SKILL.md) selects the
maintenance skills that apply to the changes. For a single record, you
can still use its maintenance skill directly.

### When a completed check fails

Suppose a simulated check in your practice copy reports $-2$ for both grid
pairs. The log check in A02 can proceed independently.

> `$sync-research` Use this simulated record to update P01/A01 and check
> whether P01 or A02 is affected. The quadratic power law check ran and
> returned −2 for both pairs. The next step is to check the direction of
> the error ratio. That work hasn't started. Leave the code and roadmap
> unchanged.

After the update, A01 has two completed steps and one new pending step.

```markdown
## Implementation steps

- [x] **1.** Calculate the observed orders by hand for the first and last
  grid pairs in the first set of teaching data. Record the counts and results.
- [x] **2.** Test the implementation with a quadratic power law and shuffled
  inputs. Record the grid pairs and observed orders it returns.
- [ ] **3.** Check the direction of the error ratio.
```

Keep the expected value of 2 under `Validation`. In A01's
`Findings and evidence`, retain the hand calculation and add the simulated
result with its source. Both observed orders were −2. The check failed,
and the cause is still unknown. Checking off step 2 confirms only that
the check ran.

P01's observation about the plateau comes from the original teaching data.
The log check in A02 is independent of the observed order. Only A01 needs
an update, so two agents can work on A01 and A02 without both editing P01.

If you explicitly decide to resolve the sign discrepancy in A01 before
checking the logs, add that prerequisite to the log check in A02 and link
to A01. Keep the investigation steps in A01 alone.

### Control the scope of an update

- **Routine update** — `$sync-research Update the affected research records using today's discussion and run logs.`
- **Read-only review** — `$sync-research Check the project records for consistency and propose specific edits. Leave the files unchanged.`
- **Include the roadmap** — Suppose P02 is listed as `planned`. You can ask,
  “`$sync-research` I've decided to start P02. Record the agreed first step
  and set P02 to active in ROADMAP.md. Keep its current dependencies.”

The agent checks each affected subproblem's title, link, status, and
dependencies in the roadmap. It edits the roadmap only with explicit
authorization. Otherwise, it proposes the exact replacement rows or
sections. Even when every step is complete, you decide whether to close
the research question. Syncing the same evidence again reuses the
existing entries.

### Migrate an existing research project

> `$maintain-problem` Migrate P01 from the old format. Preserve aspect IDs,
> derivations, evidence, and links. List ambiguous items first.

The [migration rules](../.agents/skills/maintain-problem/SKILL.md#migrate-existing-records-when-requested)
apply only when you ask for migration. Move each inline aspect from the
parent into its own file. Sort old `Checkpoints` by scope. Put overall
criteria in P01's `Evaluation` and local criteria in the relevant aspect's
`Validation`. Preserve known outcomes under `Findings and evidence`.
Check off actions only when the evidence confirms they took place.

Keep open questions with the relevant subproblem or aspect. Move agreed
actions, required inputs, and prerequisites into the relevant aspect's
implementation steps. Reuse matching steps. Preserve and flag anything
whose destination is unclear. Remove empty headings only after verifying
that all content and links have been migrated.

## Share a premise across subproblems

The roadmap states the main question in one sentence. Use `docs/PROJECT.md`
to describe the research objective, scope, system conditions, shared mathematical
definitions, and overall evaluation method. Derivations and data used by only
one subproblem can stay there. When other subproblems start to rely on a
result, summarize where it applies in the project record and link to the
original evidence.

One prompt can get a new project started.

> `$maintain-project` Use the project description and equipment specifications I
> provided to draft the project context. Distinguish facts supported by evidence,
> constraints we must meet, and assumptions we still need to test. Cite the
> sources and flag gaps in the evidence.

To link the project record from the roadmap, ask the agent directly.

> `$maintain-roadmap` Add `[Project context](docs/PROJECT.md)` below the main
> question.

### Distinguish facts, constraints, and assumptions in the teaching data

Suppose other subproblems also use the two sets of teaching data from P01.
The researcher specifies the conditions for comparing tolerances and proposes
an explanation for why the solver stopped. Here is an excerpt from
`docs/PROJECT.md` in the practice copy.

```markdown
## Established facts and results

### F01

**Error ratio** — At both N = 256 and N = 512, the relative L2 error at
a tolerance of 1e-4 is one tenth of the error at 1e-3. This result applies
only to [the two sets of teaching data in P01](problems/P01.md#findings-and-evidence).

## Constraints

### C01

**Comparison conditions** — For this tolerance comparison, the researcher
requires both groups to use the same grids, reference solution, and error
definition.

## Assumptions

### H01

**Stopping reason** — Assume provisionally that for both tolerances at
N = 256 and N = 512, the solver stopped because the residual met the
threshold. The error plateau suggested this explanation. We still need
to check the run logs.
```

You can verify F01 directly from the data. C01 specifies the requirements for
the comparison. Check the run configurations to see whether the runs met them.
H01 is a proposed explanation. The curves alone cannot establish why the
solver stopped.

### Cite a premise where you use it

A short premise can start as a sentence. When other documents need to cite
it, use the ID alone as the heading and put the explanation in the body.
Then `#h01` still points to the same assumption if you revise the wording.

Place one or two citations beside the relevant equation or conclusion.
If several premises need to be checked together, group them in
`docs/problems/P01.md`.

```markdown
## Relevant project context

- [C01](../PROJECT.md#c01) — Check the run configurations before comparing results.
- [H01](../PROJECT.md#h01) — A02 will test this explanation against the solver logs.
```

From `docs/problems/P01/A02.md`, link to C01 with `[C01](../../PROJECT.md#c01)`.
The roadmap's `Depends on` column holds only the IDs of direct prerequisite
subproblems, such as `P01`.

### When new evidence contradicts an assumption

> `$maintain-project` Suppose a simulated log shows that at a tolerance of 1e-4
> and N = 512, the solver hit the iteration limit while the residual was still
> above the threshold. Trace the implications for subproblems and aspects that
> rely on H01. List the conclusions and validation results to revisit. Make
> recommendations only and leave the documents unchanged.

In this example, one simulated log entry refutes H01's claim about all four
runs. Revisit the interpretations in A02 that rely on this assumption.
The other three runs each need a log to establish why they stopped. Keep
the error ratio in F01, the comparison requirements in C01, and the observed
orders that A01 calculated from the original data.

Once you approve the change, ask `$maintain-project` to preserve the original
assumption, its scope, and the counterexample under H01. Specify which
records `$maintain-problem` should recheck. Assign a new fact ID only if the
new finding needs a separate citation.

## Reuse a calculation across subproblems

The [implementation index](IMPLEMENTATION.md) groups reusable capabilities
by purpose. It starts with a title. Add a category with the first entry.
In this example, assume you build up code and tests for the grid error study
in a practice copy. The paths below are illustrative.

### 1. Try the calculation

> Use the first set of teaching data to calculate the observed order of
> convergence for adjacent grids. Show the result for each pair first.

A one-off calculation can stay in the conversation. If a result supports a
research judgment, document its basis in the relevant aspect.

### 2. Define an interface when you need to reuse the calculation

> We'll calculate observed orders repeatedly. Check the implementation index and
> source code first. If nothing suitable exists, turn the P01/A01 algorithm into a
> reusable function. Document the input conventions and test it with the
> analytical example above and with invalid error values.

Suppose you now have `estimate_order` in `libs/convergence.py` and tests in
`tests/test_convergence.py`. The function's docstring explains that N is the
number of grid intervals, how each error pairs with N, and how the function
handles invalid values. The derivation stays in A01. Keep the implementation
in one file while it remains easy to follow. Consider a module README when
several interfaces must be called in a particular order.

### 3. Register an existing capability

> `$maintain-implementation` Add the entry point for estimating the observed order
> of convergence and its tests to the implementation index. Preserve existing
> entries.

Each capability takes one row in `docs/IMPLEMENTATION.md`. Private helpers
and one-off demonstration scripts rarely need entries.

```markdown
## Numerical analysis

| Capability                    | Entry point                              | Purpose                                                       | Validation                                                         |
| ----------------------------- | ---------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------------ |
| Observed order of convergence | [estimate_order](../libs/convergence.py) | Estimate the order for adjacent grids using interval counts N | [Analytical case and invalid inputs](../tests/test_convergence.py) |
```

A link in `Validation` identifies what you can check. Consult the run record
to see whether the check ran, which version it used, and how it turned out.
Use `—` when there is no check to cite.

### 4. Link the implementation to the research record

> `$maintain-problem` Link the function for estimating the observed order and its
> tests from P01/A01. Explain which step each one supports.

Here is an example for `docs/problems/P01/A01.md`.

```markdown
## Related implementation

- [estimate_order](../../../libs/convergence.py) — Calculate the observed
  order from the error ratio and refinement ratio for adjacent grids.
- [Analytical check](../../../tests/test_convergence.py) — Verify grid
  pairing and the expected order when inputs arrive out of order.
```

From `docs/problems/P01.md`, the same source file is at
`../../libs/convergence.py`. P01 can link to the script that runs the whole
study and leave the list of functions and tests in A01. To reproduce an
earlier finding, use the code revision, uncommitted changes, parameters,
and data versions in the original experiment record.

### 5. Reuse the function in another subproblem

> `$maintain-implementation` P02 takes grid spacing h and relative error as
> inputs. Check whether the existing interface for estimating the observed order
> applies. Explain your reasoning and any conversions needed. Leave the code
> unchanged for now.

First check the grid and error definitions and the tolerance conditions.
A uniform grid on the unit interval satisfies $h=1/N$. Verify that the
spacings correspond to distinct positive integer counts of grid intervals,
then pass each N with its error. For nonuniform grids, clarify what h means
first. Taking the reciprocal could change the meaning of the problem.

If P02 also needs a different rule for invalid values, ask about the impact
before making a change.

> `$maintain-implementation` If we discard grids with invalid errors before
> pairing them, which callers, tests, and research judgments would be affected?
> Leave the files unchanged for now.

Suppose $N=(16,32,64)$ and the error at $N=32$ is missing. Under A01's
original rule, both pairs are invalid. Dropping the middle grid creates a
new pair, $(16,64)$, whose observed order spans two refinement levels.
The meaning of “adjacent” changes even if the function signature stays the
same.

Start by reviewing A01's pairing rule, the tests for invalid inputs, and
any callers that expect a fixed number of output rows. When reviewing past
results, prioritize runs with invalid errors. Pairing stays the same when
all errors are finite and positive. If P02 needs another rule, document its
scope separately and preserve the original evidence for P01.

## Request an independent review

Open the trusted project root in a version of Codex that supports custom
subagents. Name a reviewer directly or let the main agent choose based on
the question. Routine plot inspection and axis adjustments rarely need a
review. Key derivations and formal experimental designs merit an independent
check. If an unexpected result raises questions about both the computation
and its interpretation, ask both reviewers to assess it independently.

### Check the equations and calculations

Consider the P01/A01 teaching example. Give
[`scientific-reviewer`](../.codex/agents/scientific-reviewer.toml) the
definitions and inputs first. Where possible, let the reviewer derive the
expected value independently before comparing it with the existing equation
or code.

> Ask `scientific-reviewer` to derive the answer independently. At a fixed
> tolerance, a uniform grid on the unit interval satisfies $h=1/N$, and two
> adjacent data points satisfy $E=C h^p$. When N increases from 16 to 32,
> the error falls from 0.016 to 0.004. What is the observed order of
> convergence? Then check A01's formula and sign. Return only the review
> findings.

The main agent can verify $p=2$ from $0.016/0.004=4$ and $32/16=2$.
If an implementation returns $-2$, check the direction of the error ratio
and refinement ratio first. This example checks only one grid pair.

### Assess what the evidence supports

For P01/A02, ask [`experiment-auditor`](../.codex/agents/experiment-auditor.toml)
to review the experimental design or existing results. This exercise uses
only the two sets of teaching data and the comparison conditions in C01.

> Ask `experiment-auditor` to conduct an independent review using only the data
> tables from Rounds 1 and 3 of this guide and C01. What conclusions do they
> support about the error plateau and why the solver stopped? List the missing
> evidence and the smallest checks needed. Do not run experiments or edit files.

At both $N=256$ and $512$, the error at a tolerance of `1e-4` is one tenth
of the error at `1e-3`. These synthetic data illustrate that numerical
relationship. They cannot establish whether the solver ran or why it stopped.
For each actual run, inspect the configuration, stopping flag, final residual,
and threshold.

### Handle review findings

Reviewers can provide a summary, findings, unverified assumptions, and a
suggested next step as needed. For each issue, include the location,
evidence, impact, and smallest useful check where possible. Rate severity
by impact. A `Critical` issue can invalidate the central result. A `Major`
issue can materially affect reliability or scope. A `Minor` issue has a
localized effect. State what the review covered even if it found no issues.

The main agent checks the evidence independently and explains any remaining
disagreements. The review can stay in the conversation. With authorization,
the main agent can use `$maintain-problem` to record lasting findings and
evidence in the relevant subproblem or aspect. Changes to research methods,
documented conclusions, or subproblem status still require authorization
under [AGENTS.md](../AGENTS.md).

Both roles are configured for read-only work and explicitly prohibit edits.
Some versions of Codex inherit filesystem permissions from the main session.
To enforce read-only access in the sandbox, start a separate review session
at the repository root before requesting the review.

```sh
codex --sandbox read-only --ask-for-approval never
```

## When to update the documentation

| Situation                                                     | Recommended action                                                                                                                                       |
| ------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Change colors, adjust axes, or zoom in                        | Ask the agent directly. You can skip recording individual adjustments.                                                                                   |
| A figure will support a research claim                        | Save the figure and record the command, parameters, input versions, code revision, environment, and output path. Cite this record alongside the finding. |
| You have agreed on the next step and are stopping for the day | Record the pending action and required inputs in the aspect's `Implementation steps`.                                                                    |
| You are trying a method                                       | Briefly describe the method, rationale, and scope of the trial under `Approach`.                                                                         |
| You completed an action in an aspect                          | Check it off in `Implementation steps`. Preserve the result and evidence, including failed or inconclusive outcomes.                                     |
| A condition needs ongoing review                              | Put overall criteria in `Evaluation` and local checks in `Validation`. If criteria change, preserve earlier results and reassess where they apply.       |

During exploration, you can examine the data before forming a hypothesis.
For confirmatory research, define the primary metrics and inclusion rules
before examining outcomes. Label analyses prompted by results as exploratory.
Preserve contradictory and inconclusive evidence.

## Resume work in a new session

Start with the subproblem ID. For an overview, follow the index to each
aspect's steps and evidence and ask for a summary in the conversation.

> Read the roadmap, P01, and its linked aspects A01 and A02. Summarize the
> observations, limits of the evidence, and pending checks in three sentences.
> First check whether logs are available for both groups. If any logs are missing,
> list what you need. Do not rerun anything or edit the documents yet.

If several directions remain open, you can simply ask, “Which step would
best distinguish the possible explanations?” Once you decide, ask the
agent to carry out the step or update the records.
