# Releasing

## Branches

- `main`: released tools only. Changes only by merging `beta`.
- `beta`: the next release, kept passing at all times.
- `<tool>/<short-name>`: one piece of work, branched from `beta` and merged
  back by pull request, then deleted.

## Stages for each tool

| Stage | Status | Gate |
|---|---|---|
| 0 | Development | `spec.md` written with references; worked examples prepared; code passes them. |
| 1 | Trial | All tests pass; used on at least one realistic example and the outputs reviewed. |
| 2 | Released | Checked by an engineer other than the author against the worked examples; open items decided; sign-off recorded. |

Each stage is a new version (CHANGELOG entry with who approved it) and a
release to `main`, tagged `<tool>-v<version>`.

## Release steps

1. On `beta`, all tests pass and the CHANGELOG and version are updated.
2. Open a pull request from `beta` into `main`, merge when checks pass.
3. Tag the release, for example `pile-caps-v0.1.0`.
