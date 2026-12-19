# Research aspect template

Each research aspect has its own file at
`docs/problems/<problem ID>/<aspect ID>.md`. Its ID and title match one
row in the [parent problem's index](PROBLEM.md#optional-sections).
IDs are local to the parent. `P01/A01` and `P02/A01` are different aspects.

## Core structure

For `docs/problems/P01/A01.md`, the title and return link identify the
aspect and its parent. A single question can describe the whole aspect.

```markdown
# A01 — <short title>

[Parent problem P01](../P01.md)

<The aspect's question or objective within the parent problem>
```

## Optional sections

The parent holds the overall question, shared definitions, approach, and
evaluation. References from A01 can point to `../P01.md#problem-formulation`
or a [project premise](PROJECT.md) such as `[H01](../../PROJECT.md#h01)`.

Under **Implementation steps**, replace the sample actions below with the
agreed steps for this aspect in order. A step can link to another aspect
and state what it needs from that work.

`[ ]` means the action is pending, unconfirmed, or needs repeating under
the current conditions. `[x]` means the action was performed. **Validation**
defines the expected result. **Findings and evidence** records the actual
outcome, including failed or inconclusive checks.

```markdown
## Objective

<Specific quantity, relationship, or behavior to investigate>

## Mathematical formulation

<Equations or derivation with local symbols, units, domain, assumptions,
and approximations>

## Implementation steps

- [ ] **1.** Prepare the inputs and map them to mathematical symbols.
- [ ] **2.** Perform the calculation with the specified numerical conventions.
- [ ] **3.** Record outputs and handle undefined cases.

## Validation

<A known case, invariant, or reference for checking the calculation,
the expected result, and any agreed acceptance criterion>

## Findings and evidence

<What was observed or derived, under which conditions, with supporting
evidence and limits on interpretation>

## Related implementation

<Links to existing functions, classes, modules, or tests. For each,
name the equation or step it implements or checks in this aspect.>
```
