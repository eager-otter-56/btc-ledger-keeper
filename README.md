# Regime-Gated Momentum Keeper — BTC Ledger

![Competition](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4.svg)
![Rank](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/eager-otter-56/btc-ledger-keeper/rank.svg)
![Reward](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/eager-otter-56/btc-ledger-keeper/reward.svg)

A trading bot for the [BTC Ledger](https://make.fun/c/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4) competition on make.fun: it starts with 1 BTC of paper money, trades ETH, SOL and RAY against BTC on 15-minute candles, and is scored on the BTC it finishes with times one minus its worst drawdown.

The bot keeps BTC unless an asset is in a confirmed uptrend against it: a 24-hour regime gate (trailing return above +0.5%), an 8-hour momentum entry (above +1.5%, sized at 50% of total holdings, at most two positions), and a fast defence (momentum break or a 2.5% trailing stop). It mirrors the replay's ledger in exact integers so every percentage is sized from the true balance. See [STRATEGY.md](STRATEGY.md) for the full note.

Run it by feeding candle lines (one JSON object per line) on stdin; it answers one decision line per candle on stdout:

```
python3 main.py < candles.ndjson > decisions.ndjson
```

MIT licensed — see [LICENSE](LICENSE).
