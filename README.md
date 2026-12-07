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
