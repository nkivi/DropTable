# Changelog

## Unreleased

- Check safe batch sizes with `getRollLimit()`.
  - Accounts for the largest possible rolls inside nested tables.
- Roll batches faster in pools that use stock alone.
- Catch invalid save keys when building a table.
- Fix rounding around 100% soft pity odds.
  - Keep tiny drop chances when pity leaves room for them.

## 1.0.0

First Wally release of `nkivi/droptable`.

- Build weighted loot tables in code or load them from data.
- Drop fixed or random item quantities.
- Add a chance to drop nothing.
- Nest and reuse loot tables.
  - Roll a child table multiple times from a single drop.
- Make a reward due after a set number of rolls with hard pity.
- Boost odds after a streak of misses with soft pity.
  - Use fixed increases or a custom curve.
- Share a pity counter across several rewards.
- Limit how many times each player can get a reward.
- Save, restore, or reset a player's pity and stock.
- Roll once or in batches.
  - Carry pity and stock through the batch and optionally combine matching rewards.
- Preview the next roll with `getPreview()`.
  - See current odds, remaining stock, and first-draw odds inside each branch.
- Replay rolls with a seed or supply your own random number source.
  - Save and resume a seeded sequence partway through.
