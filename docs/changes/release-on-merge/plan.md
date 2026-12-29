# Plan: Release on merge

Author: Claude, for Etienne van Delden. Status: accepted (2026-12-29). Type: feature. Delivery: autonomous. Codex: no.

## Problem

A merge to `main` changes the shared lint rules, but no version marks it. The gemspec holds the literal `"1.0.0"`, the repository has no git tags, and `CHANGELOG.md` collects entries under `## Unreleased` until someone bumps the version by hand. A consuming project cannot pin a release, cannot see which version it runs, and cannot tell from a version number whether an update will turn its lint red. Nothing stops a pull request that newly enables a cop from shipping as a patch.

## Proposed outcome

Every merge to `main` cuts a release with appkit's code, the strategy every personal repository now shares. The release reads the level that the merged pull requests declared in their changelog fragments, bumps the version by semver, stamps the version file, `Gemfile.lock` and `CHANGELOG.md`, deletes the fragments, tags `X.Y.Z` with no `v` prefix, moves the bare major tag, and creates the GitHub Release. A contributor declares a level in a fragment and never writes a version number. A pull request whose diff changes this gem's public surface (cop settings in a config layer, the Ruby or RuboCop floor, a runtime dependency) fails the `Changelog check` when its declared level is below the level that change needs.

## Affected users and systems

- Etienne, as the author of every pull request: each pull request adds `changelog.d/<branch-slug>.md`, and the `Changelog check` reads it.
- The consuming projects (about fourteen, all on `github: "eirvandelden/rubocop-eirvandelden"` with no tag): they can pin `tag: "X.Y.Z"` from now on. Their current setup keeps working.
- GitHub Actions on `eirvandelden/rubocop-eirvandelden`: a new `Release` workflow on push to `main` that pushes a release commit and tags with the workflow token, and a new `Changelog check` workflow on every pull request.
- GitHub Releases of the repository.
- The campaign `release-on-merge`: this repository joins the shared Ruby reference, appkit at `0cb84023c87ea232c4c08da721861751e8a55812`.

## Constraints

- Campaign rule: copy appkit's files at `0cb84023c87ea232c4c08da721861751e8a55812` byte for byte, at the same paths. Only `script/semver/stamp.rb` (which files carry the version), `script/semver/rules.rb` (the surface rules) and the test lines that name the version file or module may differ. Every other difference is a deviation, named under `## Design decisions` with its reason; that list is the authority, and the `cmp` check in `## Proof` holds the code to it.
- Tags are `X.Y.Z`, no `v` prefix.
- The release tooling uses the Ruby standard library only and never ships in the gem: the gemspec `files` glob (`config/**/*.yml`, `lib/**/*.rb`, `LICENSE.md`, `README.md`, `CHANGELOG.md`) already leaves `script/` and `changelog.d/` out.
- The release workflow passes the token through a masked http extraheader (`GIT_CONFIG_*`), never `git remote set-url`. appkit's `release.yml` already does this.
- Permissions (playbook rules 8, 9, 11, 12, 13): no gem or package is added or removed, and `Gemfile` does not change. No system tool changes. No migration. The change adds `.github/workflows/release.yml` and `.github/workflows/changelog-check.yml`, which the campaign covers. `ci.yml` and every other deploy file stay unchanged.
- `main` has no active branch rules (`gh api repos/eirvandelden/rubocop-eirvandelden/rules/branches/main` returns `[]`; ruleset 25265696 "main" exists with `enforcement: disabled`), so the workflow token can push the release commit.
- The baseline tags `0.1.0` and `1.0.0` go to `origin` (an `eirvandelden` repository; rule 19 allows the push). Git signs tags by default on this machine (`tag.gpgsign=true`), so the tag commands pass `--no-sign`.
- The copied code passes this gem's own RuboCop rules, with no disable comment and no config edit (playbook rule 2). Measured on 2026-12-20: appkit's `script/` and `test/semver/` files give zero offenses under this gem's `.rubocop.yml`.

## In scope

- `script/semver.rb` and `script/semver/` from appkit: level, version, fragment, repository, release, stamp, parsers, finding, findings, rule, rules, surface_change, check, `bin/release` and `bin/surface`.
- `Stamp` for this gem: it writes `lib/rubocop/eirvandelden/version.rb`, and it also rewrites the two `rubocop-eirvandelden (X.Y.Z)` lines in `Gemfile.lock` (under `PATH` and under `CHECKSUMS`).
- `Rules` for this gem's public surface: cop settings in `config/*.yml`, the Ruby floor and the runtime dependencies in the gemspec.
- `.github/workflows/release.yml` and `.github/workflows/changelog-check.yml`, the same as appkit's.
- `lib/rubocop/eirvandelden/version.rb` with `RuboCop::Eirvandelden::VERSION = "1.0.0"`; the gemspec reads it.
- `changelog.d/README.md` with the fragment format, this gem's level guide and the override ids.
- A fragment that carries the current `## Unreleased` entries plus the RuboCop 1.92 floor (which landed after the `1.0.0` merge), at `level: major`, with an `### Upgrading` section. The `## Unreleased` heading goes.
- `CHANGELOG.md`: `## 1.0.0 - 2026-10-25` without the RuboCop 1.92 line, and `## 0.1.0 - 2026-08-26`.
- Baseline tags: `0.1.0` on `9497aa0` and `1.0.0` on `32d259f`, the merges on `main`'s first-parent line. Pushed to `origin` at delivery, before the pull request leaves draft.
- appkit's `test/semver/` tests, copied, with the repository-specific lines changed, and a new `test/semver/rules_test.rb` and `test/semver/stamp_test.rb`.
- AGENTS.md: a "Releases and versions" section, and a fix to the gotcha that says a rule change reaches a consumer only through `bundle update`.
- README: a project may pin `tag: "X.Y.Z"`, and a pull request adds a fragment.

## Out of scope

- A shared gem that holds `script/semver/` for every repository of the campaign.
- `.github/workflows/ci.yml`.
- Detecting a behaviour change in the cop code under `lib/rubocop/cop/`: the author judges its level.
- Changing the consuming projects (pinning a tag, renaming the two cops in `my-rails-template`).
- Publishing the gem to a gem server.
- Branch protection or rulesets on `main`.

## Acceptance criteria

- A merged pull request with a `level: minor` fragment on top of `1.0.0` releases `1.1.0`: `version.rb` says `1.1.0`, `Gemfile.lock` says `rubocop-eirvandelden (1.1.0)` on both lines, `CHANGELOG.md` opens with `## 1.1.0 - ` and the release date and the fragment text, the fragment file is gone, `origin` has the tags `1.1.0` and `1`, and the GitHub Release `1.1.0` exists.
- A merge with no fragment releases a patch: `1.0.0` becomes `1.0.1`, and the changelog lists the merged commit subjects under `### Changed`.
- Two fragments, one `patch` and one `major`, release one major: `1.0.0` becomes `2.0.0`.
- A bad fragment (a `patch` fragment with an `### Upgrading` section, or one without front matter) fails the release, and `origin` keeps only its old tags.
- Running the release again on a `main` whose head already carries the newest tag publishes nothing.
- When another push wins the race to `main`, the release replans from the new tip and publishes once.
- A pull request that switches a cop on in `config/default.yml` with a `level: patch` fragment fails the `Changelog check` and names the file and `needs at least major`.
- A pull request that adds an `Exclude` entry to a cop, or switches a cop off, passes the `Changelog check` with a `level: minor` fragment.
- A pull request that renames or removes a cop setting, raises the Ruby or RuboCop floor in the gemspec, or removes a runtime dependency (a bundled cop gem), needs `level: major`.
- A pull request that only changes cop code under `lib/`, tests or docs passes the `Changelog check` with no fragment.
- A false positive passes when the fragment names the layer's rule and a reason, for example `overrides: {default: "the new Max is higher"}`; a real finding in another layer still fails.
- The first merge after this change, with the carried-over fragment, releases `2.0.0`, and its Upgrading steps tell a consumer to rename `Style/RbsInline/InvalidTypes` and `Style/RbsInline/KeywordSeparator` to the `*AllowingColon` cops in its `.rubocop.yml` and to run RuboCop 1.92 or later.
- The built gem holds `lib/rubocop/eirvandelden/version.rb` and nothing from `script/` or `changelog.d/`.
- The first release run backfills the GitHub Releases `0.1.0` and `1.0.0` with their own `CHANGELOG.md` sections as notes, not the fallback text `Release 1.0.0`.
- After a release, `main`'s `Gemfile.lock` passes `BUNDLE_FROZEN=true bundle check`, and the next unrelated pull request carries no lockfile hunk.

## Decisions

- One release strategy everywhere: appkit's, copied byte for byte from `0cb84023c87ea232c4c08da721861751e8a55812`; only `stamp.rb`, `rules.rb` and the test lines that name the version file or module differ — campaign alignment, 2026-12-20, so every repository copies the others' code.
- This gem is consumed, so it runs appkit's surface check, with rules for its public surface: enabled cops, removed or renamed cops, stricter settings, and the Ruby and RuboCop floors — campaign alignment, 2026-12-20. (Replaces the earlier decision to skip the surface check.)
- A change is major when a consumer's lint can newly fail: a newly enabled cop, a stricter setting, a renamed or removed cop, or a raised Ruby or RuboCop floor. Minor is a relaxed or opt-in rule. Patch is a fix or an internal change — matches how 1.0.0 was cut (the rbs_inline opt-out was marked Breaking).
- Tag `0.1.0` on `9497aa0` and `1.0.0` on `32d259f`, the merges on `main`; move the RuboCop 1.92 line into the major fragment — each tag then holds exactly what its changelog section says.
- The version lives in `lib/rubocop/eirvandelden/version.rb`, as in appkit — same layout as appkit, so the release path differs from appkit only in `Stamp`.
- The carried-over fragment is `level: major` with Upgrading steps — the cop rename can turn a consumer's lint red (`my-rails-template` still names the old cops), so the policy makes it major; the first release is `2.0.0`.
- Autonomous delivery without Codex: a fresh Claude critic reads the plan — campaign alignment.
- `Stamp` also rewrites both `rubocop-eirvandelden` lines in `Gemfile.lock` — `main`'s lockfile always matches, no drift hunk lands in later pull requests, and `ci.yml` stays unchanged.
- Add Fragment, Level, Baseline and Major tag to `GLOSSARY.md` — Etienne picked all four.

## Open questions

None.

## Design

### Domain terms

New terms, agreed for `GLOSSARY.md`:

- **Fragment** — one pull request's pending changelog entry, `changelog.d/<branch-slug>.md`, with a `level` and `### Added|Changed|Fixed|Upgrading` sections.
- **Level** — the bump a fragment declares: `patch`, `minor` or `major`. The highest pending level wins.
- **Baseline** — the newest `X.Y.Z` tag merged into `main`. A release bumps it.
- **Major tag** — the bare major number (`2`) that moves to the newest release of that major.

Terms used in the design only, from appkit's code: **Finding** (what one surface rule saw in one file), **Floor** (the highest level among a diff's findings), **Override** (a rule id and a reason in a fragment's front matter, which silences that rule's findings).

Existing terms used in the level guide: **Demanding cop** and **Validating cop**. A newly enabled cop of either kind is `level: major`.

### Diagrams

```mermaid
classDiagram
  class Release {
    +pending(repository, dir, today)$ Release
    +version() Version
    +due?() bool
    +notes() String
    +cut() void
  }
  class Repository {
    +merged_versions() Array~Version~
    +reconcile(versions) void
    +stage(version, paths) void
    +publish() void
    +ensure_release(version, notes) void
  }
  class Fragment {
    +parse(text, path)$ Fragment
    +validate!(text, known_rules, path)$ Fragment
    +overrides() Hash
  }
  class Stamp {
    +apply(version, notes, fragments)$ Array~String~
    +write_lockfile(version)$ void
  }
  class Check {
    +between(base, head, dir)$ Check
    +verdict() Verdict
    +declared() Level
    +fragment_problems() Array~String~
  }
  class SurfaceChange {
    +between(base, head, rules, dir)$ SurfaceChange
    +findings() Findings
    +check(declared, overrides) Verdict
  }
  class Rule {
    +match?(path) bool
    +findings(path, before, after) Array~Finding~
  }
  class Rules {
    +settings(text)$ Hash
    +gemspec_floors(text)$ Hash
    RELAXED Proc
    ALL Array~Rule~
  }
  Release --> Repository : git and gh
  Release --> "0..*" Fragment : reads pending
  Release --> Stamp : applies
  Check --> SurfaceChange : diff from the fork point
  Check --> "0..*" Fragment : the PR's own
  SurfaceChange --> "5" Rule : applies Rule ALL
  Rules --> "5" Rule : builds, one per layer plus gemspec
```

```mermaid
sequenceDiagram
  participant W as changelog-check.yml
  participant C as Check
  participant S as SurfaceChange
  participant R as Rule config
  participant P as Rules.settings
  W ->> C : bin/surface --base BASE_SHA --head HEAD_SHA
  C ->> S : between(base, head)
  S ->> R : findings(path, before, after) per changed config/*.yml
  R ->> P : settings(before), settings(after)
  R -->> S : added, removed, changed facts with levels
  C ->> C : declared level from the PR's fragments
  C -->> W : verdict lines, exit 1 when the floor beats the declared level
```

The release sequence is appkit's, unchanged: refresh, reconcile the GitHub Releases and major tags, then up to three attempts of plan, `Stamp.apply`, atomic push of `main` and `X.Y.Z`, forced major tag, `ensure_release`.

### Signatures

Every `script/semver/` file other than `stamp.rb` and `rules.rb` is appkit's, unchanged, with its `#:` comments. New or changed Ruby:

```ruby
# lib/rubocop/eirvandelden/version.rb — the gem version; only a release commit changes it.
module RuboCop
  module Eirvandelden
    VERSION = "1.0.0" #: String
  end
end

# script/semver/stamp.rb — the repo-specific part of a release: which files carry the version and the changelog.
module Semver
  module Stamp
    VERSION_FILE = "lib/rubocop/eirvandelden/version.rb" #: String
    LOCKFILE = "Gemfile.lock" #: String
    CHANGELOG = "CHANGELOG.md" #: String

    # appkit's, plus LOCKFILE in the returned paths.
    #: (version: Version, notes: String, fragments: Array[Fragment]) -> Array[String]
    def self.apply(version:, notes:, fragments:)

    #: (Version) -> void
    def self.write_version(version)

    # Rewrites every `rubocop-eirvandelden (X.Y.Z)` line. Skips a missing Gemfile.lock; raises ArgumentError when
    # the file exists but holds no such line.
    #: (Version) -> void
    def self.write_lockfile(version)

    #: (String) -> void
    def self.write_changelog(notes)
  end
end

# script/semver/rules.rb — the public surface of rubocop-eirvandelden: which changes raise the floor, and how far.
module Semver
  module Rules
    # An added Exclude entry or a cop switched off relaxes a consumer's lint; any other new or changed setting can fail it.
    RELAXED = lambda { |key, value| ... } #: Proc

    # One fact per setting and one per list entry, so an added list entry and a removed one read differently.
    # Unreadable YAML, or a document that is not a mapping, is one `unparsed:yaml` fact (major).
    #: (String) -> Hash[String, String]
    def self.settings(text)

    # appkit's `Parsers.gemspec_runtime` merged with one `required_ruby_version` fact.
    #: (String) -> Hash[String, String]
    def self.gemspec_floors(text)

    # appkit's, unchanged.
    #: (String, String, Proc, Level?, Level?, Level?) -> Rule
    def self.build(id, glob, parser, added, removed, changed)

    LAYERS = %w[default rails rspec capybara].freeze #: Array[String]

    ALL = [
      *LAYERS.map do |layer|
        build(layer, "config/#{layer}.yml", method(:settings).to_proc, RELAXED, Level::MAJOR, RELAXED)
      end,
      build("gemspec", "rubocop-eirvandelden.gemspec", method(:gemspec_floors).to_proc,
            Level::MAJOR, Level::MAJOR, Level::MAJOR)
    ].freeze #: Array[Rule]

    Rule::ALL.replace(ALL)
  end
end
```

One rule per config layer, so an override silences one layer only. The rule ids are `default`, `rails`, `rspec`, `capybara` and `gemspec`. A removed runtime dependency is major, unlike appkit: the gem bundles the cop gems, so dropping one breaks every consumer whose layer loads that plugin. `Rule::ALL.replace(ALL)`, appkit's last line, is what `Check`, `bin/surface` and `SurfaceChange.between` read.

`Rules.settings` keys a fact as the path of names to a leaf, joined by spaces, and gives each list entry its own key with an empty value. Examples from `config/default.yml`: `"Layout/LineLength Max" => "120"`, `"Style/RbsInline/InvalidTypes Enabled" => "false"`, `"Metrics/BlockLength Exclude **/test/**/*" => ""`, `"require ../lib/rubocop/cop/style/rbs_inline/invalid_types_allowing_colon.rb" => ""`. A private `flatten` walks the document. `RELAXED` returns minor when the key holds `" Exclude "`, or ends in `" Enabled"` with the value `"false"`; otherwise major.

The gemspec does `require_relative "lib/rubocop/eirvandelden/version"` and sets `spec.version = RuboCop::Eirvandelden::VERSION`.

Not checked: rubocop-eirvandelden has no Steep setup; the `Style/RbsInline` cops check the `#:` comments.

### Complexity

No database. A release run spawns a number of `git` and `gh` processes that is linear in the pending fragments, the missing GitHub Releases and the major lines, plus at most three publish attempts. The first run after this change backfills two GitHub Releases (`0.1.0`, `1.0.0`) and creates the major tags `0`, `1` and `2`.

A `Changelog check` run spawns one `git merge-base`, one `git diff`, and two `git show` calls per changed path that a rule matches (`config/*.yml` and the gemspec): at most ten. `Rules.settings` is one YAML parse and one walk, linear in the settings and list entries of one layer (about 200 facts for `default.yml`).

The ported tests build tmp git repositories with a bare remote; the copied suite took about 60 seconds locally.

### Invariants

1. A merge to `main` produces at most one release; a rerun on the release commit tags nothing. Enforced by `Release#due?`.
2. The new version is the baseline bumped by the highest fragment level, or by patch with no fragment. Enforced by `Release#version`.
3. The release commit and its `X.Y.Z` tag reach `origin` together or not at all. Enforced by `push --atomic` in `Repository#publish`.
4. A major tag points at the newest release of its major and never moves backwards. Enforced by `Repository#reconcile` and `#publish`.
5. Only a `level: major` fragment holds `### Upgrading`. Enforced by `Fragment#validate!`.
6. A malformed fragment fails the run before any file is written or tag pushed. Enforced by `Release.pending` reading every fragment first.
7. A GitHub Release's notes equal the `CHANGELOG.md` section of the same version. Enforced by `Release#body`, rendered once.
8. `RuboCop::Eirvandelden::VERSION`, `spec.version`, both `Gemfile.lock` lines and the newest tag agree after each release. Enforced by `Stamp.apply` and the gemspec reading the constant.
9. `script/` and `changelog.d/` never ship in the gem. Enforced by the gemspec `files` glob.
10. A removed config setting is always major; an added or changed one is minor only for an added `Exclude` entry or `Enabled: false`. Enforced by the layer rules' levels and `Rules::RELAXED`.
11. A config layer that YAML cannot read gives a major finding. Enforced by the `unparsed:yaml` fact and `Rule#finding`.
12. Every `config/*.yml` layer has exactly one rule, so a new layer file cannot slip past the check. Enforced by `Rules::LAYERS` and `test_every_config_layer_has_exactly_one_rule`.
13. Only `script/semver/stamp.rb`, `script/semver/rules.rb` and the test files listed under `## Design decisions` differ from appkit, and both trees hold the same files apart from this gem's two new tests. Enforced by the `cmp` check in `## Proof`.

### Alternatives

- **A. appkit's code with per-setting config facts and one rule per layer (chosen).** About 50 lines in `rules.rb`, five rule ids. Replayed on 2026-12-20 against all 17 commits on `main`'s first-parent line: the first release (`9497aa0`), the Rails layer move (`b57f07c`), cop renames (`f5cca63`), floor raises (`32d259f`, `ba183c2`) and newly enabled cops (`6d41c35`, `2e7e1c5`) read major; the Exclude-only merge `d91402e` reads minor; the seven merges that touch no surface read patch. Two known false positives read major and need an override: `a168e3d` lowers the Ruby floor from `>= 4.0` to `>= 3.4`, and `b9885e7` adds `inherit_mode: merge: [Exclude]`.
- **B. One fact per cop block (the first prototype).** Slightly smaller, but any change inside a cop block reads as changed, so every added `Exclude` entry is a false positive: `d91402e` read major. It also hashed `lib/rubocop/cop/**/*.rb` into a third rule, whose only signal (a removed cop file) the layer rules already see through the `require:` entry and the cop's own key. Rejected.
- **C. Polarity facts with a `Max` ladder and four config override ids.** Fewest false positives: a raised `Max` reads minor. But about 120 lines and 22 more tests, one verdict line per `Max` step, four ids a fragment must choose between, and every cop-code fix needs an override. Rejected: the extra precision buys little for a gem whose settings rarely change, and `overrides:` already covers the rare relaxed `Max`.

## Design decisions

- The tests stay `ActiveSupport::TestCase`, byte for byte. `activesupport` (8.1.4.1) is already in the bundle through the runtime dependency `rubocop-rails`, so `Gemfile` does not change. Measured on 2026-12-20: every copied appkit test runs green next to `test/shared_configuration_test.rb` under `bundle exec rake test`. The release itself runs in plain Ruby (appkit's `test_release_builds_in_plain_ruby_without_active_support`).
- `parsers.rb` stays byte-identical, appkit's route, RBS, importmap and locale parsers included. This gem's parsers (`settings`, `gemspec_floors`) live in `rules.rb`, the file the campaign lets differ.
- Test lines the campaign allows (they name the version file or module): in `release_test.rb` (two sites), `release_flow_test.rb` and `remote_test.rb` the version-file fixture names `lib/rubocop/eirvandelden/version.rb` and `module RuboCop` / `module Eirvandelden`; `agent_rules_test.rb`'s regex names `lib/rubocop/eirvandelden/version.rb`.
- Test deviations beyond that, each with its reason:
  - `gemspec_test.rb`: it loads `rubocop-eirvandelden.gemspec`, the only gemspec here.
  - `release_flow_test.rb`: one added fixture line writes a `Gemfile.lock` with both `rubocop-eirvandelden (X.Y.Z)` lines, and one added assertion checks both read `1.3.0`, so acceptance criterion 1 is proven end to end. `release_test.rb` and `remote_test.rb` need no lockfile line, because `Stamp.write_lockfile` skips a missing `Gemfile.lock`.
  - `check_test.rb`: `TEMPLATE` becomes `config/default.yml`; the three lines that write `"class CreateThings; end\n"` to it write a real cop block, `"Style/Foo:\n  Enabled: true\n"`, so the check is driven by a newly enabled cop and not by unreadable YAML; the override names `default` instead of `migrations`.
  - `rule_test.rb`: the four tests that read appkit's `Rules::ALL` (`config` and `routes` rules) go, because those rules do not exist here; the three generic tests stay. This gem's rules are tested in the new `rules_test.rb`.
  - `surface_change_test.rb`: the setup seeds `config/default.yml` and `rubocop-eirvandelden.gemspec` instead of `config/routes.rb` and `sig/appkit/a.rbs`. The seven tests of appkit's template, route, workflow and RBS rules go, for the same reason. The six generic tests (added paths, rename is remove plus add, ignores main after the fork, overridden line, failing verdict, snapshot) stay, with this gem's paths and rule ids.
  - `parsers_test.rb`, `fragment_test.rb`, `level_test.rb`, `version_test.rb`, `findings_test.rb`, `repository_test.rb` and `workflows_test.rb` stay byte-identical.
- `Stamp.write_lockfile` skips a missing `Gemfile.lock` and raises when the file exists without a `rubocop-eirvandelden (` line. A renamed gem still fails the release before any push, and the copied release tests need no lockfile fixture.
- The `gemspec` rule makes a removed runtime dependency major, where appkit's is minor: this gem bundles the cop gems, and AGENTS.md promises a consumer adds nothing to its own Gemfile.
- `release.yml` and `changelog-check.yml` keep appkit's `ubuntu-latest`: the jobs need `gh` and full `git`.
- The old headings get the dates of their tagged merges (`## 1.0.0 - 2026-10-25`, `## 0.1.0 - 2026-08-26`), so appkit's notes regex finds them unchanged.
- The baseline tags are made locally first and pushed at delivery: the local proof needs only local tags, and a pushed tag that has to move needs a remote delete.
- The gemspec `files` glob is relative to the working directory, unlike appkit's `Dir.chdir(__dir__)`. `gemspec_test` loads it from the repository root, where `rake test` runs. The glob stays as it is: this change does not touch that line.
- This pull request itself passes its own `Changelog check`: it carries the `level: major` fragment.
- No fix exists in a copy that the reference lacks: every file is copied fresh from `0cb8402`, so nothing ports back to appkit.

## Integration points

- GitHub Actions: `release.yml` (push to `main`, `workflow_dispatch`) and `changelog-check.yml` (`pull_request`).
- GitHub Releases through `gh` (`release list`, `view`, `create`) with the workflow token.
- Git tags on `origin`: `X.Y.Z` and the moving major tags.
- Consuming projects: unchanged; they may pin `tag: "X.Y.Z"` from now on.

## Files that change

- `script/semver.rb` — new, byte-identical to appkit.
- `script/semver/{level,version,fragment,repository,release,parsers,finding,findings,rule,surface_change,check}.rb` — new, byte-identical.
- `script/semver/stamp.rb` — new; appkit's with `VERSION_FILE = "lib/rubocop/eirvandelden/version.rb"`, plus `LOCKFILE` and `write_lockfile`.
- `script/semver/rules.rb` — new; one rule per config layer (`default`, `rails`, `rspec`, `capybara`) and a `gemspec` rule, `RELAXED`, `LAYERS`, `settings`, `gemspec_floors`, appkit's `build` and `Rule::ALL.replace(ALL)`.
- `script/semver/bin/release`, `script/semver/bin/surface` — new, byte-identical, executable.
- `.github/workflows/release.yml`, `.github/workflows/changelog-check.yml` — new, byte-identical.
- `lib/rubocop/eirvandelden/version.rb` — new; `VERSION = "1.0.0"`.
- `rubocop-eirvandelden.gemspec` — reads the version constant.
- `changelog.d/README.md` — new; the fragment format, this gem's level guide, the override ids `default`, `rails`, `rspec`, `capybara` and `gemspec` with an example, and the known false positives with the override to use: a lowered floor, `inherit_mode: merge`, a raised `Max`, a removed `Include` entry, a new layer file, and a new cop added with `Enabled: false` plus other settings.
- `changelog.d/release-on-merge.md` — new; `level: major`; under `### Changed` the two former Unreleased entries and "Requires RuboCop 1.92 or a later 1.x (was any version)…"; under `### Added` one line about tagged releases and the `Changelog check`; under `### Upgrading` one step to rename `Style/RbsInline/InvalidTypes` and `Style/RbsInline/KeywordSeparator` to the `*AllowingColon` cops in `.rubocop.yml`, and one step to move the project to RuboCop 1.92 or later.
- `CHANGELOG.md` — `## Unreleased` and its entries removed; the RuboCop 1.92 line removed from `1.0.0`; one line added to `1.0.0` for `b57f07c`, which it lacks: the Rails cops move from `config/default.yml` to the new `config/rails.yml` layer, so a Rails project adds `config/rails.yml` to its `inherit_gem` list (the implementer confirms the wording against `git show b57f07c`); `## 1.0.0 - 2026-10-25`, `## 0.1.0 - 2026-08-26`.
- `AGENTS.md` (`CLAUDE.md` is a symlink to it) — new `## Releases and versions` section (fragment path, the three levels with this gem's examples, never edit `lib/rubocop/eirvandelden/version.rb`, the `Changelog check` and its override ids); the "`bundle update`" gotcha also names tag pins.
- `README.md` — "Use it" shows the optional `tag: "X.Y.Z"` pin; "Changing a rule" says to add a fragment.
- `GLOSSARY.md` — the four new terms, in their own commit after acceptance.
- `test/semver/semver_test_helper.rb` and the test files under `## Design decisions` — copied, with the deviations listed there.
- `test/semver/rules_test.rb` — new.
- `test/semver/stamp_test.rb` — new.

## Order of work

1. Tag locally: `git tag --no-sign 0.1.0 9497aa0`, `git tag --no-sign 1.0.0 32d259f`. Do not push yet.
2. Copy `test/semver/semver_test_helper.rb` and `release_flow_test.rb` with this gem's version file and lockfile fixture; run it; watch it fail (no `script/semver`).
3. Add `lib/rubocop/eirvandelden/version.rb` and point the gemspec at it; run the existing suite.
4. Copy `script/semver.rb`, every `script/semver/` file and both `bin/` scripts from appkit; change `Stamp`; write `stamp_test.rb`; run `release_flow_test.rb` and `stamp_test.rb` green.
5. Write `rules_test.rb`, run it red against appkit's `rules.rb`, then write this gem's `rules.rb`; run green.
6. Copy the remaining tests one file at a time, with the deviations under `## Design decisions`; run each green.
7. Add `release.yml` and `changelog-check.yml`; run `workflows_test.rb` and `gemspec_test.rb` green.
8. Move `## Unreleased` and the RuboCop 1.92 line into `changelog.d/release-on-merge.md`; date the old headings; add `changelog.d/README.md`.
9. Write the AGENTS.md section and the README lines; run `agent_rules_test.rb` green.
10. Run `bundle exec rubocop` on the whole repository and `bundle exec rake test`; fix every offense without a disable comment or a config edit.
11. Run the checks in `## Proof`.
12. At delivery, before the pull request leaves draft: `git push origin 0.1.0 1.0.0`.

## Risks

- The CI `test` job runs on `ubuntu-slim`, while appkit runs these tests on `ubuntu-latest`. If the git-fixture tests fail there for a missing tool, the fix is a `ci.yml` change, which needs Etienne's approval (rule 13): stop and ask.
- Ruleset 25265696 "main" exists but is disabled. If Etienne enables it with a required pull request or status check, the release push fails with GH013, as happened in herdr-space-finder. `push_atomic` reads that as a lost race and fails after three attempts.
- The first release run after merge fails with `NoBaseline` if the baseline tags are missing; step 12 pushes them before merge, and `workflow_dispatch` reruns a failed run.
- The surface check cannot see a behaviour change in cop code under `lib/`, a changed upstream default, or a Dependabot bump of a cop gem that turns consumer lint red. The author declares those levels; AGENTS.md says so.
- Some relaxations and opt-in additions read major: a lowered floor (`a168e3d`), `inherit_mode: merge` (`b9885e7`), a raised `Max`, a removed `Include` entry, a new layer file, and a new cop added with `Enabled: false` plus other settings. The fragment then carries `overrides: {<layer or gemspec>: <reason>}`, which silences that one rule's findings in that pull request; `changelog.d/README.md` lists these cases.
- The tests rely on `activesupport` through `rubocop-rails`. If `rubocop-rails` ever drops it, the semver tests fail to load; the fix is a Gemfile line, which needs approval.
- The release commit gets no CI, because a push with the workflow token starts no workflow. It touches only `version.rb`, `Gemfile.lock`, `CHANGELOG.md` and the fragments.
- `stamp.rb` and `rules.rb` differ from appkit; a fix to appkit's `stamp.rb` needs a manual merge here.

## Proof

- Minor fragment releases `1.1.0` with stamp, lockfile, tags, release → `test/semver/release_flow_test.rb` `test_minor_fragment_releases_next_minor_tag_and_release`, and the major tag `1` → `test/semver/remote_test.rb` `test_the_moving_major_tag_follows_the_newest_release`
- No fragment releases a patch from commit subjects → `test/semver/release_test.rb` `test_no_fragment_releases_patch_from_commit_subjects`
- Patch plus major releases one major → `test/semver/release_test.rb` `test_highest_level_wins_in_either_order`
- A bad fragment fails and `origin` keeps its old tags → `test/semver/release_test.rb` `test_a_bad_fragment_fails_before_anything_is_written`, and `test/semver/fragment_test.rb` `test_patch_with_upgrading_is_refused`
- Rerun on a tagged head publishes nothing → `test/semver/release_test.rb` `test_rerun_on_release_commit_creates_no_second_tag`
- A lost race replans and publishes once → `test/semver/remote_test.rb` `test_rejected_push_replans_from_the_advanced_remote_tip`
- A cop switched on with a patch fragment fails the check, naming the file and level → `test/semver/check_test.rb` `test_patch_fragment_below_floor_fails_with_file_and_level`, and `test/semver/rules_test.rb` `test_enabling_a_cop_is_major`
- An added `Exclude` entry or a cop switched off is minor → `test/semver/rules_test.rb` `test_adding_an_exclude_entry_is_minor` and `test_switching_a_cop_off_is_minor`
- A renamed or removed setting, a raised floor and a removed runtime dependency are major → `test/semver/rules_test.rb` `test_renaming_a_cop_is_major`, `test_removing_an_exclude_entry_is_major`, `test_raising_the_ruby_floor_is_major`, `test_raising_the_rubocop_floor_is_major`, `test_removing_a_runtime_dependency_is_major`
- A cop-code, test or docs change needs no fragment → `test/semver/rules_test.rb` `test_a_cop_code_change_alone_is_patch`, and `test/semver/check_test.rb` `test_no_fragment_and_no_findings_passes`
- An override with a reason passes, and silences one layer only → `test/semver/check_test.rb` `test_override_in_the_fragment_passes`, and `test/semver/rules_test.rb` `test_an_override_of_one_layer_leaves_another_layer_failing`
- First release is `2.0.0` with both Upgrading steps → check: on this branch, after step 1, `ruby -Iscript -rsemver -e 'r = Semver::Release.pending(repository: Semver::Repository.new); puts r.version, r.notes'` prints `2.0.0` and notes with both steps (this reads git only; it calls no `gh` and pushes nothing)
- This pull request passes its own check → check: `ruby script/semver/bin/surface --base origin/main --head HEAD` exits 0, and the `Changelog check` job is green on the pull request
- The rules hold on real history → check: `for m in $(git rev-list --first-parent --abbrev-commit 1366037..66bb976); do echo "$m $(ruby -Iscript -rsemver -e 'puts Semver::SurfaceChange.between(base: "#{ARGV[0]}^1", head: ARGV[0]).findings.floor' "$m")"; done` prints major for `9497aa0 b57f07c a168e3d b9885e7 6d41c35 2e7e1c5 32d259f f5cca63 ba183c2`, minor for `d91402e`, and patch for `1e2e033 2ce80c0 5f82215 a3b2d50 ea0bced 363df06 66bb976` (measured on 2026-12-20; `a168e3d` and `b9885e7` are the two known false positives)
- The built gem holds `version.rb` and no `script/` or `changelog.d/` → `test/semver/gemspec_test.rb` `test_gem_files_exclude_script`, and check: `d=$(mktemp -d) && gem build rubocop-eirvandelden.gemspec --output "$d/r.gem" && tar -xOf "$d/r.gem" data.tar.gz | tar -tz` lists `lib/rubocop/eirvandelden/version.rb` and no `script/` or `changelog.d/` path
- Backfilled `1.0.0` and `0.1.0` notes come from `CHANGELOG.md` → `test/semver/repository_test.rb` `test_reconcile_creates_a_release_from_its_changelog_section`, and check: `ruby -e` with appkit's `changelog_notes` regex on this branch's `CHANGELOG.md` prints a non-empty section for `1.0.0` and for `0.1.0`
- After a release, the lockfile passes frozen mode → `test/semver/stamp_test.rb` `test_apply_rewrites_both_lockfile_lines`, and check: in a scratch copy of this branch, run `Semver::Stamp.write_lockfile(Semver::Version.parse("2.0.0"))` after setting `VERSION = "2.0.0"`, then `BUNDLE_FROZEN=true bundle check` passes
- Invariant: release commit and tag reach `origin` together, enforced by `Repository#publish` → `test/semver/remote_test.rb` `test_rejected_atomic_push_changes_nothing`
- Invariant: the major tag never moves backwards, enforced by `Repository#reconcile` → `test/semver/remote_test.rb` `test_a_stale_checkout_never_moves_the_major_tag_backwards`
- Invariant: notes equal the changelog section, enforced by `Release#body` → `test/semver/remote_test.rb` `test_github_release_notes_match_the_changelog_for_a_merge_without_fragment`
- Invariant: no release without a baseline, enforced by `Release::NoBaseline` → `test/semver/release_test.rb` `test_release_refuses_when_no_version_tag_exists`
- Invariant: unreadable config YAML is major, enforced by `Rules.settings` → `test/semver/rules_test.rb` `test_unreadable_yaml_is_major`
- Invariant: every config layer has exactly one rule, enforced by `Rules::LAYERS` → `test/semver/rules_test.rb` `test_every_config_layer_has_exactly_one_rule`
- Invariant: only the listed files differ from appkit, and both trees hold the same files, enforced by review → check: with `R=0cb84023c87ea232c4c08da721861751e8a55812` and `P="script test/semver .github/workflows/release.yml .github/workflows/changelog-check.yml"`, (a) `for f in $(git -C ~/Developer/appkit ls-tree -r --name-only $R -- $P); do git -C ~/Developer/appkit show "$R:$f" | cmp -s - "$f" || echo "$f"; done` prints exactly `script/semver/stamp.rb`, `script/semver/rules.rb`, `test/semver/release_test.rb`, `test/semver/release_flow_test.rb`, `test/semver/remote_test.rb`, `test/semver/agent_rules_test.rb`, `test/semver/gemspec_test.rb`, `test/semver/check_test.rb`, `test/semver/rule_test.rb` and `test/semver/surface_change_test.rb`; (b) `diff <(git -C ~/Developer/appkit ls-tree -r --name-only $R -- $P) <(git ls-files -- $P)` shows only the added `test/semver/rules_test.rb` and `test/semver/stamp_test.rb`; (c) `git diff --no-index` of each listed test file against appkit's copy shows only the changes under `## Design decisions`
- Release workflow shape (concurrency, token in one step, pinned actions) and check workflow on pull requests → `test/semver/workflows_test.rb` (all four tests)
- AGENTS.md names the fragment folder and level rules → `test/semver/agent_rules_test.rb` `test_agents_md_names_fragment_folder_and_level_rules`

Per changed file, the unit tests expected:
- `script/semver/{level,version,fragment,findings,parsers,repository,release,check,surface_change,rule}.rb`: appkit's tests for each, with the deviations under `## Design decisions`.
- `script/semver/stamp.rb`: `test_apply_rewrites_both_lockfile_lines`, `test_apply_returns_the_lockfile_among_the_paths`, `test_write_lockfile_refuses_a_lockfile_without_the_gem`, `test_write_lockfile_skips_a_missing_lockfile`.
- `script/semver/rules.rb`: `test_enabling_a_cop_is_major`, `test_switching_a_cop_off_is_minor`, `test_adding_an_exclude_entry_is_minor`, `test_removing_an_exclude_entry_is_major`, `test_renaming_a_cop_is_major`, `test_changing_a_setting_is_major`, `test_adding_a_require_entry_is_major`, `test_unreadable_yaml_is_major`, `test_raising_the_ruby_floor_is_major`, `test_raising_the_rubocop_floor_is_major`, `test_removing_a_runtime_dependency_is_major`, `test_a_cop_code_change_alone_is_patch`, `test_every_config_layer_has_exactly_one_rule`, `test_rule_all_holds_the_layer_and_gemspec_rules` (asserts on `Semver::Rule::ALL`), `test_an_override_of_one_layer_leaves_another_layer_failing`.

Test setup: appkit's `GitFixture` (a tmp git repository with a bare `origin`) and `FakeRunner` (real git, faked `gh`). Fixtures that run `Stamp` write `lib/rubocop/eirvandelden/version.rb`; only `release_flow_test.rb` also writes a minimal `Gemfile.lock` with the gem's `PATH` and `CHECKSUMS` lines. `rules_test.rb` calls `Rule#findings` with before and after text, and needs no git, except `test_an_override_of_one_layer_leaves_another_layer_failing`, which builds a `Verdict` from `Findings` directly. `stamp_test.rb` works in a `Dir.mktmpdir`. No network.

---
Domain skills applied: software-design, glossary, diagrams, dependencies (no new gem), ruby-style, rails-testing (Minitest conventions).

## Critique

### Round 1 (claude -p --model opus)

- The `1.0.0` tag on `9a8da27` lacks the Ruby 4.0 floor, the nested test/spec skip and the RuboCop 1.92 floor that its section lists, and sits off `main`'s first-parent line → fixed (Etienne chose `32d259f` for `1.0.0` and `9497aa0` for `0.1.0`; the RuboCop 1.92 line moves into the major fragment with its own Upgrading step)
- Nothing proves a stale `PATH` line fails CI, and the frozen-mode check does not test what CI runs → fixed (a scratch test showed a plain `bundle exec` re-resolves and passes while frozen mode fails; Etienne chose to stamp the lockfile in the release commit and leave `ci.yml` unchanged)
- The new `ci.yml` loses setup-rv's gem cache → fixed (`ci.yml` no longer changes)
- `bundle lock` would touch two lockfile lines and may add platforms and checksums → fixed (no `bundle lock`; `Stamp.write_lockfile` rewrites exactly the two `rubocop-eirvandelden` version lines)
- The lockfile drift returns after every release and clashes with playbook rule 21 → fixed (the release commit keeps the lockfile in step, so no drift exists)
- Order step 1 opens an editor because `tag.gpgsign=true` → fixed (`git tag --no-sign`)
- Step 1 pushes tags to every consumer before review → fixed (tags stay local until the last step, at delivery)
- Keeping `require "digest"` buys nothing → fixed (dropped)
  - Superseded on 2026-12-20: the surface check's `Parsers.template_files` needs `digest`, and `script/semver.rb` is now byte-identical to appkit.
- The line-length risk and the wrap decision are moot (zero offenses measured) → fixed (both removed)
- The test port needs more substitutions than the plan names → fixed (`## Design decisions` lists every deviation)
  - Superseded on 2026-12-20: the tests are now copied byte for byte as `ActiveSupport::TestCase`, so the `Minitest::Test` substitutions are gone.
- The Proof misses the major tag of criterion 1 and the nothing-published part of criterion 4 → fixed (added `test_the_moving_major_tag_follows_the_newest_release`; criterion 4 is proven by appkit's `test_a_bad_fragment_fails_before_anything_is_written`)
- `gemspec_test` depends on the working directory → fixed (noted under `## Design decisions`; the glob line stays untouched)

### Round 2 (claude -p --model opus)

- A removed runtime dependency reads minor, yet the gem bundles the cop gems, so dropping one breaks consumers' lint → fixed (the `gemspec` rule is major for added, removed and changed; the test is `test_removing_a_runtime_dependency_is_major`; named as a difference from appkit under `## Design decisions`)
- `check_test.rb` passes through the `unparsed:yaml` path, because `"class CreateThings; end"` is not a YAML mapping → fixed (the three fixture writes become a real `Style/Foo: Enabled: true` block; listed as a deviation)
- The history replay covers 9 of 17 first-parent commits and calls `a168e3d` a floor raise, though it lowers Ruby to `>= 3.4` → fixed (replayed all 17 commits with the final design on 2026-12-20; the Proof check names the expected level of each; `a168e3d` and `b9885e7` are named as the known false positives)
- `Rule::ALL.replace(ALL)` is missing from the `rules.rb` design → fixed (added to the Signatures, and `test_rule_all_holds_the_layer_and_gemspec_rules` asserts on `Semver::Rule::ALL`)
- One `config` override silences every config finding in all four layers → fixed (one rule per layer, ids `default`, `rails`, `rspec`, `capybara`; `test_every_config_layer_has_exactly_one_rule` and `test_an_override_of_one_layer_leaves_another_layer_failing`)
- A new layer file and a new cop added off with other settings read major, though they are opt-in → fixed (both named as known false positives in Risks and in `changelog.d/README.md`, with the override to use)
- The constraint's deviation wording is wider than the campaign's, and the `cmp` check covers only `script/` and the workflows → fixed (the constraint now matches the campaign and names `## Design decisions` as the authority; the check compares `test/semver/` too and the file lists in both directions)
- `Stamp.write_lockfile` raising on a missing lockfile forces fixture lines into three copied test files → fixed (it skips a missing `Gemfile.lock` and raises only when the file lacks the gem's line; only `release_flow_test.rb` keeps a lockfile fixture, for criterion 1; `test_write_lockfile_skips_a_missing_lockfile` added)
- `gemspec_floors` should reuse appkit's parser → dismissed: the design already merges `Parsers.gemspec_runtime` with one `required_ruby_version` fact; the Signatures comment now says so
- The `1.0.0` section lacks the Rails layer move of `b57f07c` → fixed (one line added to `## 1.0.0` under `## Files that change`, confirmed against `git show b57f07c`)
