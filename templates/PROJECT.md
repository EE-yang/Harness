# Project context template

`docs/PROJECT.md` describes the setting and shared premises of the main
question in the [roadmap](ROADMAP.md). Individual methods, runs, and
findings have their own [problem records](PROBLEM.md) or supporting notes.
Body sections are optional. `TBD` denotes an intentionally unresolved value.

## Core structure

The research objective expands on the question with the specific quantity,
relationship, or capability the project seeks to establish.

```markdown
# Project

[Main research question](../ROADMAP.md#main-research-question)

## Research objective

`TBD`
```

## Optional sections

A premise can be a short statement with its source and scope. For individually
referenced entries, the project-wide ID alone forms the heading. The example
headings below have stable anchors `#f01`, `#c01`, and `#h01`. The descriptive
text belongs in the body.

```markdown
## Background and motivation

<Why this question matters and what gap motivates the study>

## Scope and boundaries

<Systems, populations, regimes, and use cases included or excluded>

## System description

<The system under study, components, inputs, outputs, and operating conditions>

## Mathematical formulation

<Shared definitions, symbols, units, equations, and conventions>

## Established facts and results

### F01

**<Short title>** — <A supported observation, measurement, or derived result>

- **Evidence** — <Source or derivation, including how the result was obtained>
- **Scope** — <Applicable conditions, versions, units, and uncertainty>

## Constraints

### C01

**<Short title>** — <A binding limit or requirement>

- **Source** — <Specification, physical law, or agreed requirement>
- **Scope** — <Where it applies and how the limit is defined or measured>

## Assumptions

### H01

**<Short title>** — <A premise taken provisionally in the analysis>

- **Basis** — <Why the premise is plausible or useful>
- **Scope and limitations** — <Where it is assumed, uncertainties, and contrary evidence>

## Evaluation and success criteria

<Project-wide evaluation method, reference, metrics, and any agreed criteria>

## References

<Sources shared across the study, with versions or links to supporting records>
```
