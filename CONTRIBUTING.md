# Contributing

## Before Editing

1. Read [`AGENTS.md`](AGENTS.md) and the affected module's docs.
2. Run standalone `go test ./...` or a focused affected-package test.
3. Identify direct consumers when changing a public contract.
4. Preserve unrelated work and generated/corpus provenance.

## Changes

Keep commits focused and conventional. Update every affected changelog with
the behavior and migration impact. Public API changes require compatibility
evidence and documentation. Specification behavior requires a decision record,
fixture coverage, and interoperability evidence.

New direct dependencies and dependency updates must follow the
[dependency governance policy](AGENTS.md#dependencies-and-supply-chain). Package-local
update bots are forbidden; the root policy owns every module and action update.

Specification-backed changes must follow the
[specification governance contract](AGENTS.md#design), update
the affected stable decision entries, and complete the Specification Decisions
section of the pull request template. An unresolved interpretation or stale
source pin is release-blocking; peer behavior cannot silently select policy.

Mutation testing is optional and local, not a required PR status.

Do not add package-local workflows, permanent replacements, machine-specific
paths, bypass flags, broad mutation exclusions, or aggregate quality metrics
that hide a failing package.

## Verification

Use the Go version in `.go-version` for development and CI; the module minimum
remains Go 1.27.0. Standalone `go test ./...` runs deterministic tests, fuzz
seeds and saved corpus regressions without sibling checkouts. It does not
actively explore new fuzz inputs. Untagged Go tests exclude live PostgreSQL
integration.

`scripts/check.sh` runs the same checks as CI: `go vet`, `go test -race`, the
glippy lint configured in `.glippy.toml`, govulncheck and gosec. `go vet` and
`go test` use the `integration` build tag. Tool versions are pinned in
`tools/go.mod`, so the Go toolchain is the only prerequisite. Run one step with
`scripts/check.sh test` (or `vet`, `lint`, `vuln`, `gosec`).
`API_BASE=<commit> scripts/check.sh api` fails on incompatible API changes
since that commit; CI runs it against the pull request's base. CI provides a
PostgreSQL service for the live test and runs a 10000-iteration fuzz smoke for
each fuzz target.

Select one target for short active exploration:

```bash
GOMAXPROCS=2 go test -run '^$' -fuzz '^FuzzLocalResolution$' -fuzztime=2s -parallel=1 -timeout=2m .
```

Timezone, DST/fold, overnight, composition and search changes retain affected
boundary and differential assertions. PostgreSQL codec or persistence changes
also require a disposable database and tagged live round-trip checks:

```bash
POSTGRES_URL='<disposable test database URL>' go test -tags=integration -count=1 -timeout=2m ./postgres
```

The adapters remain packages in this module; preserve their API identity
checks along with affected direct consumers. Report unavailable, skipped and
failed checks honestly; local tests are not live-database, hosted-CI or
public-release qualification.

glippy accepts the existing findings recorded in `.glippy-baseline.json`; new
findings fail. Fix a finding, or suppress it inline with
`//glippy:ignore <rule> <reason>`. Regenerate the baseline after fixing
findings with:

```bash
GOWORK=off go tool -modfile=tools/go.mod glippy lint --config=.glippy.toml --generate-baseline=.glippy-baseline.json ./...
```

Secret scanning runs gitleaks with `.gitleaks.toml`. Reviewed false positives
go in `.gitleaksignore` as exact finding fingerprints.

## Adding A Module

Follow [repository structure policy](AGENTS.md#repository-structure). New modules
require an explicit purpose, ownership boundary, dependency review, full
quality gates, documentation, changelog, license, security policy and
compatibility plan.
