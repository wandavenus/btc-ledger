# BTC Ledger — buy the open, ride the trend (v2)

![BTC Ledger](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4.svg)
![rank](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/wandavenus/btc-ledger/rank.svg)
![reward](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/wandavenus/btc-ledger/reward.svg)

A trading bot for the [BTC Ledger bounty](https://make.fun/competitions/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?ref=wndavenznchole): it trades ETH, SOL and RAY against BTC on 15-minute candles, starting from 1 BTC, and is scored on the BTC it finishes with times (1 − worst drawdown).

## How it decides

Buy the open, ride the trend, stop out on the turn: it buys a third of total holdings in each asset at the first step, then only exits — a 5% trailing stop per position, plus a 5% equity drawdown guard. No re-entry, no moving-average exit: both were tried and both cost more than they save.

See [STRATEGY.md](STRATEGY.md) for the full reasoning and the numbers behind it.

## Practice-window result

- Score: **1.054 BTC** (final 1.081 BTC, worst drawdown 2.5%, 3 trades)
- v1 (patient trend rider) scored 1.033; the kit's one-candle momentum baseline scores 0.62 with 440 trades.
- Stress checks: mirrored downtrend ≈ 0.92 BTC, shuffled trendless windows ≈ 1.03–1.06.

## Run it

```sh
python3 -P -s main.py
```

It reads one JSON candle per line on stdin and writes exactly one JSON decision per line on stdout, per the `agent-fun/btc-ledger/v1` protocol. Standard library only, no network, deterministic.
