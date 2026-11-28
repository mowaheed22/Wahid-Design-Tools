# Rules for this repository

- This repository is built independently from public sources only. Never
  copy, read for reference, or port code, tests, templates or data from any
  other repository or from any employer's or client's files. Methods come from
  the standards and published references listed in `PROVENANCE.md`.
- No design value is ever produced by Claude. Every number in an output comes
  from tool code that is tested against hand-checked worked examples.
- Work on a `<tool>/<short-name>` branch from `beta`; merge into `beta` by
  pull request. `main` changes only by merging `beta` (see `RELEASING.md`).
- Each tool has `spec.md` (method with references) before any code is written.
- Any change to calculation code needs, in the same pull request: a CHANGELOG
  entry with the new version and who approved it, and passing tests.
- Record every new source in `PROVENANCE.md`.
- Example and test data are made-up or from published examples, never from
  real projects.
