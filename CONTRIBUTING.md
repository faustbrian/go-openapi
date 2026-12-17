# Contributing

## Before Editing

1. Read [`AGENTS.md`](AGENTS.md) and the affected module's docs.
2. Run the standalone Go baseline below.
3. Identify direct consumers of any changed public contract.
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
[specification governance contract](AGENTS.md#design) and the
[specification decision register](docs/specification-decisions.md), update
the affected stable decision entries, and complete the Specification Decisions
section of the pull request template. An unresolved interpretation or stale
source pin is release-blocking; peer behavior cannot silently select policy.

Explicit full and release mutation gates must finish with zero surviving viable
mutants. Local mutation is optional, not a universal contribution prerequisite.

Do not add permanent replacements, machine-specific
paths, bypass flags, broad mutation exclusions, or aggregate quality metrics
that hide a failing package.

## Verification

`scripts/check.sh` runs the same checks as CI: `go vet`, `go test -race`, the
glippy lint configured in `.glippy.toml`, govulncheck and gosec. Tool versions
are pinned in `tools/go.mod`, so the Go toolchain is the only prerequisite.
Run one step with `scripts/check.sh test` (or `vet`, `lint`, `vuln`, `gosec`).
`API_BASE=<commit> scripts/check.sh api` fails on incompatible API changes
since that commit; CI runs it against the pull request's base.

Use the declared Go 1.27.2 producer; module minima remain Go 1.27.0. Both
modules have no services or test/build tags. The `interoperability` module is
not API-compared because it is not releasable. Untagged tests run
deterministic fuzz seeds and saved corpus regressions, not active exploration
or the explicit `publicinterop` corpus.

CI also runs conformance (specification extraction, model generation with a
generated-file drift check, and offline provenance), candidate interoperability
plus the `publicinterop` public-description corpus, and a 1,000-execution fuzz
smoke for each of the 27 native fuzz targets. The isolated interoperability
module retains its pinned independent graph and public-proxy requirements;
public-description qualification requires network access, and a local pass does
not prove public library publication. Short active exploration selects one
target:

```bash
GOMAXPROCS=2 GOWORK=off go test -run '^$' -fuzz '^FuzzJSONParserDeterminism$' -fuzztime=2s -parallel=1 -timeout=2m ./parse
```

The [current gate guide](docs/reference.md#development-gates) lists the
package-owned operations. Report every unavailable or failing required command;
do not describe partial results as release-ready.

glippy accepts the existing findings recorded in each module's `.glippy-baseline.json`; new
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
