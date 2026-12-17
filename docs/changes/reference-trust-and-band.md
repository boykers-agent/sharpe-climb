# Trust the reference book more, trade only past a wider band

The head's final book blends three opinions: the daily reference sleeves
(anchor/drift/challenger), the execution layer's repricing of that reference,
and the joint book's own prefix forecast. One-at-a-time sweeps on the public
samples said each layer was under-trusting the reference and over-trading
small repricings:

- joint book: `REFERENCE` 55 -> 75 (the reference opinion weighs more against
  the prefix forecast), `AVERSION` 38 -> 48 (the gross bonus was filling the
  book with low-alpha legs; a smaller, cleaner book scores better),
  `LONG_RUN` 0.75 -> 0.9 (variance ahead leans on the long-run level).
- index: `OUTER_HEAD_W` 0.3 -> 0.5 and `ANCHOR_W` 0.35 -> 0.55 (more of the
  baseline sleeves, less challenger).
- execution: `HEAD_ANCHOR` 0.2 -> 0.3 and the no-trade `BAND` 1.4 -> 2.5
  (skip repricings that do not clear 2.5x their cost).

Public samples (32 paths, paired against head 314aa82): Sharpe 6.70 -> 6.84,
delta +0.144 (SE 0.082), delta at double costs +0.200, mean gross 0.522,
turnover 0.0027/h vs 0.0030/h. The same samples shifted by 24/72/120 hours
and mirrored give deltas +0.028/+0.032/+0.077 and +0.137/+0.024, all
positive, double-cost deltas positive throughout. Honest read: the gain is
real but small, likely below the acceptance margin on its own; it is a
calibration step, not a new signal.
