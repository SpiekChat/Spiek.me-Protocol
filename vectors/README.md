# Golden vectors

These files are the conformance suite. An implementation that reproduces all
of them byte for byte implements the protocol; each of the three reference
clients (web/JavaScript, iOS/Swift, Android/Kotlin) runs them in CI on every
push.

| File | Pins | Produced by |
| --- | --- | --- |
| `vectors.json` | hashes, phrase keys, WIF, addresses, push-data framing, signatures over SHA-256d, ECDH conversation keys, AES-GCM, envelopes, codecs, the sort key, complete signed transactions | the original web client's JavaScript, run in Node — the reference implementation the native ports were built against |
| `v13_vectors.json` | BIP-39 seed and key derivation, the legacy phrase scheme, chat fingerprints, the QR encoder | same provenance |
| `group_vectors.json` | the encrypted-group cipher: AES-256-GCM with the Spiek wire layout (32-byte IV ‖ ciphertext ‖ 16-byte tag) over canonical inner records — 8 positive vectors and 4 negatives that MUST fail (wrong key, flipped tag bit, truncation, under-length blob) | **Node/OpenSSL — independent of all three clients.** Passing these demonstrates interoperability with a fourth implementation, not self-agreement |

## How the clients consume them

- **Web**: `tests/behaviour-tests.mjs` and `tests/group-vector-tests.mjs`
  lift the real decoders out of `spiek.html` and run them against these
  files; `tests/fuzz-tests.mjs` mutates them.
- **iOS**: `SpiekCoreTests` (`Vectors.swift`, `GroupVectorTests.swift`,
  `FuzzTests.swift`) — `swift test`, 169 tests.
- **Android**: `core/src/test` (`VectorChecks`, `GroupVectorChecks`,
  `FuzzChecks`, engine scenarios) — `./gradlew :core:test`, or without any
  test runner: `me.spiek.core.VectorRunner` on a bare JDK.

## Regenerating

`group_vectors.json` is deterministic: the generator
(`tests/make-group-vectors.mjs` in the web repository) derives every key, IV
and payload from SHA-256 of fixed labels, so re-running it yields a
byte-identical file. The other two files are frozen snapshots of the
reference implementation's output; they are history, not build artifacts —
do not regenerate them.
