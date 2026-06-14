# Tessera conformance runner protocol

This document is the **byte-identity contract** for the Tessera wire formats (TesseraID,
TesseraHash, TesseraSeal). A conforming implementation in any language MUST consume every record in
`vectors/**/*.json` and produce results matching this protocol. Cross-language byte-identity — every
implementation producing and decoding the exact same bytes — is the property these vectors pin.

The canonical source of truth is the **hub** ([barum/tessera](https://github.com/barum/tessera)),
whose 8-language `tools/conformance/run.sh` harness enforces this across all languages at once.
This repository is the extracted, versioned contract that each single-language mirror tests against.

## Record model

Each file under `vectors/` is a JSON array of records. Every record has:

- `name` — unique within the file; the **freeze key** (see Freeze policy).
- `op` — the operation under test (see `schema/vector.schema.json` for the op families).
- op-specific fields: `input_hex` / `header_hex` / `envelope_hex` (inputs), `expected` (positive
  outputs), `error_kind` / `expects_error` (negative records), `doc` (documentation pseudo-records).

## Result semantics — every record yields exactly one of PASS / FAIL / SKIP

- **PASS** — the implementation produced the expected output (positive record) or rejected the input
  with the expected error class (negative record), **byte-for-byte**.
- **FAIL** — any mismatch: wrong bytes, wrong error class, or an accept where a reject was required.
- **SKIP** — the record is non-executable for this implementation:
  - any record carrying a `doc` field (documentation pseudo-records);
  - records exercising a capability a given port does not expose (e.g. a binding with no HLC clock
    hooks SKIPs the executable `hlc_overflow` records — see the hub expected-results table);
  - TesseraSeal `hybrid_*.json` records for a language that does not implement suite `0x06`.

### Record-count reconciliation (mandatory)

For each file, a runner MUST emit `PASS + FAIL + SKIP == (number of records in the file)`. A runner
that crashes, exits non-zero, or under-counts MUST be treated as a hard failure — this prevents a
silent `0/0`. (Hub enforcement: `tools/conformance/run.sh`, TESS-00007.)

## Per-language expected results (hub, 2026-06-13)

A green hub run prints exactly this. Mirrors assert the same per-language PASS/FAIL/SKIP for the
subset of vectors they run. Any deviation — lower PASS, any FAIL, or an unexplained SKIP delta — is a
regression, not noise.

| language   | PASS | FAIL | SKIP | scope |
|------------|-----:|-----:|-----:|-------|
| python     |  297 |    0 |    6 | id + hash + seal (incl. 9 hybrid) |
| c          |  297 |    0 |    6 | id + hash + seal (incl. 9 hybrid, TSEAL-00030) |
| go         |  297 |    0 |    6 | id + hash + seal (incl. 9 hybrid) |
| rust       |  297 |    0 |    6 | id + hash + seal (incl. 9 hybrid) |
| cpp        |  229 |    0 |    6 | id + hash only (no seal conformance runner) |
| typescript |  229 |    0 |    6 | id + hash only (no seal conformance runner) |
| java       |  229 |    0 |    6 | id + hash only (no seal conformance runner) |
| cpython    |  224 |    0 |   11 | id + hash only; additionally SKIPs the 5 executable `hlc_overflow` records (no HLC clock hooks) |

> Note: C++, TypeScript, and the CPython extension **implement** hybrid suite `0x06` at the library
> level (verified by in-suite hybrid KAT byte-identity), but have no tessera-seal conformance runner
> yet, so they run id + hash only in the cross-language harness. Java's seal port lacks hybrid.

SKIP composition: 6 `doc` pseudo-records — tessera-id (`hlc_overflow.json`, `hlc_drift.json`,
`min_timestamp.json`) and tessera-hash (`tessera_hash_hash_only.json`, `tessera_hash_decode.json`,
`tessera_hash_verify.json`). cpython adds the 5 executable HLC records.

## Hybrid (suite 0x06) filtering

`vectors/tessera-seal/hybrid_*.json` (9 records across `hybrid_decrypt.json`,
`hybrid_ad_binding.json`, `hybrid_peek_header.json`) are consumed only by implementations that
support suite `0x06`. A language without hybrid MUST reject `0x06` as `UNKNOWN_SUITE` and SKIP these
files.

## Freeze policy (append-only)

Shipped records are **frozen**: an existing record (keyed by `name`) MUST NOT change bytes or
disappear. A new vectors release may only **append** records or add files. `check-vector-freeze.sh`
diffs the working tree against a git ref and fails on any mutated/removed record. If a record is
genuinely wrong, that is a spec-level erratum — document it and bump the format version, never
silently rewrite. The hybrid TesseraSeal files are not regenerable byte-identically (fresh OS-CSPRNG
ephemerals) and MUST never be rewritten.

## Versioning

`VERSION` tracks the frozen record set. Releases are monotonic supersets: `vN+1 ⊇ vN`. Mirrors pin
this repository as a git submodule at a tag and test against that exact, immutable set.
