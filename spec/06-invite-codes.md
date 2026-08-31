# 06 — Invite codes

The `spiek:` code is how a conversation is handed to another person: paste it,
scan it, tap it. It is a string, not an on-chain object.

## Grammar

```
spiek:chat:<channel-id>
spiek:dm:<channel-id>                      (accepted alias of chat)
spiek:group:<channel-id>
spiek:group:<channel-id>:<group-key>
```

- `<channel-id>`: exactly 40 lowercase hex characters (a 20-byte channel id).
- `<group-key>`: exactly 64 lowercase hex characters (a 32-byte AES-256 key,
  see [05 — Encryption](05-encryption.md)). Only the `group` form may carry
  a key; a `chat`/`dm` code with a fourth segment MUST be rejected.
- Parsers SHOULD accept surrounding whitespace and treat the scheme, the kind
  word and the hex case-insensitively, normalising hex to lowercase. Encoders
  MUST emit lowercase.
- Anything else — wrong segment count, non-hex, wrong lengths, a key of the
  wrong size — MUST be rejected whole. There is no partial acceptance; the
  fuzz suites in all three clients pin this.

## Semantics

- `spiek:chat:<id>` — join a direct-message channel. The joiner broadcasts an
  `open` on it; the DM pairs up when the other side's key is seen.
- `spiek:group:<id>` — join a **public** group: plaintext records, readable
  and writable by anyone holding the code.
- `spiek:group:<id>:<key>` — join an **encrypted** group: store the key,
  seal every non-`open` record under it, read the entire history. Loading
  this form for a group already followed keylessly adopts the key.

Creating a group in a current-generation client generates the key and emits
the keyed form; the keyless form remains valid for older or deliberately
public groups.

## Safety rules for clients

- Loading a code broadcasts a transaction (the `open`, with its fees). A code
  arriving through a deep link or any external channel MUST be confirmed by
  the user before anything is broadcast; an in-app paste-and-tap is already a
  deliberate act.
- The keyed group form contains the group secret. Clients SHOULD say so where
  the code is shown (the reference wording: *it holds the group key, so
  everyone with the invite can read the group*) and MUST NOT log or transmit
  codes anywhere beyond the user's explicit share action.
