# nse-options-bot

Live signal engine for NSE index options. Consumes Fyers websocket ticks, builds
candles in memory, computes indicators on each candle close, and pushes signals
to Telegram.

Written for my own trading. Not a product, not financial advice, and not a
recommendation to trade anything.

## How it works

```
Fyers websocket (tick stream)
        ↓
candle_builder.py    aggregates ticks into fixed-interval OHLC candles,
                     fires an on_candle_close callback
        ↓
indicator_engine.py  RSI, Supertrend, Bollinger Bands (pandas-ta)
        ↓
signal_engine.py     BUY / SELL / HOLD from indicator state,
                     tracks the currently active signal
        ↓
option_selector.py   resolves the contract to trade for a given signal
        ↓
telegram_alert.py    pushes the signal to a Telegram chat
```

`history_loader.py` backfills historical candles at startup so indicators have
enough bars to be valid before the first live close. `config.py` holds the
symbol, timeframe, and indicator parameters.

## Status

Working end to end on live ticks. Rough edges I know about:

- Signal validity across consecutive candles is not finished — see the note in
  `signal_engine.py`
- No order placement. Signals go to Telegram and I act on them manually
- A backtester existed on an earlier branch and was removed; reinstating it
  properly is the next thing

## Running it

Requires a Fyers API account. Expects `CLIENT_ID` in `.env` and a daily access
token in `access_token.txt` — both gitignored, neither in this repository.

```bash
uv sync
python main.py
```

## Note on history

This repository's history was rewritten in December 2026 to remove credentials
that had been committed early on. The tokens involved were revoked. If you have
an old clone, re-clone it rather than pulling.
