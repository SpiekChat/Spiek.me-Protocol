# 02 — The envelope

Every Spiek record is one output of a Bitcoin SV transaction: an unspendable
`OP_FALSE OP_RETURN` output whose script carries the envelope. Protocol
version: **2**.

## Layout

Each element after `OP_RETURN` is a **minimal data push** (see *Push-data
framing* below):

```
OP_FALSE OP_RETURN "spiek" <version> <kind> <channel:20> <prev:32> <op> <payload> [<ref:32>]
```

| # | Element | Size | Content |
| --- | --- | --- | --- |
| — | marker | 2 | `0x00 0x6a` (`OP_FALSE OP_RETURN`) |
| 0 | prefix | 5 | the ASCII bytes `spiek` (`73 70 69 65 6b`) |
| 1 | version | 1 | `0x02` |
| 2 | kind | 1 | `0` note · `1` dm · `2` group |
| 3 | channel | 20 | the channel id |
| 4 | prev | 32 | the sender's previous txid in this channel, little-endian; 32 zero bytes for a sender's first record in a channel |
| 5 | op | 1 | the operation, see [03 — Operations](03-operations.md) |
| 6 | payload | 0–n | operation-defined bytes |
| 7 | ref | 32 | optional; the referenced txid, little-endian. Present exactly when the operation requires or carries a reference |

A conforming decoder MUST:

- require the script to start `0x00 0x6a`;
- parse exactly 7 or 8 pushes after the marker — any other count is not a
  Spiek record;
- check prefix, a 1-byte version equal to `2`, a known kind, a 20-byte
  channel, a 32-byte prev, a known op, and — when the 8th push is present —
  a 32-byte ref;
- reject (treat as not-a-record) on any violation rather than guess.

The fixed opening bytes every Spiek output starts with are therefore:

```
00 6a 05 73 70 69 65 6b 01 02
```

which is what an indexer can match on.

## Push-data framing

"Minimal data push" means the shortest Bitcoin push opcode for the length:

| Length | Encoding |
| --- | --- |
| 0 | `OP_0` (`0x00`) |
| 1–75 | `<len>` then the bytes |
| 76–255 | `OP_PUSHDATA1 <len:1>` then the bytes |
| 256–65535 | `OP_PUSHDATA2 <len:2 little-endian>` then the bytes |
| 65536+ | `OP_PUSHDATA4 <len:4 little-endian>` then the bytes |

A conforming reader MUST reject non-minimal encodings (e.g. `OP_PUSHDATA1`
for a length ≤ 75) and MUST reject any push whose declared length runs past
the end of the script — a lying length prefix is an attack, not a record.
The fuzz suites in all three clients pin this behaviour.

## Txid byte order

`prev` and `ref` carry txids in **little-endian** byte order (the order
transactions hash in), i.e. the reverse of the hex people read on block
explorers. Implementations MUST reverse when displaying or comparing against
display-form txids.

## Transaction shape

The envelope output carries 0 satoshis. The rest of the transaction is
ordinary: funding inputs signed by the sender's key, an optional dust output
to the peer's hash160 (which is how a DM peer discovers the chat by watching
their own address, and how in-chat payments travel), optional operator-fee
outputs (client policy, out of scope here), and change back to the sender.
The reference vectors pin complete signed transactions.
