> **Archived.** This mirror is no longer updated. The project is now **Ostrakon** and is developed and published from the monorepo: https://github.com/barum/ostrakon

# tessera-vectors

Frozen, versioned **conformance vectors** (known-answer tests) for the Tessera wire formats —
**TesseraID** (41-byte sortable identifier), **TesseraHash** (73-byte SHAKE-256 content hash), and
**TesseraSeal** (post-quantum encryption envelope). These vectors are the **byte-identity contract**:
any implementation in any language that consumes them and produces matching results is, by
construction, byte-for-byte interoperable with every other conforming implementation.

This repo is the test-kit half of a hub-and-mirror layout. The canonical source of truth is the hub
**[barum/tessera](https://github.com/barum/tessera)** (spec whitepapers + reference implementations +
the 8-language cross-language harness). Each single-language mirror
(`tessera-rust`, `tessera-python`, …) pins this repository as a git submodule at a release tag and
runs its native test suite against these exact vectors.

## Layout

```
vectors/tessera-id/*.json      (9 files, 97 records)
vectors/tessera-hash/*.json    (8 files, 138 records)
vectors/tessera-seal/*.json    (10 files, 68 records incl. 9 hybrid suite-0x06 + 1 kyberslash regression)
schema/vector.schema.json      JSON Schema for the record shape
RUNNER-PROTOCOL.md             the contract: ops, PASS/FAIL/SKIP, record-count reconciliation, freeze
check-vector-freeze.sh         append-only enforcer (existing record bytes never change)
VERSION                        the frozen record set version (matches the hub release)
```

## Using it

1. Pin as a submodule at a tag: `git submodule add https://github.com/barum/tessera-vectors _vectors`
   then `git -C _vectors checkout v1.3.2`.
2. Drive your implementation through every record per [RUNNER-PROTOCOL.md](RUNNER-PROTOCOL.md) and
   assert the per-language PASS/FAIL/SKIP counts in that document.

## Guarantees

- **Frozen / append-only.** Existing records never change; releases are monotonic supersets
  (`check-vector-freeze.sh` enforces this in CI). The TesseraSeal `hybrid_*.json` records use fresh
  OS-CSPRNG ephemerals and are not byte-reproducible — they are never regenerated.
- **Generated from the hub.** Do not edit vectors here directly; they are extracted from the hub's
  frozen `*/conformance/vectors/`. File issues and spec changes at the hub.

## License

Apache-2.0 (see [LICENSE](LICENSE)).