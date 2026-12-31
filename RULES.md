# How the split works

Khalid and Beshr resell Dallas Mavericks (and sometimes Stars) tickets together. These rules decide who gets what. `ledger.py` applies them exactly; any AI answering questions about this repo should apply them the same way.

## The basics

1. **Beshr pays for the tickets.** Each purchase from the seller is a **batch** (one game or several, bought at one price). Its cost is what Beshr needs to get back from that batch.
2. **Each batch stands on its own.** Money from a game counts only toward the batch that game came from.
3. **Payback first.** Money from a batch goes to Beshr until that batch's cost is fully paid back.
4. **Then profit, 50/50.** Once a batch is paid back, every further dollar from it is profit, split 50/50 between Beshr and Khalid, even if another batch is still short.
5. **Losses are split too.** When a batch's last game has passed and the batch brought in less than it cost, the shortfall is a loss split 50/50: Khalid owes Beshr half of it. Before the last game, a shortfall is only "still paying back", not a loss. Money that arrives later for a finished batch goes to Beshr, and the loss shrinks by that amount.
6. **Count what was actually received.** Use the payout amount after Ticketmaster's fees (or the Zelle/Venmo amount), never the listing price.
7. **Extra costs belong to their batch.** For example, the $144 gold parking bought for the Blazers 12/10 game is added to Batch 4's cost.
8. **Games we attend ourselves** bring in $0 for those seats, so they count as part of that batch's loss. They are marked `attended = yes` in `data/games.csv`.

## Who is holding the money

- Ticketmaster payouts go into **Khalid's** bank account (`received_by = Khalid`). Khalid then forwards Beshr's part by Zelle.
- Zelle and Venmo sales usually go to **Beshr** (`received_by = Beshr`).
- Money sent between the two of them goes in `data/transfers.csv`.

The **balance between them** works out as follows:
- For each payout Beshr received: + Khalid's profit share (owed to Khalid).
- For each payout Khalid received: − Beshr's part (payback + Beshr's profit share).
- For each loss split: − half the loss.
- For each transfer from Beshr to Khalid: − the amount. From Khalid to Beshr: + the amount.

Positive = Beshr sends Khalid that much. Negative = Khalid sends Beshr that much. Zero = even.

## Season

Records are grouped by NBA season (`2025-26`, `2026-27`, …). Each season is settled separately.
