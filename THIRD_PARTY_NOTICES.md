# Third-party notices

Runtime and test integration uses `github.com/jackc/pgx/v5` under the MIT
license. Its transitive modules and exact checksums are pinned by `go.mod` and
`go.sum`.

The package integrates the MIT-licensed owned modules `calendar`,
`temporal`, `clock`, `wire` and `validation` at pinned versions; `config` is
required only by tests. These modules retain their own copyright notices.

Quality tools are pinned in `tools/go.mod` and run by `scripts/check.sh` but
are not linked into the library. Their respective upstream licenses apply:
glippy, govulncheck, gosec, gitleaks and apidiff.

Run `go list -m all` for the complete resolved module list before redistribution.
