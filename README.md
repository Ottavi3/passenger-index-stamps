# Passenger Index — Public Forecast Ledger Stamp Chain

This repository is the independent public Git clock for [Passenger Index](https://passengerindex.com) daily air-travel demand, capacity, and airport throughput forecast ledgers.

## What Is Published Here
- `stamps/<YYYY-MM-DD>.json` — Daily canonical JSON stamps fixing the exact SHA-256 hash and line count of each internal forecast ledger manifest (`tsa_forecast`, `capacity`, `demand_index`, `nowcast_preview`), chained to the previous day's `prev_root`.
- `stamps/stamps.jsonl` — Append-only index of every daily stamp root and UTC timestamp.
- `stamps/*.ots` — OpenTimestamps proofs anchoring daily stamp roots to Bitcoin blocks (upgraded automatically once confirmed).

**Zero proprietary forecast values are published here** — only cryptographic hashes proving that every historical forecast was issued prior to the corresponding airline earnings release or federal data publication, with zero look-ahead bias or retroactive revision.

## How Institutional Evaluators Verify a Ledger
1. Confirm the Git commit timestamp on GitHub for a given `stamps/<YYYY-MM-DD>.json` file.
2. Verify any accompanying `.ots` proof independently against Bitcoin:
   ```bash
   pip install opentimestamps-client
   ots verify stamps/2026-12-09.json.ots
   ```
3. Recompute the SHA-256 of the delivered forecast ledger manifest lines (`0..lines`) and confirm it matches `ledgers.<name>.sha256` and the chained `root` hash in the corresponding day's stamp.

For Institutional & Quant Feed evaluation packs, contact `contact@passengerindex.com`.
