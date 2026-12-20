# Changelog

All notable changes to this project are documented here. The format is
based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and
this project follows [Semantic Versioning](https://semver.org/).

## [Unreleased]

- VEXA adoption: the repository's engineering records adopt the
  VEXA applied-engineering profile (AXIOVEX/vexa pinned at
  e8baa540125a43d5933d696be260226b4f042bf6, PCS referenced, never
  copied). Adoption manifest and record with the conformance
  evidence are in docs/adoption/; the adoption claim is recorded
  in the program ledger.
- CI reliability: a new auto-retry workflow re-runs a CI run's
  jobs automatically when the run is red only because jobs were
  cancelled before executing (GitHub's macOS runner pool
  intermittently cancels queued jobs with zero steps run, which
  blocked merges on 2026-11-03 and 2026-11-19 until a human
  re-ran them). Runs containing a genuine failure are never
  re-run by it, and re-runs stop after 3 attempts.

## [0.16.0] - 2026-11-19

- Test coverage is now held at 100% (lines and branches) for the
  whole Python package by the CI coverage gate: the coverage
  report has no omitted modules (the entry shim and the
  core-bound migration/snapshot wrappers are measured, with the
  compiled core built in the coverage job), and the consolidation
  module's network client is exercised through fakes.
- README badges audited: the coverage badge now reports the
  CI-enforced 100% figure (the previous badge rendered "unknown"
  because the external coverage service had no active project
  for this repository), and the README status and SECURITY.md
  supported-version table were brought current with v0.15.0.
- Amendment 3 adopted: the pinned claim schema
  (`epistemic-ledger-claims/1`, docs/pattern/SCHEMA.md),
  `validate_ledger` + the `pattern-validate` CLI
  command with published coverage and a recomputed
  fingerprint census, intake refusal of non-string
  pattern fields, and a schema-validation step in the
  CI pattern gate.
- Amendment 2 (ratified): conformance recorded — the
  pattern CLI path sets `dont_write_bytecode` before
  importing the pattern module, and the write-free
  drill now proves the property over a red run on both
  trees.
- Owner's layer-scoped ruling on duplicate propositions
  recorded: SCHEMA.md declares this an assertion
  ledger, and the validation census groups duplicates
  by recomputed fingerprint (`duplicate_groups`).

- DESIGN-17 memo: MPCodec harmonization note assessed
  and adopted (measurement records as the framework
  convention, the numeric-arm principle, the
  computation/disposition naming, the narrative-
  confidence migration rule).

## [0.15.0] - 2026-11-01

### Added

- DESIGN-17 design memo: aligning the package's data model
  and generated exports with the framework's canonical
  pattern (claim fields incl. falsifier and
  does-not-establish, generated matrix and layered map,
  recompute-and-diff gate, pre-registered engine
  expectations).
- DESIGN-17 stage 2: `source`, `falsifier`, and
  `does_not_establish` are first-class optional claim
  fields — on the claim row, the assert event, and
  through projection rebuilds; `supersede` restates them
  for the successor (never silently inherited).
- DESIGN-17 stage 3: `epistemic_ledger.pattern` — the
  generated claims matrix (`build_matrix`,
  `matrix_from_ledger`, JSON and Markdown renderings):
  every claim, live and terminal, in assertion order,
  byte-identical on regeneration.
- DESIGN-17 stage 4: the layered map (`build_map`,
  `map_from_ledger`, JSON and Markdown renderings) —
  headline state, claim groups by status, decisions with
  their basis, and per-claim evidence event ids.
- DESIGN-17 stage 5: the verification gate —
  `check_pattern` plus the CLI's `pattern-export` and
  `pattern-check` commands (regenerate-and-diff over all
  four generated files) — and the golden engine test
  pinning pre-registered expectations.
- Harmonization adoption (canonicalize before you hash):
  the pattern CLI commands are write-free (the log is
  read directly; the store is never opened) and
  byte-exact (artifacts written and compared as bytes
  with pinned LF newlines); `.gitattributes` pins
  `eol=lf` for the repo's text formats.
- DESIGN-17 stage 6: the conformance demonstration —
  `docs/pattern/` carries this program's own ledger
  (DESIGN-13/15/16/17 claims), its generated matrix and
  map, and a CI pattern-gate job that fails on any
  divergence.

## [0.14.0] - 2026-10-31

### Added

- DESIGN-15 design memo (`docs/DESIGN-15-arcturus-substrate.md`): the
  ledger as Axiovex Arcturus's substrate — external anchoring and
  proofs, per-tenant partitions and key custody, payload commitments
  and erasure, a governed record-type registry with an Arcturus pack,
  a W3C PROV export, and platform wheels. Spec first; no behavior
  changes.

- DESIGN-16 design memo (`docs/DESIGN-16-stress-robustness.md`): a
  standing stress, performance, and robustness program — a
  repo-native subprocess harness (soak, kill-point and bit-rot
  sweeps, disk-full and memory ceilings), cargo-fuzz targets,
  Hypothesis stateful testing, and SQLite integrity checks, in
  per-PR, nightly, and release tiers. Tooling verdicts recorded,
  including why no connector or hosted service is used. Spec first;
  no behavior changes.

- Stress harness, first piece (DESIGN-16 stage 1): the `tools/stress/`
  kill-point sweep. Append workers for both engines are SIGKILLed at
  random moments; the surviving store is classified clean,
  loud-but-recoverable, or silently wrong (claim S1's prefix
  property). Sample trials run in the test suite; the full sweeps
  are the nightly tier.

- Stress harness, second piece (DESIGN-16 stage 1b): the
  `tools/stress/` bit-rot sweep. Single bytes of the chained
  store's log are corrupted one at a time; each must be detected,
  or — at the tail only — repaired by the documented truncation
  and reported in the open report (claim S2). Sample flips run in
  the test suite; exhaustive sweeps are the nightly tier.

- Crash recovery at open for the Python engine (DESIGN-16 S1c):
  opening a store truncates a torn final log line and rebuilds a
  projection that disagrees with the log, and refuses to open if
  the store still does not verify; the outcome is reported on
  `Ledger.open_report`. `Ledger(path, recover=False)` is the
  inspection route (used by CLI verify). The kill-point sweep now
  holds the Python engine to the same clean-after-kill bar as the
  Rust store.

- Signed tree heads (DESIGN-15 Stage 1): the Rust engine issues an
  Ed25519-signed tree head per checkpoint (an `ELSTH1` digest over
  the canonical head), with RFC 9162 inclusion proofs per record
  and checkpoint-chain consistency proofs between heads, all
  verifiable standalone through the bindings with no store
  access. The DESIGN-15 memo records the format as Stage 1
  implementation notes.

- Standalone anchor verification (DESIGN-15 Stage 1): a pure-Python
  verifier (`epistemic_ledger.anchors`) checks signed tree heads,
  inclusion proofs, and consistency proofs from JSON artifacts
  and the checkpoint public key alone — no store, no Rust
  extension. The battery gains the A1-A3 drills (anchored rewrite
  detected, standalone inclusion accept/reject, two-signed-heads
  fork); proof issuance on the bindings reuses a cached
  checkpoint set, invalidated on append; and the bench enforces
  the 50 ms proof budgets on the 100k reference store with the
  warm-up measured in the open.

- Fuzz targets and corpus regression (DESIGN-16 Stage 2): five
  cargo-fuzz targets over the core's parser and verifier entry
  points (chain lines, canonical JSON, signed tree heads,
  consistency proofs, snapshot manifests), with the entry
  functions shared in `epistemic_ledger_core::fuzzing` so the
  committed corpora replay as ordinary tests in every PR build
  — no fuzz toolchain needed for the regression tier. Campaigns
  run at the release tier; any crash found becomes a corpus
  drill (claim S6).

- Hypothesis stateful model test (DESIGN-16 Stage 2): random
  interleavings of asserts, score revisions, supports,
  supersessions, lifecycle transitions, decisions, and
  close/reopen cycles, checked after every step against an
  independent model (live-set membership, lifecycle status,
  set-score exactness, immutable decision bases) plus the
  standing invariants — the store verifies and the projection
  passes SQLite's integrity check. Its first runs pinned the
  lifecycle semantics exactly: every terminal transition
  closes the claim's live row.

- Tenant partitions and key governance (DESIGN-15 stage 2,
  claim T1): tenant ids are slugs resolved strictly inside a
  partitions root (`RustStore.open_partition`,
  `epistemic_ledger.partitions`); `key_enrollment` and
  `key_revocation` records make each partition self-describing,
  and governed verification (`verify_governed`) enforces
  enrollment windows — records signed before enrollment, after
  revocation, or by unenrolled keys fail, while plain `verify`
  is unchanged. The governance report (windows and violations)
  is exposed as JSON, with `anchors.key_effective_at` for
  checking a checkpoint key at a tree head's tree size.

- Payload commitments and erasure (DESIGN-15 stage 2, claims
  T2-T3): `epistemic_ledger.commitments` — HMAC-SHA-256 under
  the tenant's key over a per-record salt and the payload; the
  payload, key, and salt never enter the chain. Battery drills
  run the falsifiers both directions: a dictionary attack over
  a known payload space fails without the tenant key while the
  key holder's recomputation verifies, and after an `erasure`
  record the payload is unrecoverable from the store, a
  pre-erasure snapshot, and the chain's exports, while
  verification and inclusion proofs over the region still pass.

- Nightly stress tier (DESIGN-16 stage 3): a scheduled workflow
  runs the long legs per pull request cannot — a 2-hour mixed
  soak (S3), 500 kill-point trials (S1), the full bit-rot
  program (exhaustive per-byte on a 100-record store; 10,000
  flips on the 100k store, applied in distinct-record batches
  with per-batch verification, S2), reader concurrency on the
  chained store's read-only surface and the projection's point
  read (S4), and the 1M-record scale run (S7) — each leg
  emitting a machine-readable report, with an issue filed
  automatically when any leg fails. New runners under
  `tools/stress/` (`soak`, `readers`, `worker_read`, `scale`)
  are smoke-tested at small bounds in the ordinary suite.

- W3C PROV provenance export (DESIGN-15 stage 4, claim V1):
  `epistemic_ledger.prov` renders chained-store records as a
  PROV-JSON document — one entity per record, one activity per
  append, one agent per actor, derivation relations only where
  a record declares them — under a header carrying the record
  count, the head hash, and the signed tree head the export
  was made under. The battery drill checks the accounting
  exactly and the re-export determinism byte-for-byte.

- Nightly tier repairs from the first run (2026-10-30): the
  bit-rot batched step and the readers projection step now run
  even when the step before them failed (`if: always()`), so a
  red leg can no longer hide the next leg's verdict; the scale
  run's impact figure is the median of five timed runs after a
  warm-up (the bench's methodology), after the first nightly's
  single cold measurement proved incomparable.

- Soak leg rework (from the first nightly's triage): the
  append store rotates every 30 minutes — worker stopped,
  segment verified, fresh store started — so no verification
  is ever owed on an unbounded store and the leg keeps
  headroom inside its job; the mixed leg's full verifications
  run on a 600-second cadence instead of a cycle count whose
  cost grew with the store. The report gains `append_segments`.
  The first nightly's soak was cancelled by the platform at
  2h01m before writing any report (S3 not measured, not
  failed); this rework is the response.

- Release stress tier (DESIGN-16 stage 4): a manually
  dispatched workflow for the pre-tag gate — resource floors
  (`tools/stress/floors.py`: a genuine disk-full on a loopback
  filesystem, where the failing append must be loud and the
  store must verify at exactly its successful-append count,
  and a 256 MB memory-ceiling verification of the 100k-record
  store, S5), the fuzz campaigns at 30 minutes per target
  (S6), and a 4-hour soak — with a report job that assembles
  the proven / not-proven summary (including the latest
  nightly's conclusion) for the release notes and files an
  issue on any red leg.

- Distribution (DESIGN-15 stage 5, PR A): the bindings crate
  now builds the real platform wheel — the full Python package
  plus the compiled core, one abi3 wheel per operating system
  covering CPython 3.10–3.13 — replacing the development shim
  wheel; the sdist carries the Rust sources and the committed
  lockfile via a new manifest, asserted in CI; a toolchain-free
  CI job installs the platform wheel alone and runs the
  chained-store path on it (claim W1); the PyPI readme is
  refreshed to the current feature set.

- Verified point reads for the chained store (the DESIGN-16
  S4 resolution, owner's decision): a read-only offset index
  (`StoreReader` in the core, `RustReader` in the bindings)
  serves one record per call with its hash recomputed in the
  core before it is returned, refreshing over newly appended
  bytes only — replacing whole-log reads, whose p99 of 760 ms
  on a ~300k-record store failed the reader-concurrency
  latency budget in the first nightly. The nightly readers
  leg now measures the chained store through point reads.

### Fixed

- Correctly-rounded float parsing in the Rust core and
  bindings (serde_json's `float_roundtrip`): the default
  parser rounded some decimal strings to the neighboring
  double — the release-tier fuzz campaign caught
  `123456789.1267893456` canonicalizing two different ways
  across a reparse. A chain written before this fix that
  contains a float in that narrow class may fail
  verification after it; its hashes were computed over the
  mis-parsed value.
- Identifier width in the Python ledger: event, claim, and
  decision ids now carry a full 128-bit UUID instead of
  8 hex characters (32 bits), whose birthday bound the
  first completed 4-hour soak crossed — duplicate event
  ids failed every subsequent verification. Ids are opaque
  strings; existing stores keep working.
- The soak's memory criterion now measures retained memory
  directly, as live traced bytes after the run (resident-
  size figures read the allocator's high-water mark and
  its fragmented arenas, not what the program holds);
  resident size is still reported, and the soak's append
  leg now runs on its own runner and gates on endurance
  and segment verification, its rate reported as measured
  (four soak measurements: 1,686–1,972 appends/s under a
  stricter, per-record-acknowledged workload on hosted
  storage); the append budget itself stays gated by the
  per-PR bench, where that workload is measured cleanly.

## [0.13.1] - 2026-10-28

### Fixed

- Verified writes (DESIGN-14): every write the ledger calls
  committed is now read back and verified first. The Python
  engine's event appends and the Rust core's chained appends
  verify the exact bytes at the append offset and roll back —
  truncate and fsync — any landing that verifies short, empty,
  or corrupted, retrying before failing loudly; a record is
  never reported committed on an unverified write. The
  migration map is written through a verified whole-file write
  (temp file, fsync, hash-verified before and after an atomic
  rename). The Rust torn-tail repair confirms its post-repair
  length, and a failed snapshot or restore no longer leaves
  its files behind. Fault-injection tests cover the short,
  empty, and corrupted landings for both engines. No formats
  or APIs changed.

## [0.13.0] - 2026-10-28

### Added

- The adversarial battery and performance budgets (DESIGN-13
  sections 7–8), enforced in CI by a dedicated job: history
  attacks (rewrite with recomputed hashes fails on signatures;
  copied signatures over altered payloads fail at the exact
  sequence number), crash drills (kill mid-append; torn final
  write at every byte offset), corruption drills with and without
  a snapshot, concurrency (second writer refused; readers observe
  only complete records), and impact on adversarial graph shapes —
  plus tools/bench_budgets.py measuring append/verify/open/
  impact/LQL against the section 8 budgets on the reference
  workloads.
- Projection rebuild (DESIGN-13 section 7): the Python store's
  ledger.db is a fold of its log, and `Ledger.rebuild_projection`
  rebuilds it from events.jsonl alone — the recovery path for a
  deleted or corrupted projection. The fold refuses event types
  it does not know rather than approximating. To make rebuilds
  exact, `assert` and `policy_registered` events now record the
  full row parameters; for older logs the fold falls back to
  documented defaults for the fields those events never carried
  (scores, edges, versions, and verification are exact for every
  era).
- The interface layer (DESIGN-13 sections 5–6): LQL, a small
  read-only query language over the core (`Ledger.query`, grammar
  in docs/lql.md — every construct returns exactly the
  corresponding core API result; malformed input is a parse error
  naming the position and executes nothing); an MCP server
  (`epistemic-ledger-mcp`, stdio JSON-RPC, standard library only)
  with twelve typed tools whose write tools pass through the same
  governed paths as the API; and the CLI commands `impact`,
  `query`, `health`, `snapshot`, and `restore` joining `demo`,
  `verify`, `kill-metrics`, and `migrate`. A three-face scenario
  in CI diffs the API, CLI, and MCP results (claim M1). Also:
  `Ledger.get_claim`, `Ledger.list_claims`, `Ledger.health()`,
  and `Ledger.verify(deep=True)` (base store verification plus a
  signed-verdict audit). Note: AS_OF is defined for CLAIM, CLAIMS,
  EVENTS, and DECISIONS; graph traversals stay current-state, and
  AS_OF before them is a parse error rather than a silent
  substitution.
- Snapshots and restore (DESIGN-13 section 4): a chained store
  can be written as a self-contained bundle (the log plus a
  manifest whose hash covers the bundle, format in
  `rust/SNAPSHOT-FORMAT.md`), verified from the bundle alone, and
  restored into a new store — the restore verifies the bundle
  completely before writing anything, then re-validates the
  restored chain against the manifest. Rust core
  (`snapshot` module), Python bindings (`snapshot_json`,
  `verify_snapshot_json`, `restore_snapshot_json`), and the
  `epistemic_ledger.snapshots` wrapper. The restore drill runs in
  CI with the bindings tests, including on a migrated store with
  the original deleted.
- Impact analysis (DESIGN-13 section 3): `Ledger.impact(claim_id,
  mode)` answers "if this claim falls, what else moves, and which
  decisions were made on top of it?" Structural mode returns the
  transitive closure of dependents — derived claims and decision
  nodes — with graph distances and the paths each node was reached
  by. Propagated mode dry-runs a revision (to a stated score, or to
  zero by default) on a throwaway copy of the store, using the
  ordinary revision machinery, and reports every score movement
  plus the decisions resting on moved ground. Depth and result
  caps are reported in the result whenever they bind, never
  silently applied.
- Decision nodes: `Ledger.record_decision(label, basis, ...)`
  records a decision with the immutable set of claims it rested
  on; `Ledger.decisions()` lists them, including the governance
  acts already in the log (contradiction holds, dismissals,
  resolutions), whose named claim references become their basis
  sets.

### Changed

- Structural impact lists shortest paths instead of every simple
  path (DESIGN-13 amendment, 2026-10-28, owner-approved): on the
  10,000-claim reference graph the old listing could not answer
  inside the section 8 budget at any implementation quality
  (426 ms measured against the 100 ms budget, enumeration cap
  binding). Each node now carries up to 100 shortest paths plus
  `path_count`, the exact number of shortest paths (saturated at
  10^15); listing fewer than the count flags truncation exactly
  as the old cap did. Listed paths are also bounded across the
  whole result (100,000 path elements, spent in BFS order) —
  saturating every node of the reference closure would be
  ~10^8 elements of result. Distances, closures, and counts are
  unchanged and exact, and claim I1's brute-force oracle now
  checks shortest-path sets and counts.
- Propagated impact is computed by an in-memory simulation of
  the revision machinery instead of a real revision replayed on
  a copied store (DESIGN-13 amendment, 2026-10-28,
  owner-approved): the replay cost minutes at the reference
  graph's root against the 500 ms budget. The simulation mirrors
  the machinery step for step (BFS order, edge order, sequential
  Jeffrey updates, combo recomputation, epsilon cutoff), and
  claim I2's property tests — now including combination
  functions — hold it to the real machinery's outcomes claim for
  claim, float for float.
- Chain verification in the Rust core batches Ed25519 signature
  checks (windows of 1,024 records, verified in parallel chunks
  across the available cores, one multiscalar multiplication
  per chunk, public-key terms grouped): per-record sequential
  verification measured 21,153 records/second against the
  section 8 budget of 50,000. A window whose batch check fails
  is re-run sequentially, reproducing the exact first error —
  the batch is an accelerator, never the arbiter, and
  verification remains complete, never sampled. A `Cargo.lock`
  is now committed for the Rust workspace.
- The projection carries partial indexes on its live slice
  (claims and support edges, `WHERE txn_to IS NULL`): the tables
  are bitemporal, so most rows are closed versions, and
  unindexed live-row queries scanned every version — filtered
  claim queries on a version-heavy store measured 173 ms
  against the 50 ms budget before the indexes, 48 ms after.
- Repeated read queries against an unchanged store reuse cached
  derived state: the live edge set (for impact) and the live
  claim rows (for claim listing) are cached per Ledger instance,
  keyed by log size — every write grows the log, so a size match
  proves the projection unchanged (the same pattern the
  decision index already used). First calls on a changed store
  pay the full load; results are identical either way.

## [0.12.0] - 2026-10-27

First release on PyPI.

### Added

- Proper Python package: `pip install epistemic-ledger`, import name
  `epistemic_ledger`, source layout under `src/epistemic_ledger/`.
- Command-line interface: `epistemic-ledger demo`, `verify`, and
  `kill-metrics`, also runnable as `python -m epistemic_ledger`.
- Public API re-exported from the package root (`Ledger`, `jeffrey`,
  `dempster_combine`, `interval_to_mass`, and the shared constants),
  plus a `py.typed` marker.
- Documentation site (MkDocs) with a getting-started guide, a concepts
  guide, and an API reference generated from docstrings; ReadTheDocs
  configuration.
- Continuous integration: lint, format, and type-check gates; a test
  matrix across supported Python versions and operating systems;
  coverage with enforced floors; a strict docs build; a package build
  checked with `twine`.
- Property-based tests (Hypothesis) for the scoring invariants, plus
  CLI and round-trip tests.
- `CHANGELOG.md`, `CONTRIBUTING.md`, and `SECURITY.md`.

### Changed

- Code license is now MIT. The framing paper, design memos, and
  research documents under `docs/` remain all rights reserved
  (see `LICENSE-DOCS.txt` and `NOTICE.md`).
- The prototype modules moved from `prototype/` into the package.
  Thin compatibility shims remain under `prototype/` so the research
  scripts there keep working with the package installed.

### Removed

- The standalone `prototype/pyproject.toml` (the package named
  `axiovex-ledger` that was never published) and the committed
  `egg-info` build artifacts.

## [0.11.1] - 2026-10-09 and earlier

The research prototype line, developed in this repository under
`prototype/` before the PyPI packaging. Highlights, each with its full
report under `docs/`:

- Event-sourced bitemporal ledger with a dependency-propagated revisit
  loop, learned entrenchment, Dempster–Shafer intervals, joint
  likelihoods, contradiction detection and resolution, governance
  (writer tiers, signed verdicts, escalation, named-graph authority
  ceilings, predicate policies), an offline LLM consolidation pass,
  and a hardened single-writer store with replay verification.
- 0.11.1: manual scores now propagate through the revisit loop
  (OVERRIDE-CAL-01).

[0.12.0]: https://github.com/AXIOVEX/epistemic-ledger/releases/tag/v0.12.0
