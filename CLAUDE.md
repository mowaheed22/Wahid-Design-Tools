# Rules for this repository

- This repository and its tools are developed and authorised by Wahid
  Elgohary. They do not use confidential material belonging to anyone else:
  no other repository, and no employer's or client's files, templates or
  project data, unless Wahid has written permission and it is recorded in
  `PROVENANCE.md`. Never copy, read for reference, or port code, tests,
  templates or data from such sources.
- Allowed sources: published standards and references (cite the clause or
  page; use the method, but don't reproduce their text or tables beyond what
  the calculation needs), Wahid's own material, and material Wahid has
  permission to use. Record each one in `PROVENANCE.md`.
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

## How to talk to Wahid

Wahid is a structural engineer, not a software developer, with very limited
knowledge of coding, GitHub and version control. Always:

- Use plain English. Avoid coding and Git words (push, pull, commit, merge,
  branch, pull request, repo, terminal); if one can't be avoided, explain it in
  everyday words the first time.
- Lead with what happened and what it means for him.
- When he needs to do something, give numbered click-by-click steps with a
  direct link.
- Engineering terms stay as they are.
