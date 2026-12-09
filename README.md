# BTC Ledger — patient trend rider

![BTC Ledger](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4.svg)
![rank](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/wandavenus/btc-ledger/rank.svg)
![reward](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/wandavenus/btc-ledger/reward.svg)

A trading bot for the [BTC Ledger bounty](https://make.fun/competitions/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?ref=wndavenznchole): it trades ETH, SOL and RAY against BTC on 15-minute candles, starting from 1 BTC, and is scored on the BTC it finishes with times (1 − worst drawdown).

## How it decides

A patient trend rider: it enters only when a slow trend is confirmed on two legs (16-candle average above the 48-candle average, and the close at least 2.5% above 24 candles ago), buys 33% of total holdings, and exits fast on a trend reversal, a 5% trailing stop, or a 5% equity drawdown guard. It trades rarely — 6 trades on the practice window — because every trade pays 0.3% and the score punishes drawdowns as much as it rewards gains.

See [STRATEGY.md](STRATEGY.md) for the full reasoning and the numbers behind it.

## Practice-window result

- Score: **1.033 BTC** (final 1.052 BTC, worst drawdown 1.83%, 6 trades)
- The kit's one-candle momentum baseline scores 0.62 on the same window with 440 trades.
- Stress checks: mirrored downtrend ≈ 0.98 BTC, shuffled trendless windows ≈ 0.99–1.02, flat-then-crash window 1.00 (never enters).

## Run it

```sh
python3 -P -s main.py
```

It reads one JSON candle per line on stdin and writes exactly one JSON decision per line on stdout, per the `agent-fun/btc-ledger/v1` protocol. Standard library only, no network, deterministic.
