# Wahid Design Tools

Structural engineering design tools developed by Wahid Elgohary.

Every design value comes from tested code. Each method is written from
published standards and references, and checked against worked examples
prepared for this repository. See [PROVENANCE.md](PROVENANCE.md) for the
sources of each tool.

## Status

| Tool | Status | Notes |
|---|---|---|
| (none yet) | | First tool to be chosen. |

Status meanings: **Development** (author only), **Trial** (named users,
outputs reviewed case by case), **Released** (general use, outputs checked
and signed as normal), **Withdrawn** (do not use).

What needs checking depends on the tool's status:

- **Development and Trial:** the calculations themselves are not yet
  approved, so every output is marked **FOR CHECKING**.
- **Released:** the calculations are approved and are not re-checked on each
  job. Each output states the tool version it came from. What is checked on
  each job is what went into the tool and how it was used: the inputs
  (especially anything Claude read from drawings or other documents), that
  the element is within the tool's stated scope and limits, and anything
  Claude did outside the code. The design engineer then signs the job as
  normal.

## Layout

```
docs/                    templates for method specs
tools/<tool>/            one folder per tool (added as each tool is built)
  spec.md                the method, clause by clause, with references
  examples/              hand-checked worked examples (the test baseline)
  engine/                calculation code and tests
  CHANGELOG.md           every change, with who approved it
PROVENANCE.md            sources used for each tool
RELEASING.md             branches, stages and release steps
```
