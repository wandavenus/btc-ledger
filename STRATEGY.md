# STRATEGY.md — buy the open, ride the trend, stop out on the turn (v2)

## The game as scored

Score = final BTC × (1 − worst drawdown), and only the top 3 of 8,007
entries are paid. A cautious bot that scores 1.03 on an uptrend and 0.98 on
a downtrend wins nothing either way. This bot is built to take the whole
move when the window trends, and to cut the loss short when it does not:
it buys at the first step and then only exits, never re-enters.

## Decisions

One decision per candle line, for that line's asset (ETH, SOL or RAY, quoted
in BTC). The bot keeps an exact replica of its own ledger state — BTC
balance, positions, pending orders — so every buy is sized off total
holdings E and every fill is tracked at the next candle's open, exactly as
the grader's engine does it. Prices, quantities and balances are Python
ints (pBTC); no float touches them.

**Enter** — at step 0 only: buy 33% of total holdings in each asset, so
the whole starting BTC is working from the first candle. After that it
never buys again.

**Exit** — whichever comes first:

- trailing stop: the close falls 5% under the position's peak close since
  it filled — sell 100%.
- equity guard: total holdings fall 5% under their peak — flatten every
  position, then re-arm the guard from the new, lower level.

There is no moving-average exit and no re-entry: both were tried and both
cost more than they save (see below).

## Why these numbers

Tuned on the practice window (Dec 1–4) and stress-checked on a mirrored
downtrend and shuffled trendless windows. On the practice window this bot
scores about **1.054 BTC** (final 1.081, worst drawdown 2.5%, 3 trades),
against 1.033 for the cautious v1 trend rider and 0.62 for the kit's
one-candle momentum baseline (440 trades). On the mirrored downtrend it
keeps about 0.92 BTC (a plain buy-and-hold keeps 0.82); on shuffled windows
about 1.03–1.06.

What was tried and rejected:

- Faster trend signals (MA 8/24, 6/18, 4/16): 15–50 trades, worse on
  every window — each trade pays 0.3% and fills at the next open.
- Asymmetric entries (enter fast, exit slow): up to 69 trades, practice
  score under 1.01.
- Adding a slow moving-average exit to this bot: practice score falls to
  0.97, because it sells the uptrend too early.
- Pyramid adds on a strengthening trend: practice score falls to 1.017,
  because the adds buy late and get stopped out.
- Trailing stop at 3%: practice score falls to 0.98 (stops trigger on
  normal pullbacks); at 8%: the downtrend score falls to 0.89 (positions
  fall further before exiting). 5% is the plateau.

## What it does not do

No fitted model, no per-asset special case, no lookahead (every decision
uses only closes already received — the step-0 buys use only the first
candle), no randomness, no network. Deterministic: the same candles give
the same decisions every run.
