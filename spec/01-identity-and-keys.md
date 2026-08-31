# 01 — Identity and keys

The key words MUST, MUST NOT, SHOULD and MAY are to be read as in RFC 2119.
Protocol version: **2** (see [02 — The envelope](02-envelope.md)).

## One key is the account

A Spiek account is a single secp256k1 private key. There are no usernames,
no registration and no server-side account state. Everything an implementation
needs — identity, payment address, encryption keys — derives from this one
key:

- **Public key**: the compressed 33-byte SEC encoding of the key's point.
  Published on chain by `open` and `profile` records (see
  [03 — Operations](03-operations.md)).
- **Identity (hash160)**: `RIPEMD160(SHA256(compressed public key))`,
  20 bytes. Rendered as 40 lowercase hex characters wherever the protocol
  speaks about a sender.
- **Address**: Base58Check of the hash160 with version byte `0x00` (mainnet
  P2PKH). Implementations MUST refuse any other version byte when decoding an
  address into a pay-to hash: P2SH, testnet and altcoin addresses carry the
  same 20-byte payload and would burn coins.

## Recovery phrases

Two phrase schemes exist in the wild; implementations that restore accounts
MUST support both:

- **BIP-39** (current): standard 12-word mnemonic; the account key is derived
  per BIP-39/BIP-32 as pinned in `vectors/v13_vectors.json`.
- **Legacy** (pre-v13 accounts): the account key is
  `SHA256(phrase as UTF-8)`. Restoring MUST try BIP-39 first for a valid
  BIP-39 wordlist phrase, and implementations SHOULD offer a "force legacy"
  path so an account written down before BIP-39 stays reachable.

WIF import/export of the raw key MUST round-trip with the phrase-derived key
(`vectors/v13_vectors.json` pins both directions).

## Channels

A conversation lives on a **channel id**: 20 bytes, rendered as 40 lowercase
hex characters.

- **Direct messages and groups**: the creator draws the id from a
  cryptographically secure random source.
- **Notes-to-self**: the channel id IS the owner's hash160. This makes the
  notes channel discoverable by its owner without any lookup — and public as
  an id, which is why notes encrypt by default (see
  [05 — Encryption](05-encryption.md)).

A channel id can be turned into a watch address (Base58Check, version `0x00`,
payload = the id) so a client can discover records addressed to a group or a
not-yet-claimed DM purely by watching that address.

## Sender attribution

Every record is a transaction signed by its sender's key. The sender of a
record is the hash160 of the public key that signed the transaction's first
input — never a name a payload claims. All trust rules in
[05 — Encryption](05-encryption.md) build on this.
