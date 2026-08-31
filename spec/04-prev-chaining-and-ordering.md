# 04 — Prev-chaining and ordering

## The per-sender chain

Every record carries `prev`: the txid (little-endian) of the **same sender's
previous record in the same channel**, or 32 zero bytes for that sender's
first record there. This gives each (sender, channel) pair an append-only
hash chain:

- A reader that holds a sender's latest record can walk backwards through
  everything that sender wrote in the channel, without trusting an index to
  be complete.
- A gap is detectable: if a record's `prev` names a txid the reader has not
  seen, the reader knows it is missing history and can fetch it.
- A writer MUST set `prev` to its own last txid in the channel at compose
  time. Two writers never contend — the chain is per sender, so no
  coordination or locking exists at the protocol level.

Clients keep their own `myprev` bookkeeping per channel; after a restore from
phrase, the chain is rebuilt by scanning.

## The sort key

Display order is computed, not trusted from arrival. All three reference
clients share one sort key so conversations render identically:

```
sort(height, pos, time) =
    height * 1e6 + min(pos, 999999)     when the record is confirmed
    1e15 + time                          when unconfirmed
```

- `height` is the block height, `pos` the transaction's position in the
  block, `time` the client-observed Unix time in seconds.
- Confirmed records sort by chain position. `pos` is clamped below the
  per-height stride (1e6): a block with more than a million transactions
  would otherwise overflow into the next height's range. Beyond the clamp,
  intra-block order falls back to arrival — an accepted, documented
  imprecision that keeps every previously computed key stable.
- Unconfirmed records sort after every confirmed record, ordered by arrival.
- The key fits in an IEEE-754 double without precision loss for realistic
  heights, which is why the stride was not widened to 1e9.

`vectors/vectors.json` pins the function over representative inputs.

## Unread and read state

Read state is local. The protocol defines nothing about receipts — there are
none, by design: a read receipt would be one more permanent public record.
