# Glossary

- **Demanding cop** — a cop that requires an annotation where none exists, such as `Style/RbsInline/MissingTypeAnnotation`.
- **Validating cop** — a cop that checks an annotation that already exists and never requires one, such as `Style/RbsInline/InvalidTypes`.
- **Fragment** — one pull request's pending changelog entry, `changelog.d/<branch-slug>.md`, with a `level` and `### Added|Changed|Fixed|Upgrading` sections.
- **Level** — the bump a fragment declares: `patch`, `minor` or `major`. The highest pending level wins.
- **Baseline** — the newest `X.Y.Z` tag merged into `main`. A release bumps it.
- **Major tag** — the bare major number (`2`) that moves to the newest release of that major.
