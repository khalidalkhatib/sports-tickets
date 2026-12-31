# Sports tickets: Khalid & Beshr

The shared record of the tickets we buy and resell, and how the money is split. **This repo is the single source of truth.** Claude (Khalid's) and ChatGPT (Beshr's) both read from it.

- **Where we stand right now:** [`LEDGER.md`](LEDGER.md)
- **How the split works:** [`RULES.md`](RULES.md)
- **The raw records:** [`data/`](data)

## The data files

| File | One row per | Columns |
|---|---|---|
| `data/purchases.csv` | batch bought from the seller | `id, season, date, cost, paid_by, note` |
| `data/games.csv` | game in a batch | `id, season, batch, game, game_date, seats, attended` |
| `data/sales.csv` | sale of seats or parking | `id, season, game, sell_date, qty, kind (seats/parking), price, note` |
| `data/payouts.csv` | money actually received | `id, season, date, amount, batch, source, received_by` |
| `data/transfers.csv` | money sent between us | `id, season, date, amount, from, to, note` |

A sale is what we sold something for. A payout is the money that actually landed and who got it. For a Zelle or Venmo sale they are the same amount on the same day. For Ticketmaster, the payout arrives about a week after the game, so log the sale when it sells and the payout when the deposit lands.

## Adding something

1. Add a row to the right CSV file. Give it a new unique `id`, and use the batch `id` from `purchases.csv`.
2. Run `python3 ledger.py` to rebuild `LEDGER.md` (or update it by following `RULES.md`).
3. Commit both **straight to `main`** and push. No branches or pull requests: Khalid and Beshr have both asked that every update land on `main` by itself, so neither of us has to merge anything.

**Only one person logs each thing.** If we each tell our own AI about the same sale, it gets counted twice. Default: whoever got the money logs it.

## Instructions for an AI assistant reading this repo

- Read `RULES.md` before answering any question about who owes whom.
- Answer "where do we stand?" from `LEDGER.md`. If it looks out of date (the CSVs have rows it doesn't reflect), recompute by following `RULES.md`, or run `ledger.py`.
- When we tell you about a new purchase, sale, payout or transfer, add it and **commit and push it to `main` right away, without asking us to merge**. Put what was added in the commit message (for example "Knicks 3/4: 2 seats sold for $1,700"). If you can't write to the repo, say so plainly and give us the exact rows to add, so nothing is silently left out.
- Follow the columns above exactly and keep each file sorted by season and then date. Never edit `LEDGER.md` by hand.
- Before adding a sale or payout, check that it isn't already in the files.
- Amounts are U.S. dollars, after fees.
