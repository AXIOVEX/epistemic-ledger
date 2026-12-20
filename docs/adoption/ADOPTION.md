# VEXA adoption record — Epistemic Ledger

Adoption of the VEXA stack (AXIOVEX/vexa) for this repository's
engineering records, under VEXA Spec 017 (fleet adoption profiles).
Date: 2026-12-20. Chat: Epistemic Ledger — PyPI package
(52d6cc2f-33ba-4115-b6a7-3d7f51d289d0).

## Identity (E1)

- Repository: AXIOVEX/epistemic-ledger
  (https://github.com/AXIOVEX/epistemic-ledger)
- Branch: vexa-adoption-2026-12-20
- Head before: 5af08923d4a3763c3faba891dde5804418a67074 (main,
  release 0.16.0 + CI auto-retry)
- Head after: the merge head of the adoption pull request; it is
  reported in the delivery packet for this record, since a commit
  cannot name its own hash.
- VEXA pin: e8baa540125a43d5933d696be260226b4f042bf6
  (AXIOVEX/vexa main, unreleased)
- Profile: applied-engineering (exact profile name in
  adoption/profiles.json at the pin)
- PCS: AXIOVEX/axiovex-pcs
  cf20a8afb02a08b45cfc156f0b8794c42aeae36b, referenced, never
  copied. The applied-engineering profile does not require PCS.

## The adoption record and its hash (E2)

- Manifest: docs/adoption/manifest.json (this directory)
- Canonicalization: the repository's own shared canonical JSON
  rendering, epistemic_ledger.pattern.matrix_json (sorted keys,
  indent 2, exact floats, one trailing newline) — the byte form
  the pattern verification gate compares. No local
  reimplementation was written.
- SHA-256 of the canonicalized manifest:
  2ae139e339fdbba658fad046b54fe19aa12775b5476680292538c6a9fa91b251
  (3,464 canonical bytes)

## Scope and tier (E3)

In scope: this repository's engineering records — the program
ledger (docs/pattern/program-ledger), the pattern gate, this
manifest and record, and the CI test lanes. The stack discipline
adopted: claims with acceptance proofs, run-scoped verdicts,
append-only history, canonicalize before hash.

Out of scope: discovery (this is a non-discovery profile; a
discovery question needs separate registration), any PyPI
release, the DESIGN-15 Stage 3 build (still parked on Arcturus
requirements), production anything, and PCS code (referenced
only).

Tier: Tier 1, small bounded work — documentation, one manifest,
one proof run, no product code changed. Lane 1 and Lane 2 were
run; Lane 3 was not (this is not a release).

## Conformance checker (E4)

Exact command, run from a clean checkout of AXIOVEX/vexa at the
pin above:

    python3 tools/adoption_check.py <repo>/docs/adoption/manifest.json

Raw payload output (also filed at
evidence-2026-12-20/checker-transcript.txt):

    {
      "failures": [],
      "gaps": [],
      "profile": "applied-engineering",
      "program": "epistemic-ledger",
      "state": "adopted",
      "verdict": "PASS"
    }
    VERDICT PASS

Payload exit code: 0. Wrapper result, stated separately: the
hosting exec session also exited 0. The checker PASS proves
manifest conformance; the payload run below is the integration
evidence.

## End-to-end proof (E5)

One real claim ran end to end through the named components —
public Ledger API → append-only event log → schema validator →
pattern gate — against the real program ledger in this repo.
Run ID: el-vexa-e5-2026-12-20-01. Full transcript:
evidence-2026-12-20/e5-transcript.txt. Payload exit 0, wrapper
exit 0.

- verify_store before: ok, 42 events. validate_ledger before:
  ok (34 claims in census).
- assert_claim appended the adoption claim
  C6794e2d59dee4d989540fd1627f65775 (score 0.9). The log grew
  28,686 → 29,824 bytes and the old bytes are an exact prefix
  of the new bytes.
- supersede amended it with a reason and source, producing
  Ca5bdb1d730f6408697f9d222f972470e. The log grew to 31,580
  bytes, again an exact-prefix append; the old claim is
  terminal (never rewritten), the successor's score is 0.9 —
  the verdict is unchanged across the amend.
- verify_store after: ok, 45 events. validate_ledger after: ok
  (36 claims). Pattern artifacts were regenerated with
  pattern-export and pattern-check reports ok (exit 0).

Log tail (last lines of the transcript):

    verify_store AFTER: ok=True events=45
    validate_ledger AFTER: ok=True claims=36
    verdict unchanged: True -> True
    PAYLOAD_EXIT 0

## Tests (E6)

Raw counts, payload exits; transcripts in
evidence-2026-12-20/.

- Lane 1 (targeted, pattern surface): 24 tests, 0 failures,
  0 errors, 0 skipped, exit 0. Pattern gate on the program
  ledger: pattern-check exit 0, pattern-validate exit 0.
- Lane 2 (quick full): full unit suite 406 tests, 0 failures,
  0 errors, 8 skipped, exit 0; ruff check exit 0; ruff format
  check exit 0 (54 files); mypy exit 0 (18 source files);
  mkdocs --strict exit 0. The 8 skips are the compiled-core
  tests skipping on import, the same configuration as the CI
  Test job.
- First local Lane 2 run in the older shared venv failed
  exactly two tests (the version-fallback metadata test and
  the killpoint subprocess trial) because that venv carries no
  epistemic-ledger distribution and its pip cannot build one;
  with the package installed (fresh venv, dist 0.16.0) both
  pass, as they do in CI. No test was weakened or skipped to
  reach green.
- Not run locally: the Rust core and PyO3 binding suites (no
  maturin build in this leg; CI runs them on the adoption pull
  request) and Lane 3 (the release stress tier; not a release).

## Conflicts with local practice (E7)

Surfaced, not silently resolved; the same list is carried in
the manifest's divergences.

- DIV-01 Evidence vocabulary. The profile's evidence keys
  (spec_or_record, tests, payload_verdicts) are mapped onto
  this repo's DESIGN notes and CI lanes in the manifest. Local
  names were not renamed.
- DIV-02 Two canonical forms. Chain records canonicalize as
  RFC 8785 through the Rust core; pattern artifacts use the
  sorted-key indent-2 rendering. Both are shared
  implementations, one per artifact class. This record's hash
  uses the pattern-artifact form.
- DIV-03 Ledger validation. The VEXA checker's optional ledger
  validation speaks VEXA's ledger schema, not this repo's
  epistemic-ledger-claims/1 event schema, so the manifest omits
  the ledger field rather than claim a compatibility that does
  not exist. This repo's own pattern-validate is the ledger
  gate, and it passes.
- DIV-04 Shadow pin currency. VEXA-side records still carry
  this package's shadow pin at 0.15.0 while the shipped
  release is 0.16.0. Advancing it is a VEXA-side act at the
  December HM-04 adoption check under the owner's 2026-11-26
  decision, recorded in the VEXA chat. Not resolved here.
- DIV-05 Run IDs. Local (non-CI) payload runs carry
  programme-scoped run IDs, not GitHub Actions run IDs; the
  wrapper is named in every verdict so the two are never
  confused.
- DIV-06 Scoring parity. Pre-existing DESIGN-13 gap: scoring
  is the Python engine; the Rust core is chain, storage and
  verification only. Adoption does not close it.

## Bounds (E8)

Only this repository was edited. Files changed: CHANGELOG.md;
docs/adoption/manifest.json; docs/adoption/ADOPTION.md;
docs/adoption/evidence-2026-12-20/e5-transcript.txt;
docs/adoption/evidence-2026-12-20/checker-transcript.txt;
docs/adoption/evidence-2026-12-20/lane1.txt;
docs/adoption/evidence-2026-12-20/lane2.txt;
docs/pattern/program-ledger/events.jsonl;
docs/pattern/map.json; docs/pattern/map.md;
docs/pattern/matrix.json; docs/pattern/matrix.md.

No production writes. No deploys. No external sends. No
personal or health data ingested (data classes: code,
documentation). The clone and the VEXA checker checkout live
inside this programme's registered goal workspace, not at any
home or workspace root. No running jobs were touched. No PyPI
publish is part of this adoption.

## Blockers and debt (E9)

- Blockers: none. Owner: none required.
- Verification debt: Lane 3 (release stress tier) not run —
  owner: this chat, next action: runs only with a separately
  approved release. Rust core/binding suites not run locally —
  covered by CI on the adoption pull request.
- Stale records: the VEXA-side shadow pin (DIV-04); currency
  source is the VEXA chat's decision record of 2026-11-26 and
  VEXA Spec 017 records at the pin. Owner: the VEXA programme,
  at its December HM-04 adoption check.
