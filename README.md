# TrendMark prediction ledger anchors

Every Monday TrendMark publishes predictions about developer-tool usage before the outcome is known. Each prediction is
hashed into a chain, so the last hash of a week (`tipHash`) fixes every prediction made up to that point.

This repository keeps one file per week with that `tipHash`, plus an [OpenTimestamps](https://opentimestamps.org) proof
(`.ots`) that ties the file to a Bitcoin block. Neither TrendMark nor GitHub can change the date in that proof.

The proof shows when a file was anchored, which can be later than `issuedAt`. Weeks 2026-W46 to 2026-W49 were issued
before this repository existed and were anchored together on its first day.

## How to verify

1. Install the client: `pip install opentimestamps-client`
2. `ots verify weeks/2026-W50.txt.ots` prints the Bitcoin block time once the proof is complete (about a day after the anchor).
3. Compare `tipHash` in the file with `https://trendmark.app/api/ledger/weeks`, and recompute each prediction hash from the
   `canonical` text published at https://trendmark.app/ledger.

## Citation cards

TrendMark also freezes its citation cards once a week (`https://trendmark.app/cite/...`). Each frozen card is stored byte for
byte and identified by the SHA-256 of its JSON. `cites/<week>.txt` lists every card frozen that week as
`<sha256> <kind> <key>` and a `digest` (SHA-256 of those lines), with an OpenTimestamps proof. If more cards are frozen later in
the same week, a new `cites/<week>-2.txt` is added and the earlier file stays as it was.

To check a card: download `https://trendmark.app/card/<kind>/<key>/<week>.json`, run `sha256sum` on it, and find the hash in
the week file.
