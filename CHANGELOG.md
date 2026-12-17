# Changelog

## Unreleased

- Preserve opaque specification-extension data during Reference Object
  dereferencing, including nested reference-shaped fields in Responses
  extensions. Real x-named component entries still resolve; traversal limits
  remain enforced and no external resolution is enabled implicitly.
- Validate OpenAPI 3.2.0 documents against the corrected 2026-11-12 published
  schema instead of 2025-11-23. Documents that earlier releases accepted now
  fail validation when a Media Type Object has `description`, which 3.2.0 does
  not define, or when a header parameter name or a Response or Encoding
  `headers` key is not an RFC 9110 token. Remove or rename those fields, for
  example to an `x-` extension. OpenAPI 3.1 validation is unchanged, and an
  omitted 3.2 `jsonSchemaDialect` still defaults to the OPENAPI-DEC-001
  dialect, not the newer default the 2026-11-12 schema annotates.
  The schema also applies the path-parameter name rule `^[^{}]+$` to
  `content`-based path parameters (upstream 00e9e33), so a
  `components.parameters` entry with `in: path` and a brace-containing name
  now gets `openapi.document.pattern` even when nothing references it.
- OPENAPI-DEC-011 sha256:968315b0fc7a07942d41f35c0b9853f31c40ca86e37fa4c334164da2e554f14a

### Changed

- Run CI with this repository's own `scripts/check.sh` and standard tools
  pinned in `tools/go.mod`: `go vet`, race-enabled tests, glippy, govulncheck,
  gosec, gitleaks and apidiff, plus the existing conformance and
  interoperability checks. The repository no longer depends on
  go-library-tools; `.golib.yaml`, `modules.json`, `packages.json`, the
  Makefiles, the cspell setup, the API text baselines and the `.verification`
  evidence are removed.

## 2.1.0 - 2026-10-22

### Changed

- Publish the current source and documentation with a fresh immutable tag.
- Build with Go 1.27.3 to address GO-2026-6809 in `crypto/x509`.
  Consumers should use Go 1.27.3 or newer.

## 2.0.2 - 2026-10-14

### Fixed

- Propagate JSON representation failures from embedded expressions and RFC 9264
  link validation instead of silently losing values or accepting unrepresentable
  input. Failed expression and link serialization return no partial output.
- Apply context anchors to all links regardless of member order, while preserving
  emitted link order and rejecting invalid anchors before output.

### Changed

- Adopt pinned shared supply-chain verification and strict source-documentation
  checks, and make standalone adoption and package ownership guidance explicit.

- Document parser admission/cancellation and diagnostic privacy, shallow generic
  container ownership, post-collection validation output caps, partial writer
  output, and expression/link representation admission. Regenerate
  versioned model comments from the genuine producer with the repository-root
  recipe and clarify typed shape checks versus document validity.

- Adopt published OpenAPI v2.0.0 and JSON Schema v2.0.0 in the maintained
  interoperability harness. Keep peer versions and historical observations
  unchanged; candidate checks no longer rewrite owned import paths.

### Security

- Clarify the affected v1.0.0 security evaluator, the fixed v2.0.0 import path
  and temporary caller-owned resource admission and full-validation mitigation.
  Continued v1 report triage does not claim a published v1 fix.

## 2.0.1 - 2026-10-12

### Fixed

- Retain the full upstream license and attribution for the imported JSON Schema
  draft-04 artifact. Schema contents and runtime behavior are unchanged;
  redistributors must preserve the applicable upstream notice alongside source
  or binaries containing the schema, rather than relying on the root MIT license.

## 2.0.0 - 2026-10-08

### Security

- Bound requirement and credential scheme/scope label bytes at independent
  inclusive 1 MiB totals and apply scheme/scope counts independently to each
  input domain. Admit collection lengths before copying, validate all
  requirements before success, and reuse one call-local credential index.
  Anonymous requirements skip irrelevant credentials; oversized credential
  sets and labels now fail closed with `security.ErrLimitExceeded`.

- Provide direct private vulnerability-reporting and public support routes,
  with GitHub Discussions enabled for adoption questions.

### Changed

- Adopt Kin 0.149.0 in the isolated interoperability harness, including its
  OpenAPI 3.1 boolean-schema support and jsonschema/v6 6.0.3 dependency.
  Refresh the observed matrix and retain rich JSON/YAML document semantics,
  boolean values, and external-reference isolation through reload. Keep
  historical observations attributed and the root runtime graph unchanged.

- Adopt Loads 0.25.3 in the isolated interoperability harness and YAML 3.0.5
  in the root parser/serializer graph. Preserve observed peer outcomes and
  rich Swagger data through reload; remove the obsolete root YAML dependency
  test graph while retaining the separately maintained published-v1 harness.

- Update the isolated interoperability peer to libopenapi 0.41.2 and its
  Apache-2.0 YAML implementation. Refresh the current observed matrix and
  characterize JSON/YAML semantic round trips without changing the root
  runtime parser API. Keep historical observations version-attributed and
  the published-v1 harness separate from candidate-v2 verification.
- Advance the root YAML dependency-test graph to the reviewed 2020 check.v1
  pin and its graph-only support packages; runtime suppliers are unchanged.

- Adopt public JSON Schema v2.0.0 in the planned OpenAPI v2 release. Schema,
  result, resource-loader, keyword-compiler and document-limit types now use
  the JSON Schema `/v2` identities. Standard Unicode property expressions
  are supported and nonstandard expressions are rejected; review stored
  patterns when migrating. Explicit format assertions use the corrected
  URI-template modifier grammar. The historical interoperability harness
  remains on public v1 until OpenAPI v2 is published.

- Prepare the v2 module path `github.com/faustbrian/go-openapi/v2` for the
  Go 1.27.0 minimum. Migrate root and subpackage imports to `/v2`; document
  semantics and exported declarations remain unchanged by this migration.

- Reduce JSON serialization allocations for member names and string values
  while preserving standard JSON escaping, output order, and resource limits.

- Require Go 1.27.0 and use it for development, CI, and benchmark verification.

- Complete the consumer documentation entry point with lifecycle, package,
  construction, ownership, error, cancellation, resource, support, and
  troubleshooting navigation.

- Mark the Go 1.26.5 benchmark capture as historical evidence and correct the
  root-versus-nested module tag policy without changing runtime behavior.

- Publish truthful in-progress cohesion delivery metadata and a direct
  non-releasable interoperability-harness entry point.

- Advance README and catalog navigation to the immutable v1.4.0 ecosystem
  index and its Protocols and descriptions family guidance.

- Adopt the checksum-verified `go-library-tools` v1.4.0 CLI and immutable
  reusable workflow so specification monitoring uses the stable descriptive
  request profile and public-first module resolution.

- Publish complete schema-v2 cohesion metadata and versioned Golib ecosystem
  navigation for the public OpenAPI module while retaining the isolated
  interoperability harness in the engineering inventory.

- Adopt the checksum-verified `go-library-tools` v1.3.0 CLI, add the local
  `make cohesion` validation entry point, and pin reusable-workflow cohesion
  enforcement to its final immutable revision.

- Adopt the checksum-pinned `go-library-tools` v1.2.0 contract and immutable
  `1f9629e5f27418600460b55a50a5b2fc81697fab` workflow while keeping OpenAPI
  conformance, interoperability, performance, and verification evidence owned
  by this repository.

### Specification Decisions

- Record RFC 9110 Erratum 9162 as behavior-neutral for HTTP reference
  representation selection, with no decision or conformance-binding changes.

- Publish the [machine-validated decision register](docs/specification-decisions.md),
  conformance bindings, authority monitoring, and append-only history for the
  complete initial OpenAPI inventory.
- OPENAPI-DEC-001 sha256:945adbbdc8784d078c0c92f18e25f09335b55c60f4dabc6c4cd892c4edf8e227
- OPENAPI-DEC-002 sha256:7a6781bcac02f255551644969f0b53310bddcb9c417eaaf7062ecb0eb421a193
- OPENAPI-DEC-003 sha256:132533579e14d96eccffbf6c9456d1a9e36d895effb2b977d4deffdfa7e11e22
- OPENAPI-DEC-004 sha256:3412d17f04d660cadf876062ff3f677531a6e928d81ebf6e98926f74ef9a5525
- OPENAPI-DEC-005 sha256:457129d9ab2d52e90b4f2dff335b8cc3d0faeee8dc104f0e78820ab8b7d0b2da
- OPENAPI-DEC-006 sha256:e0f1f7cd1e4806a30399749f079f3700530c70f8ef8bf86e6ef9292457154b70
- OPENAPI-DEC-007 sha256:514cb9989d61158bfb863b9537ae21a2f8a8682ce5baf3274b220ab500a9fbed
- OPENAPI-DEC-008 sha256:cc10809f406b12336deb53537ad9146ba71ac98c6962779c229dc203c501e018
- OPENAPI-DEC-009 sha256:962eee676c2080c6558e03d53fe08911ab6cc2e9de353428f7f4cef6659bc300
- OPENAPI-DEC-010 sha256:192a09d27fcf47ca576b13c537c30266880ca4298db996e400c41f3ffbec96af

- Keep raw peer fixtures within the catalogued non-specification harness and
  publish decision-attributed differential evidence from the root module.
- OPENAPI-DEC-001 sha256:5c40c0ec0ffe030e87f0946157b1670dd6e681cafbd4583386df669894d39882
- OPENAPI-DEC-004 sha256:c38e2c7b778c8636f4ed8c9b7231a1049cfac29859a655b5c7011d44159bd1e9
- OPENAPI-DEC-006 sha256:df83163cb3d52899abcdfcfcd95245e3ea9914b41401ef552eb6dc8812ded7bb
- OPENAPI-DEC-010 sha256:cfd3ed8d4b897ba39715ecd061f875b6d5da62eb87aab1a017de8e9f79fb37a7

### Documentation

- Replace the archived monorepo and transient audit entry points with a concise
  standalone README and organized documentation index.

### Fixed

- Bind the interoperability harness's OpenAPI self-dependency to its
  checksum-authenticated public module archive so clean test consumers can
  resolve the stable release.

- Bind the JSON Schema dependency to its checksum-authenticated public module
  archive so clean consumers can resolve the stable release.

- Use deterministic execution-count fuzz budgets so Go runtime deadline
  scheduling cannot make otherwise successful fuzz campaigns fail in CI.

- Run allocation budgets with the supported Go toolchain so newer local
  compiler allocation changes do not invalidate release evidence.

- Keep canonical specification decision digest records while excluding their
  exact non-secret line shape from secret scanning.

- Expose the isolated interoperability runner to standard module gates instead
  of hiding the complete harness behind an obsolete build constraint.

- Confine interoperability fixture reads to the repository root and reject
  traversal, symlink escapes, and inputs larger than 16 MiB.

- Resolve current-source rehearsal archives through task-owned module files so
  immutable public checksums remain valid during CodeQL builds.

- Keep CodeQL builds directly traceable while applying current-source checksum
  isolation, preventing analysis from falling back to the full repository gate.

- Run HTTP resolver error-path assertions serially so failures terminate
  promptly without waiting on unrelated parallel server fixtures.

- Keep package-specific generation, provenance, and dependency checks on the
  standalone package makefile instead of recursing into the minimal root
  orchestration makefile.

## 1.0.0 - 2026-08-25

### Fixed

- Resolve canonical owned-module archives while constructing the temporary
  historical API baseline so stale unpublished checksums cannot mask actual
  compatibility results.

### Changed

- Upgrade the network stack and `kin-openapi` interoperability dependency to
  current security-fixed releases.

- Exclude intentional nested modules from root local-proxy archives so local,
  bootstrap, CI, and public module checksums describe the same source
  boundary.

- Track the pinned documentation-tool lockfile so clean CI checkouts install
  the exact validated cspell dependency.

- Reconcile standalone dependency checksums against deterministic current
  module archives so CI, local verification, and release consumers resolve
  identical content.

- Harden standalone documentation validation with deterministic spelling and
  link checks, package-specific documentation gates, and repository-local
  contributor guidance.

### Fixed

- Keep OpenAPI 3 documents valid when downgrading to Swagger 2.0 by removing
  empty or unavailable request-body references, flattening reusable aliases,
  adding required body schemas and response descriptions, discarding response
  fields Swagger cannot represent, and reporting incompatible media types.
- Make dependency-audit subprocesses consume the repository's task-owned
  isolated module file without exposing environment-derived command arguments.
- Validate Linkset anchor and relation schemas independently so randomized map
  iteration cannot skip an explicit relation.

### Documentation

### Changed

- Publish the module from its standalone `github.com/faustbrian/go-openapi` identity while preserving its documented API and behavior.
- Normalize the existing accepted-erratum, HTTP representation, and strict
  JSON parser decisions into the auditable specification-decision contract.
- Record the existing version, reference, path, callback, webhook, extension,
  parameter, security, server, and YAML interpretation policies in that
  decision contract.
- Preserve operation-diff traversal, limit propagation, and `Unknown`
  classifications when callbacks, request bodies, responses, links, security
  schemes, or media schemas contain unresolved or malformed references.
- Keep Swagger 2.0 component conflicts at the opaque root boundary and skip
  malformed one-sided OpenAPI component registries without hiding later valid
  component collisions.
- Delegate local mutation checks to the canonical exact-100 repository runner
  and remove package, timeout, integration, and exclusion overrides.
- Require owned sibling modules at local `v0.0.0`; clean external consumers
  pin each module to an exact main pseudo-version.

- Execute API compatibility tooling against isolated historical and current
  module graphs so owned dependency source changes cannot conflict with release
  checksums.
- Bound fuzz worker parallelism independently of host CPU count so the full
  repository matrix preserves per-input deadlines under contention.
- Normalized standalone module metadata against the canonical owned dependency
  graph, including complete checksums for clean consumer resolution.
- Run the existing specification checks through the repository's attributable
  conformance gate.
- Use the repository-pinned current `apidiff` revision for historical API
  compatibility comparisons.

### Security

- Parse JSON Pointer array indices directly at the platform integer width,
  avoiding narrowing conversions from untrusted tokens.
- Apply the exact public GitHub specification-fixture secret-scan exclusion
  from both repository-root and isolated module scans.
- Reject remote reference responses whose explicit `Content-Type` is not a
  supported JSON or YAML media type, even when the URL has a recognized file
  extension.
- Deny every IANA special-purpose IPv4 and IPv6 range in the HTTP resolver
  unless a caller explicitly authorizes the range.
- Reject unpaired UTF-16 surrogate escapes in strict JSON input instead of
  silently replacing them with U+FFFD.
- Redact remote reference paths and underlying transport details from HTTP
  resolver access errors.
- Redact filesystem paths and underlying operating-system details from file
  resolver access errors.
- Enforce parameter item limits before allocating or decoding over-budget
  OpenAPI and Swagger collections.
- Reject `math.MaxInt64` parser byte limits instead of overflowing the
  limit-detection sentinel.
- Reject over-depth JSON Pointer fragments before allocating or decoding their
  tokens.
- Redact base URI, requested URI, anchor names, and explicit resolver details
  from reference resolution errors while preserving error classification.
- Enforce anchor, reference-inventory, bundle, and dereference node and depth
  budgets before copying children from wide semantic values.
- Enforce composition semantic-node and depth budgets before copying children
  during rewriting and equality comparison.
- Enforce diff input and resolved-reference traversal budgets before copying
  children from wide semantic values.
- Enforce validation document node and depth budgets before copying children
  from wide semantic values.
- Enforce JSON and YAML serialization node and depth budgets before copying
  children from wide semantic values.
- Add bounded Schema Object compiler traversal and reject wide or deep schemas
  before copying semantic children.
- Enforce the conversion root-member budget before copying wide document roots.
- Deduplicate concurrent JSON Schema dialect engine construction so one
  compiler cannot repeat the same external load and compilation work.
- Redact caller-controlled JSON Schema dialect, URI, vocabulary, keyword, and
  loader details from compiler errors while preserving classification.
- Reject oversized or concatenated provenance and conformance manifests, and
  oversized model-generation field inventories, before expensive decoding.
- Observe context cancellation while the YAML decoder constructs its syntax
  tree and at every document boundary.

### Tooling

- Exercise every OpenAPI and Swagger validator branch with mutation-effective
  assertions, including malformed collections, external references, callbacks,
  security requirements, and dialect-specific schema behavior.
- Verify composition fallback, resource accounting, conflict traversal,
  reference rewriting, and null comparison semantics against every viable
  mutation.
- Make supported conversion source dialects explicit and verify OpenAPI 3.2
  media indexing and example-member traversal under mutation.
- Preserve OpenAPI 3.0 schema and media traversal after skipped or malformed
  members, with explicit defensive branches for malformed object shapes.
- Preserve OpenAPI 3.1 downgrade traversal after removed schema, XML,
  discriminator, security, and type-array members.
- Preserve Swagger upgrade traversal after skipped root, path, parameter,
  reusable component, scheme, and OAuth members.
- Preserve Swagger downgrade traversal after discarded parameters, request
  bodies, path fields, media types, security schemes, and schema keywords.
- Verify operation diff traversal across mixed skipped, equal, changed,
  removed, and added security, metadata, operation, and parameter entries.
- Verify every relative, absolute, fragment, and URI-shaped discriminator
  mapping target independently.
- Terminate literal-only runtime-expression templates directly and defer
  malformed nested expressions to the normative expression parser.
- Cover the unsupported Swagger 2.0 API-key cookie location explicitly in the
  downgrade decision matrix.
- Reject mutation reports containing timed-out or skipped mutants instead of
  accepting aggregate percentages alone.
- Exercise every production package in the scheduled mutation matrix,
  including command packages in integration mode.
- Include dereferencing and lossy cross-version conversions in the standard
  fuzz gate instead of leaving their existing fuzzers dormant.
- Add bounded Schema Object, document-validation, and JSON/YAML serialization
  fuzz targets to the standard adversarial gate.
- Fuzz server-sent event parsing and the mutation-report CLI decoder, and
  redact unknown mutant status text from gate errors.
- Reconcile prerelease documentation with the complete normative ledger and
  enforced 100% production statement coverage.
- Require source, revision or retrieval date, and license provenance for every
  official artifact group checked by the provenance gate.
- Allow the API compatibility gate to run on an initial repository commit while
  preserving strict validation for explicit baseline references.
- Inventory every selected Go module with pinned ownership, license,
  maintenance, necessity, and replacement evidence, and reject build-list
  drift in the dependency gate.
- Fuzz file-identifier and HTTP-response resolver trust boundaries, plus every
  provenance, conformance, and model-generation decoder.
- Add scaling, invalid-input, cyclic, and schema-heavy benchmark workloads,
  reproducible raw evidence with peak process memory, and blocking allocation
  budgets.
- Add a pinned independent interoperability matrix with round-trip evidence and
  explicit classifications for implementation limitations and strict parser
  policy.
- Enforce an explicit security-and-correctness golangci-lint configuration
  instead of relying on the tool's changing default linter set.
- Bound direct `jsonvalue.Value` JSON marshaling by bytes, depth, and semantic
  nodes, with an explicit tighter-limit API for untrusted caller-built values.
- Allow reviewed large descriptions to select bounded official-schema
  evaluation limits on an isolated validator cache.
- Pin unmodified Swagger Petstore and GitHub REST API descriptions with
  licenses, checksums, stable diagnostic expectations, and differential
  interoperability evidence.
- Keep strict conformance-manifest decoding synchronized with reviewed
  non-normative public-description groups.
- Report NilAway execution and its advisory outcome explicitly in every full
  quality-gate log.
