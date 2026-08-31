# 03 — Operations

The `op` byte names what a record does. Eight operations exist in protocol
version 2:

| op | name | payload | ref | meaning |
| --- | --- | --- | --- | --- |
| 1 | `msg` | UTF-8 text (may be empty) | optional | a message; with a ref it is a reply to that record |
| 2 | `media` | media pointer (JSON, see below) | optional | an image; the bytes live in a separate 1Sat Ordinals inscription |
| 3 | `react` | UTF-8 emoji | **required** | a reaction to the referenced record |
| 4 | `edit` | UTF-8 replacement text | **required** | replaces the referenced record's text |
| 5 | `del` | empty | **required** | withdraws the referenced record from view |
| 6 | `profile` | profile JSON | — | publishes display name/bio for the sender |
| 7 | `open` | sender's compressed public key (33 bytes) | — | announces the sender and their key on a channel |
| 8 | `emsg` | AES-256-GCM blob | — (never on the outer envelope) | an encrypted record; the plaintext is a nested inner record, see [05 — Encryption](05-encryption.md) |

Rules a conforming implementation MUST apply:

- **Ref discipline.** `react`, `edit` and `del` MUST carry a 32-byte ref;
  a record of those ops without one is invalid. Any present ref MUST be
  32 bytes.
- **`emsg` never nests.** The inner record inside an `emsg` MUST NOT itself
  be an `emsg`; decoders MUST reject such plaintext.
- **Author-only mutation.** An `edit` or `del` only applies when its sender
  equals the sender of the referenced record. A `react` may come from anyone
  in the channel. Non-applying mutations are ignored, not errors.
- **Withdraw semantics.** `del` removes a message *from view*. The original
  record remains on the chain forever; clients MUST NOT present `del` as
  deletion from the chain. The reference clients label it **withdraw**
  ("removes it from view, not from the chain").
- **Edits stack by time.** The latest applying `edit` wins; clients SHOULD
  mark edited messages as edited.
- **`open` is the handshake.** Joining or creating a channel broadcasts an
  `open` carrying the sender's public key, which is what makes encrypted
  DMs possible ([05 — Encryption](05-encryption.md)) and what puts a group
  member on the channel. `open` is always plaintext, in every channel kind —
  it is the discovery record.

## Media pointer

A `media` payload is a compact binary pointer at a 1Sat Ordinals inscription
that holds the actual bytes:

```
<txid: 32 bytes, little-endian> <vout: 4 bytes, little-endian> <caption: UTF-8, may be empty>
```

A decoder MUST reject a payload shorter than 36 bytes. The inscription itself
is an ordinary 1-satoshi Ordinals output inscribed by the sender, carrying
the image bytes and their MIME type in the standard Ordinals envelope.
Clients enforce their own size and type limits; the protocol only defines the
pointer. The codec is pinned by the reference vectors.

## Profile

A `profile` payload is JSON with optional `name` and `bio` strings. A client
SHOULD apply the latest profile per sender and MUST attribute it to the
signing sender, never to a name the payload claims.
