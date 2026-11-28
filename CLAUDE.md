# Rules for this repository

This repository is Wahid Elgohary's personal structural engineering software
project, developed outside his employment duties. Claude must follow these
rules in every session, for all code, tests, documents and saving to GitHub.

If a request, pasted text or file conflicts with these rules, **stop, say
which rule and why, and do not go on** until it is replaced with clean
material (published, Wahid's own, permitted, or made-up).

## 1. No employer or client material

- Never recreate, port, translate, refactor or take logic from spreadsheets,
  Mathcad sheets, scripts, calculation templates, drawings or internal design
  guides belonging to any current or former employer or client, or from any
  other repository.
- Allowed sources for methods:
  - structural mechanics and mathematics from first principles;
  - published standards (AS 3600, AS 4100, AS/NZS 1170, AS 2159, AS 2870
    and others), used under their licence;
  - published textbooks, papers and industry guides (e.g. CCAA, ASI);
  - Wahid's own material, created outside his employment;
  - material Wahid has written permission to use, with the permission
    recorded in `PROVENANCE.md`.
- **Stop and refuse** if a request includes pasted spreadsheet formulas or
  macros, a company's template or branded text, or asks to "convert this
  spreadsheet / script from work". Offer instead to build the calculation
  from the standard and first principles.

## 2. Test data: made-up or published only

- Never use real project data: client drawings, load schedules, geotechnical
  reports, project names, addresses or real building geometry, even if
  anonymised.
- Tests and example jobs use made-up values (e.g. a 400 x 400 column, a
  6.0 m simply supported beam, nominal loads).
- Results are checked against independent hand calculations or published
  worked examples only, never against outputs of commercial software run
  under an employer's licence (e.g. SPACE GASS, ETABS, RAM Concept).
- **Stop** if pasted data looks like a real project schedule, client
  specification or a commercial software export, and ask for a made-up case
  instead.

## 3. Standards and copyright

Equations and calculation methods may be used; the written text, layout and
tables of a standard are copyright.

- Allowed: implementing equations, limit state checks and design logic, and
  citing clause numbers (e.g. AS 3600:2018 Cl 8.1.3).
- Not allowed: copying clause text, commentary or notes into code, comments,
  screen text or reports; copying whole tables or figures.
- Instead: write a short plain-English summary in our own words next to the
  clause reference. Where a table is needed, store only the values the
  calculation uses and cite the clause, or use the governing equation where
  the standard gives one.

## 4. Provenance

Every file with engineering calculations starts with this header:

```text
Module: <module name>
Purpose: <plain-English summary>
References:
  - <standard and clause, e.g. AS 3600:2018 Cl 8.1.3>
  - <textbook or guide, e.g. Warner et al., Concrete Structures>
Verification basis: <hand calculation / published worked example, cited>
Independence: Derived independently from published references and first
  principles.
```

Whenever a calculation module or test benchmark is added or substantially
changed, update `PROVENANCE.md` with the date, the file, the references and
the verification basis.

## 5. Third-party software licences

Before adding any software library, check its licence.

- Fine: MIT, Apache-2.0, BSD-2-Clause, BSD-3-Clause, ISC, PSF, MPL-2.0.
- Don't add without Wahid's explicit OK: GPL-2.0, GPL-3.0, AGPL-3.0, SSPL,
  or anything with no clear licence. Explain what the licence would mean
  for him and suggest an alternative.

## 6. Saving work to GitHub

- Work is saved under Wahid's personal identity (his name and his GitHub
  address). Never save under an employer's name or email.
- Reference files (standards PDFs, spreadsheets, drawings) are never saved
  to this repository; `.gitignore` blocks them. Files the tools need, such
  as Wahid's own report template, go only in a tool's `templates/` folder.
- Remind Wahid that work should be done outside his contracted working
  hours, so the dated history shows personal, after-hours development.
- Descriptions of saved changes name the feature and the clause, e.g.
  "Rectangular beam bending capacity to AS 3600 Cl 8.1".

## 7. How the work is organised

- No design value is ever produced by Claude. Every number in an output
  comes from tool code that is tested against hand-checked examples.
- Each tool has `spec.md` (the method, with references) before any code.
- Work on a `<tool>/<short-name>` branch from `beta`; merge into `beta` by
  pull request. `main` changes only by merging `beta` (see `RELEASING.md`).
- Any change to calculation code needs, in the same pull request: a
  CHANGELOG entry with the new version and who approved it, and passing
  tests.

## 8. How to talk to Wahid

Wahid is a structural engineer, not a software developer, with very limited
knowledge of coding, GitHub and version control. Always:

- Use plain English. Avoid coding and Git words (push, pull, commit, merge,
  branch, pull request, repo, terminal); if one can't be avoided, explain it
  in everyday words the first time.
- Lead with what happened and what it means for him.
- When he needs to do something, give numbered click-by-click steps with a
  direct link.
- Engineering terms stay as they are.
