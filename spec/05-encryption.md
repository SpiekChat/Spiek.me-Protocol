# 05 — Encryption

Three encrypted forms exist, all sharing one cipher, one wire format and one
inner codec. The only thing that differs is where the key comes from:

| Form | Key source | Since |
| --- | --- | --- |
| Direct message | ECDH between the two parties' keys | v2 |
| Notes-to-self | ECDH of the owner's key with itself | v2 |
| Encrypted group | 32-byte random key carried in the invite code | client generation v20 / 1.20 / 1.21 |

## The cipher and wire format

AES-256-GCM. The sealed blob that becomes an `emsg` payload is:

```
IV (32 bytes) ‖ ciphertext ‖ tag (16 bytes)
```

The IV is 32 random bytes per message. GCM defines IVs of any length: an IV
that is not 96 bits is expanded to the initial counter J0 via GHASH, exactly
per the GCM specification (NIST SP 800-38D §7.1). Platform APIs that insist
on 12-byte nonces cannot be used as-is; the reference clients implement
counter mode + GHASH over the platform's raw AES block cipher. Node/OpenSSL
handles long IVs natively, which is how the independent group vectors were
produced.

A decoder MUST reject a blob shorter than 48 bytes (IV + tag) and MUST fail
on any authentication mismatch. Decryption failure is not an error condition
for the channel: the record renders as *unreadable* and life goes on.

## The inner record

The plaintext inside an `emsg` is a nested record in the same push-data
framing as the outer envelope (see [02 — The envelope](02-envelope.md)):

```
push(version=2) ‖ push(op) ‖ push(payload) [‖ push(ref:32)]
```

Rules: 3 or 4 pushes exactly; version 1 byte equal to `2`; op 1 byte, a known
op that is **not** `emsg`; a present ref MUST be 32 bytes; `react`/`edit`/
`del` MUST carry one. `vectors/group_vectors.json` pins this codec through
the group cipher, and the main vector set pins it through the ECDH path.

**Why the ref moves inside:** an encrypted reply, reaction, edit or withdraw
would leak its target if the ref stayed on the outer envelope. Inside the
sealed record, the chain shows *that* something was said, not *about what*.

## Direct messages: the ECDH lifecycle

1. **Key announcement.** Each side's `open` (and every signed record)
   carries/derives their public key. A DM starts plaintext: before the peer's
   key is known there is nothing to encrypt to.
2. **Conversation key.** `SHA256(compressed shared point)` of
   `ECDH(own private key, peer public key)` — 32 bytes, symmetric, identical
   on both sides.
3. **Encrypt by default.** As soon as the peer's key is known, `msg`, `media`
   and `edit` records are sealed (op becomes `emsg`). `open` stays plaintext
   by definition; in v2 DMs, reactions and withdrawals also stay plaintext —
   too small to hide anything, and their refs are useful in the clear there.
   A per-chat *plain* flag lets the user opt out of encryption.
4. **Key adoption is guarded.** A peer key is only believed when the
   announcing record's own signature vouches for it (the key that signed the
   transaction hashes to the announcing sender), and only while the peer seat
   is free. A conflicting later announcement is refused and the refusal is
   pinned visibly (`peerKeyConflict`), so a takeover attempt cannot quietly
   succeed. The Android/iOS engine scenarios pin five hardening rules.
5. **Notes-to-self** run the same machinery with the owner's own key on both
   sides, so a public channel id (the owner's hash160) still yields a private
   diary. The plain flag applies there too.

## Encrypted groups (v20 / 1.20 / 1.21)

A group has no pairwise keys — its secret is a **32-byte random group key**,
generated at group creation and carried in the invite code
(see [06 — Invite codes](06-invite-codes.md)):

```
spiek:group:<40-hex-channel-id>:<64-hex-key>
```

- **Scope of encryption.** In a group that holds a key, **every** record
  except `open` is sealed under it — messages, media, reactions, edits,
  withdrawals. (Broader than DMs on purpose: the group cipher costs nothing
  extra, and a plaintext reaction would leak the emoji and its target.)
  `open` stays plaintext: it is how membership is discovered.
- **Joining.** A keyed invite stores the key; the joiner reads the entire
  history. A keyless invite to the same channel joins as a reader of
  ciphertext: records render *unreadable*. Loading the fuller (keyed) code
  later adopts the key and opens earlier records — nothing is re-sent.
- **Keyless groups remain valid.** Groups created before this generation, or
  shared deliberately without the key, are public: plaintext records, stored
  on the chain in the clear, exactly as v2 always allowed. Both forms coexist
  on the same protocol version; no on-chain format changed.
- **The key never touches the chain.** It lives in the invite string and in
  each member's local channel row.

### What this is, and is not

This is **group privacy**, not end-to-end secrecy, and clients MUST say so in
their UI (the reference wording: *encrypted group — everyone with the invite
can read* versus *public group — permanently stored on-chain*):

- The invite IS the key. Everyone who ever holds the invite reads everything,
  past and future.
- There is no member revocation and no forward secrecy: the key is static for
  the life of the group.
- Metadata (channel id, senders, timing, sizes) stays public regardless.

Key rotation is under design as a protocol revision and is intentionally not
in this document.

## Conformance

`vectors/group_vectors.json` carries 8 positive vectors (decrypt + inner
record must match exactly) and 4 negative vectors (wrong key, flipped tag
bit, truncation, under-length blob — all MUST fail). The ciphertexts were
generated by an implementation independent of all three clients, so passing
them demonstrates interoperability, not self-agreement.
