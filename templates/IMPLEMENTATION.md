# Implementation index template

The optional `docs/IMPLEMENTATION.md` index groups reusable software by
scientific purpose. Each capability has one row, even when several studies
use it. The source and interface documentation describe inputs, outputs,
units, assumptions, and limitations.

## Core structure

```markdown
# Research Implementations
```

## Capability categories

Each category is an optional section with a four-column table.

```markdown
## <Category>

| Capability | Entry point                | Purpose          | Validation                |
| ---------- | -------------------------- | ---------------- | ------------------------- |
| <Name>     | <Link to public interface> | <Scientific use> | <Link to check or record> |
```

- **Capability** — A recognizable computation, analysis, or tool.
- **Entry point** — The public function, class, module, or executable
  script, linked to its source or documented entry point.
- **Purpose** — What the capability computes or enables, including any
  distinction needed to choose between similar implementations.
- **Validation** — A link to a relevant test, analytical check, benchmark,
  or validation record, or `—` when no reference is available. A test link
  identifies a check. Its outcome belongs in the supporting record.

Relative paths in the index start from `docs/`. Study-specific uses belong
under **Related implementation** in the relevant [problem](PROBLEM.md)
or [aspect](ASPECT.md). A local script can appear there without an index row.
