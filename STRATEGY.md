# STRATEGY.md — patient trend rider

## The game as scored

Score = final BTC × (1 − worst drawdown). Losing little matters as much as
winning: a bot that makes 8% and gives back 4% scores worse than one that
makes 5% steadily. So this bot is built to lose little first and win second.

## Decisions

One decision per candle line, for that line's asset (ETH, SOL or RAY, quoted
in BTC). The bot keeps an exact replica of its own ledger state — BTC
balance, positions, pending orders — so every buy is sized off total
holdings E and every fill is tracked at the next candle's open, exactly as
the grader's engine does it. Prices, quantities and balances are Python
ints (pBTC); no float touches them.

**Enter** — only when both legs agree:

- the 16-candle average close is above the 48-candle average close, and
- the close is at least 2.5% above the close 24 candles ago.

Both legs must agree, so noise and one-candle spikes never open a position.
Buy 33% of total holdings. At most one position per asset.

**Exit** — whichever comes first:

- the 16-candle average falls back under the 48-candle average, or
- the close falls 5% under the position's peak close (trailing stop), or
- the 24-candle return falls to −1.5% or worse.

Sell 100%.

**Guard** — if total holdings fall 5% under their peak, flatten every
position and pause new buys for 12 steps, then re-arm the guard from the
new, lower level.

**End of window** — never open a position in the last 8 steps: an order
decided on the last step never fills, and a late position has no time to pay.

## Why these numbers

Tuned on the practice window (Dec 1–4) and stress-checked on a mirrored
downtrend and shuffled trendless windows. The one-candle momentum baseline
scores 0.62 on the practice window by trading 440 times; this bot scores
about 1.03 with 6 trades and a 1.8% worst drawdown. On the mirrored
downtrend it keeps about 0.98 BTC; on shuffled windows about 0.99–1.02;
on a flat-then-crash window it never enters and keeps 1.00. The score sits
on a plateau around these values (entry 2.0–3.0%, trailing stop 4–7% all
score within 0.003), so the result does not depend on a knife-edge setting.

## What it does not do

No fitted model, no per-asset special case, no lookahead (every decision
uses only closes already received), no randomness, no network. Deterministic:
the same candles give the same decisions every run.
