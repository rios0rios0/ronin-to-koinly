# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

This file is not edited by hand. Every change writes its own fragment under
`.changes/unreleased/` with [chlog](https://github.com/luizjhonata/chlog), and a release compiles
the pending fragments into a version section here — so two branches each adding an entry no
longer touch the same lines, and a rebase that used to conflict on this file now conflicts on
nothing.

When a new release is proposed:

1. Create a new branch `bump/x.x.x` (this isn't a long-lived branch!!!);
2. The fragments pending under `.changes/unreleased/` are compiled into a version section by `chlog batch auto && chlog merge` (AutoBump does this for you — it reads the fragments directly);
3. Open a Pull Request with the bump version changes targeting the `main` branch;
4. When the Pull Request is merged, a new Git tag must be created using [GitHub environment](https://github.com/rios0rios0/ronin-to-koinly/tags).

Releases to productive environments should run from a tagged version.
Exceptions are acceptable depending on the circumstances (critical bug fixes that can be cherry-picked, etc.).

## [Unreleased]

## [0.4.0] - 2026-12-23

### Added

- added `.github/CODEOWNERS` naming `@rios0rios0` the code owner of every path, so the code-owner review the default branch requires needs the owner's approval
- added the `id-token: write` and `attestations: write` grants to the CI/CD workflow, so the shared Go binary pipeline attests the build provenance of each release's archives with GitHub artifact attestations, verifiable with `gh attestation verify <archive> --repo rios0rios0/ronin-to-koinly --signer-workflow rios0rios0/pipelines/.github/workflows/go-binary.yaml`

## [0.3.12] - 2026-12-16

### Changed

- changed the Go module `golang.org/x/net` from `v0.63.0` to `v0.65.0`
- changed the Go version from `1.27.4` to `1.27.5`

## [0.3.11] - 2026-12-09

### Changed

- refreshed `AGENTS.md`, `.github/copilot-instructions.md`, and `README.md` to state that the API response is not unmarshalled yet, so the CSV contains only the header row
- trimmed generic Go commands and the pinned `resty` version from `.github/copilot-instructions.md`, and removed Python and JavaScript asides from `.github/skills/code-review/SKILL.md`
- updated the shared ignore rules of `rios0rios0/pipelines` in `.gitignore`

## [0.3.10] - 2026-11-25

### Changed

- changed the Go module `golang.org/x/net` from `v0.62.0` to `v0.63.0`

## [0.3.9] - 2026-11-16

### Changed

- changed the Go version from `1.27.3` to `1.27.4`

## [0.3.8] - 2026-11-04

### Changed

- changed the Go module `golang.org/x/net` from `v0.61.0` to `v0.62.0`
- moved the agent instructions from `CLAUDE.md` to `AGENTS.md`, keeping a `CLAUDE.md` that imports it, and pointed the `code-review` skill and `.github/copilot-instructions.md` at `AGENTS.md`
- refreshed `AGENTS.md`, `.github/copilot-instructions.md`, `README.md`, and `CONTRIBUTING.md` to build from `./cmd/ronin-to-koinly`, require Go `1.27`, and note that the shared makefile targets need the pipelines checkout

## [0.3.7] - 2026-10-21

### Changed

- changed the Go version from `1.27.2` to `1.27.3`

## [0.3.6] - 2026-10-14

### Changed

- changed the Go module `golang.org/x/net` from `v0.59.0` to `v0.61.0`
- changed the Go version from `1.27.1` to `1.27.2`

## [0.3.5] - 2026-10-07

### Changed

- changed `.gitignore` to carry the block `make gitignore` generates from the shared pipeline, so the reports `make sast` writes under `reports/`, the CodeQL database a failed scan leaves behind and the other files the pipeline writes into the working tree are ignored instead of waiting to be committed

## [0.3.4] - 2026-09-09

### Changed

- changed the Go module dependencies to their latest versions

## [0.3.3] - 2026-09-08

### Changed

- changed both `chlog new` examples in the AI-assistant instruction block of `CLAUDE.md` and `.github/copilot-instructions.md` to `--body '<past-tense description>'`: changelog bodies here are written in simple past tense, and the body is single-quoted because it carries backticks that a double-quoted shell argument would command-substitute, and added the line telling the reader to write an apostrophe inside the single-quoted body as `'\''`, since bodies here carry possessives, and switched the 5 other hand-written `chlog new` examples in `.github/copilot-instructions.md`, `CONTRIBUTING.md`, `.github/pull_request_template.md`, `.github/pull_request_template/default.md`, and `.github/skills/code-review/SKILL.md` to the same single-quoted body argument

## [0.3.2] - 2026-09-02

### Changed

- changed the Go version to `1.27.1` and updated all module dependencies

## [0.3.1] - 2026-09-01

### Changed

- refreshed `CLAUDE.md` and `.github/copilot-instructions.md` to document the `claude-review.yaml` and `claude-mention.yaml` CI workflows

## [0.3.0] - 2026-08-28

### Added

- added the Claude automated code review and `@claude` mention responder workflows, `claude-review.yaml` and `claude-mention.yaml`, matching the `reusable-claude-review.yaml` / `reusable-claude-mention.yaml` definitions they call in `rios0rios0/pipelines`, authenticating with the `CLAUDE_CODE_OAUTH_TOKEN` secret

### Fixed

- restored the `.changes/unreleased/` directory with a `.gitkeep`, so the release tooling keeps recognising this project as [chlog](https://github.com/luizjhonata/chlog)-based after a release consumes the last fragment. Git tracks files rather than directories, so the bump commit that removed the final fragment removed the directory too, and the next run read the empty `[Unreleased]` section as "nothing to release"
- restored the `id-token: write` permission on both Claude workflow callers. Without it the caller grants less than the reusable workflow declares, which GitHub rejects before the job starts -- runs ended in `startup_failure`. The action needs the scope because `setupGitHubToken()` exchanges a GitHub OIDC token for the GitHub App token it posts with, unless a `github_token` is passed explicitly.

### Removed

- removed the unused `id-token: write` permission from the Claude workflow callers, and changed `claude-review.yaml`'s display name to `Claude Review` so it matches its file name and its `Claude Mention` sibling. `anthropics/claude-code-action` needs `id-token: write` only for workload identity federation or the Bedrock / Vertex / Foundry OIDC paths; these authenticate with `claude_code_oauth_token`, so the scope allowed minting OIDC tokens for any audience without ever being used.

## [0.2.0] - 2026-08-26

### Added

- added a tailored `code-review` skill under `.github/skills/` so GitHub Copilot reviews changes against the [rios0rios0/guide](https://github.com/rios0rios0/guide/wiki) standards and this repository's own load-bearing invariants

### Changed

- changed the changelog to [chlog](https://github.com/luizjhonata/chlog) fragments: a change now writes its own YAML file under `.changes/unreleased/` through `chlog new --kind <Kind> --body "..."`, and `CHANGELOG.md` is GENERATED from them at release time by `chlog batch auto && chlog merge`. That is the one thing a single shared file cannot do — two branches each adding an entry no longer touch the same lines, so a rebase that used to conflict on `CHANGELOG.md` now conflicts on nothing. The `[Unreleased]` section was empty, so nothing had to be carried across. AutoBump already reads the fragments directly, so the release flow is unchanged.

### Fixed

- corrected the contributor documentation: the prerequisites now state Go 1.27+ to match `go.mod`, and the pull request checklist asks for `make test` instead of `go test`, since quality gates always run through the shared Makefile targets
- fixed the `main` pipeline, which every repository's `sast:gitleaks` job had been failing since the code-review skill landed: the skill's own security bullet listed credential prefixes verbatim to warn against writing them, and the scanner's second pass matches those prefixes on their own, so the warning tripped the rule it was describing. The bullet now names the vendors instead, and the commit that carried the original wording is allowlisted by fingerprint in `.gitleaksignore`, because the scan walks the whole history reachable from `HEAD` and no edit at the tip can clear a past commit. No credential was ever committed.

## [0.1.12] - 2026-08-24

### Changed

- changed the Go version to `1.27.0` and updated all module dependencies
- refreshed `CLAUDE.md` and `.github/copilot-instructions.md` to require Go 1.27+

## [0.1.11] - 2026-08-15

### Changed

- changed the Go version to `1.26.6` and updated all module dependencies

## [0.1.10] - 2026-08-13

### Changed

- changed the Go module dependencies to their latest versions

## [0.1.9] - 2026-07-10

### Changed

- changed the Go module dependencies to their latest versions
- changed the Go version to `1.26.5` and updated all module dependencies

## [0.1.8] - 2026-06-18

### Changed

- changed the Go module dependencies to their latest versions

## [0.1.7] - 2026-06-03

### Changed

- changed the Go version to `1.26.4` and updated all module dependencies
- refreshed `CLAUDE.md` to drop the hard-coded version reference that drifts every release

## [0.1.6] - 2026-05-25

### Changed

- refreshed `CLAUDE.md` to correct the version reference from v0.1.3 to v0.1.5

## [0.1.5] - 2026-05-22

### Changed

- changed the Go module dependencies to their latest versions

## [0.1.4] - 2026-05-19

### Changed

- changed the Go module dependencies to their latest versions
- refreshed `CLAUDE.md` to correct the version reference from v0.1.1 to v0.1.3

## [0.1.3] - 2026-05-08

### Changed

- changed the Go version to `1.26.3` and updated all module dependencies

## [0.1.2] - 2026-04-28

### Changed

- refreshed `.github/copilot-instructions.md` to fix incorrect file paths, add Makefile build targets, correct the repository structure, and remove a false claim about csv struct tags
- refreshed `CLAUDE.md` to correct the version reference from v0.1.0 to v0.1.1

## [0.1.1] - 2026-04-15

### Changed

- changed the Go version to `1.26.2` and updated all module dependencies

## [0.1.0] - 2026-03-12

### Added

- added GitHub Actions workflow for CI/CD pipeline

### Changed

- changed the Go version to `1.26.1` and updated all module dependencies

