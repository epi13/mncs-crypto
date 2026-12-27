# mncs-crypto

<!-- MNCS:generated:begin -->
## Project entry

Canonical cryptographic abstraction for MNCS: typed values, explicit effects, precise failure semantics, and authoritative verification over established primitives, never reinvented ones.

```bash
../mncs-language/target/release/mncs run-app verification/pins.json --no-cache --grant-sha256 vectors=corpora/crypto-hash-corpus.json --grant-sha256 vectors=corpora/crypto-hkdf-corpus.json --grant-sha256 vectors=corpora/crypto-hmac-corpus.json --grant-sha256 vectors=corpora/crypto-sig-corpus.json --grant-sha256 vectors=corpora/hkdf-cranelift.json
```

```bash
../mncs-language/target/release/mncs test verification/guard_tests.mncs --library . --library ../mncs-test/native --library ../mncs-stdlib/library --step-budget 2000000 --result target/guard.json --format json
```

```bash
../mncs-language/target/release/mncs test tests/crypto/types_tests.mncs --library . --library ../mncs-test/native --library ../mncs-stdlib/library --step-budget 200000 --result target/suites/types.json --format json
```

```bash
../mncs-language/target/release/mncs test tests/crypto/encode_tests.mncs --library . --library ../mncs-test/native --library ../mncs-stdlib/library --step-budget 200000 --result target/suites/encode.json --format json
```

```bash
../mncs-language/target/release/mncs test tests/crypto/random_tests.mncs --library . --library ../mncs-test/native --library ../mncs-stdlib/library --step-budget 200000 --result target/suites/random.json --format json
```

```bash
../mncs-language/target/release/mncs test tests/crypto/hash_tests.mncs --library . --library ../mncs-test/native --library ../mncs-stdlib/library --step-budget 1000000 --result target/suites/hash.json --format json
```

```bash
../mncs-language/target/release/mncs test tests/crypto/hmac_tests.mncs --library . --library ../mncs-test/native --library ../mncs-stdlib/library --step-budget 1000000 --result target/suites/hmac.json --format json
```

```bash
../mncs-language/target/release/mncs test tests/crypto/hkdf_tests.mncs --library . --library ../mncs-test/native --library ../mncs-stdlib/library --step-budget 2000000 --result target/suites/hkdf.json --format json
```

```bash
../mncs-language/target/release/mncs run-app verification/canary.json --no-cache --grant-fs suites=target/suites --step-budget 100000000
```

```bash
env MNCS_LIBRARY_PATH=.:../mncs-stdlib/library ../mncs-language/target/release/mncs experiment run mncs/crypto/hash.mncs --backend mncs-portable-wasm-mvp --corpus corpora/crypto-hash-corpus.json --output-dir target/experiments/hash/mncs-portable-wasm-mvp
```

```bash
env MNCS_LIBRARY_PATH=.:../mncs-stdlib/library ../mncs-language/target/release/mncs experiment run mncs/crypto/hash.mncs --backend mncs-research-bytecode --corpus corpora/crypto-hash-corpus.json --output-dir target/experiments/hash/mncs-research-bytecode
```

```bash
env MNCS_LIBRARY_PATH=.:../mncs-stdlib/library ../mncs-language/target/release/mncs experiment run mncs/crypto/hash.mncs --backend mncs-cranelift --corpus corpora/crypto-hash-corpus.json --output-dir target/experiments/hash/mncs-cranelift
```

```bash
env MNCS_LIBRARY_PATH=.:../mncs-stdlib/library ../mncs-language/target/release/mncs experiment run mncs/crypto/hkdf.mncs --backend mncs-portable-wasm-mvp --corpus corpora/crypto-hkdf-corpus.json --output-dir target/experiments/hkdf/mncs-portable-wasm-mvp
```

```bash
env MNCS_LIBRARY_PATH=.:../mncs-stdlib/library ../mncs-language/target/release/mncs experiment run mncs/crypto/hkdf.mncs --backend mncs-research-bytecode --corpus corpora/crypto-hkdf-corpus.json --output-dir target/experiments/hkdf/mncs-research-bytecode
```

```bash
env MNCS_LIBRARY_PATH=.:../mncs-stdlib/library ../mncs-language/target/release/mncs experiment run mncs/crypto/hkdf.mncs --backend mncs-cranelift --corpus corpora/hkdf-cranelift.json --output-dir target/experiments/hkdf/mncs-cranelift
```

```bash
env MNCS_LIBRARY_PATH=.:../mncs-stdlib/library ../mncs-language/target/release/mncs experiment run mncs/crypto/hmac.mncs --backend mncs-portable-wasm-mvp --corpus corpora/crypto-hmac-corpus.json --output-dir target/experiments/hmac/mncs-portable-wasm-mvp
```

```bash
env MNCS_LIBRARY_PATH=.:../mncs-stdlib/library ../mncs-language/target/release/mncs experiment run mncs/crypto/hmac.mncs --backend mncs-research-bytecode --corpus corpora/crypto-hmac-corpus.json --output-dir target/experiments/hmac/mncs-research-bytecode
```

```bash
env MNCS_LIBRARY_PATH=.:../mncs-stdlib/library ../mncs-language/target/release/mncs experiment run mncs/crypto/hmac.mncs --backend mncs-cranelift --corpus corpora/crypto-hmac-corpus.json --output-dir target/experiments/hmac/mncs-cranelift
```

```bash
env MNCS_LIBRARY_PATH=.:../mncs-stdlib/library ../mncs-language/target/release/mncs experiment run mncs/crypto/sig.mncs --backend mncs-research-bytecode --corpus corpora/crypto-sig-corpus.json --output-dir target/experiments/sig/mncs-research-bytecode --grant-crypto crypto_verify
```

```bash
../mncs-language/target/release/mncs run-app verification/check.json --no-cache --grant-process executor=../mncs-language/target/release/mncs --grant-structured reports --step-budget 100000000 -- ../mncs-language/target/release/mncs
```

Declared capabilities (declarations do not establish execution health):

- `crypto-semantics/0.1` — mncs-library (experimental)

Semantic sources and ownership: `.mncs/projections.json`.
<!-- MNCS:generated:end -->

Canonical cryptographic abstraction for MNCS: typed values, explicit
effects, precise failure semantics, and authoritative verification —
over established primitives, never reinvented ones.

## What Crypto owns

Cryptographic semantics and safe typed interfaces:

- algorithm identities (`HashAlg`, `MacAlg`, `KdfAlg`, `SigAlg` — never
  bare strings);
- semantic value types (`Digest`, `HmacKey`, `Tag`, `ShortTag`,
  `PublicKey`, `Signature`) that make size and secrecy misuse
  statically impossible or structurally rejected;
- operation contracts (SHA-256, HMAC-SHA-256, HKDF-SHA-256, Ed25519
  verification) as standardized compositions;
- result/error semantics (`CryptoError` codes carry no secret bytes);
- hex projections for public values only (no text path exists for
  secret key material);
- deterministic test entropy with an explicit production boundary.

## What Crypto does not own

- Primitive implementation: SHA-256 compression lives in
  `mncs.std.sha256`; host-backed operations run through the executor's
  vetted backends (RustCrypto `sha2 0.10.9`, `ed25519-dalek 2.2.0`).
- Secret management, persistence, protocols, certificates, encoding
  libraries, orchestration. See `docs/ARCHITECTURE.md` for boundaries
  with Data, Store, Fabric, and Forge.
- Production randomness: the toolchain currently grants no OS CSPRNG,
  so this repository offers no production secret generation. Tests use
  injected `TestEntropy`. See `docs/SECURITY.md` and `CRYPTO-PRESS-RNG`.

## Layout

- `mncs/crypto/` — native modules: `types`, `buffer`, `encode`,
  `hash`, `hmac`, `hkdf`, `sig`, `random`.
- `tests/crypto/` — six native suites with 41 cases.
- `corpora/` — four frozen public vector sets and the Cranelift HKDF subset.
- `verification/` — native drift, canary and grant checks plus regression tests.

## Verification

Run the project entry commands in order from the checkout root. Use
sibling Language (release CLI), Test and Stdlib checkouts. The manifest
lists the same commands. Use a clean `target/suites/` directory so that
the canary check sees exactly the six new JSON reports. It scans up to
256 KiB per file and rejects larger, empty or unexpected inputs.

The no-grant application needs the MNCS process provider. It runs the
same signature corpus without granting verification, requires the
expected nonzero child exit and validates all seven outcomes. Its
structured decoder consumes the final cases section because the embedded
compiler artifact exceeds the single-string limit. A changed output
layout or a truncated capture fails the check. See
[verification details](verification/README.md).

The [independent study](https://github.com/epi13/mncs-reference-studies/tree/6886e6e32b0eb75fea2e51fcbd40409831c6f860/experimental/native-oracles/mncs-crypto)
checks the publications and compares all saved observations. Run it
with `--reports` after the native commands, and before accepting any
change to the frozen vectors.

The full verification covers the following checks.

1. corpora in sync with the pinned-vector generator;
2. every pin agrees with the independent host oracle (OpenSSL-backed
   `hashlib`/`hmac`, `cryptography` for Ed25519);
3. all six `mncs test` suites PASS (unknown is failure here);
4. every corpus case meets expectations with bit-exact returned values
   across all three backends (wasm, bytecode, cranelift), except two
   documented backend restrictions;
5. the sig corpus passes with `--grant-crypto` and fails closed
   without it (5 unsupported, 2 pure-shape refusals);
6. the test-entropy canary never appears in suite output.

The ten applicable experiment reports currently retain UNKNOWN compiler
obligations. All 48 observed outputs match their expected values. No
empty signature runs are counted on unsupported backends.

Known-answer sources: FIPS 180-4 (SHA-256), RFC 4231 (HMAC cases
1–7 incl. truncation and long keys), RFC 5869 appendix A cases 1–3,
RFC 8032 section 7 tests 1–3. Pins were cross-checked against the RFC
texts, not only against the oracle.

## Pressures

Genuine toolchain gaps found by this work are recorded in
`docs/LANGUAGE_PRESSURES.md` with minimal reproducers — notably the
absence of a CSPRNG grant, of constant-time comparison, of secret
types, and two backend restrictions discovered during agreement runs.
