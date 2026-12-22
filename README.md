# SMT Signals

Crypto futures signals on the 4-hour chart, each tracked from the candle close to TP3 or SL. **Every result is published, losers included.**

**[🌐 Open the website](https://smt-signals.github.io/)** · **[📣 Free Telegram channel](https://t.me/smt_trading_signals)** · **[📄 Signal log (CSV)](data/signals.csv)**

[![SMT Signals overview: cumulative R of the signals against the backtest expectation](assets/readme/overview.png)](https://smt-signals.github.io/)

> **Not investment advice.** Past results and backtests do not guarantee future results. Leveraged crypto futures can lose all of your capital.

## Contents

- [Pages](#pages)
- [Screenshots](#screenshots)
- [What this repository is](#what-this-repository-is)
- [How results are counted](#how-results-are-counted)
- [How to verify the numbers](#how-to-verify-the-numbers)
- [What is published and what is not](#what-is-published-and-what-is-not)
- [Data files](#data-files)
- [Results in R](#results-in-r)
- [Backtest](#backtest)
- [Beware of impersonators](#beware-of-impersonators)

## Pages

| Page | Link | What you find there |
|---|---|---|
| Overview | [/](https://smt-signals.github.io/) | Total R of the signals, win rate, drawdown, R by month, latest closed signals |
| Signal log | [/log/](https://smt-signals.github.io/log/) | Every signal with candle time, entry, SL, TP3, result; filters and CSV |
| Open signals | [/open/](https://smt-signals.github.io/open/) | Signals still running whose candle closed 24 hours or more ago, distance to TP3, floating R |
| Monthly reports | [/report/](https://smt-signals.github.io/report/) | Each calendar month: R, signals, win rate, drawdown vs backtest expectation, with an image and text to share |
| Backtest | [/backtest/](https://smt-signals.github.io/backtest/) | Cumulative R by month since 2019, drawdowns, every month and year, LONG vs SHORT |
| Method & risk | [/method/](https://smt-signals.github.io/method/) | How signals are made and counted, what an R is, risks to know, FAQ |
| Contact | [/contact/](https://smt-signals.github.io/contact/) | Email, Telegram, how to spot impersonators |

Light and dark themes, phone-friendly. Contact: smtsignals.contact@gmail.com · Telegram [@smt_bot_signals](https://t.me/smt_bot_signals).

## Screenshots

Taken on 20 Nov 2026, before the counting change of 4 Dec 2026. The website always shows the latest numbers and layout.

**Signal log**: every signal, including losers and signals blocked by the rules.

[![Signal log](assets/readme/signal-log.png)](https://smt-signals.github.io/log/)

**Backtest**: the current rules replayed since 2019; the dashed line marks the date the rules were frozen.

[![Backtest](assets/readme/backtest.png)](https://smt-signals.github.io/backtest/)

**On a phone** (light theme):

<a href="https://smt-signals.github.io/"><img src="assets/readme/mobile.png" alt="SMT Signals on a phone, light theme" width="300"></a>

## What this repository is

This repository holds the **generated** website and its data, nothing else. The trading bot's code is private.

The bot runs on a server. About 30 minutes after each 4-hour candle closes, it rebuilds the site from its signal records and 4h candles and pushes **one commit** here. The commit message is `update <time> (UTC+7): <signals> signals, <closed> closed, <total>R`.

Nobody edits these files by hand. If you see a change that did not come from an `update` commit, please tell us.

## How results are counted

Since **4 December 2026** every result is counted **per signal**, the same way as the Telegram channel and the backtest:

- **Signals counted:** every strong 4h signal that the strategy's rules allow. A signal still counts if the bot's own order was late or failed (exchange error, margin). Signals **blocked by a rule** (overheated market, maximum open positions, opposite of a running position, daily loss stop) are logged as `rule` and not counted.
- **Entry:** the close price of the 4h signal candle. **SL and TP3** come with the signal and never move.
- **Exit:** the first **closed** 4h candle whose range touches SL or TP3. If one candle touches both, its 1-minute candles show which was hit first; both in the same minute counts as SL (since 22 December 2026, before that a candle touching both counted as SL). 100% is taken at TP3; there are no partial or manual closes. The Telegram channel posts each result within about 15 minutes of the touch; this site updates every 4 hours.
- **R:** profit or loss divided by the initial risk, after trading fees both ways (0.05% per side), no funding. An SL is exactly −1R.

These are **signal results, not the fills of any trading account**: real orders fill a little after the close, and slippage and funding are not included.

Before 4 December 2026 the site showed the bot's own trades (real fills, partial and manual closes, funding). On that day **all past signals were recomputed** with the method above, so that update rewrote rows of `data/signals.csv` (columns `entered_at_utc` and `late_entry` removed, status `manual` gone, many `r` values changed). The commit history keeps both versions.

## How to verify the numbers

The commit history is the proof: a signal that appears in a commit existed at that time.

- **When a signal was first published:** open [`data/signals.csv`](data/signals.csv) → *History*, or run:
  ```bash
  git log -S "KITEUSDT,LONG,2026-11-11T16:00:00Z" --reverse --format="%h %ad" -- data/signals.csv
  ```
- **Whether a past result was changed:** `git log -p -- data/signals.csv`. Normally a row is added, then filled in once when the signal closes (`open` → `tp` / `sl`). Any later correction would show up in this history (the one-time recount of 4 Dec 2026 is explained [above](#how-results-are-counted)).
- **Real-time timestamps:** signals and results are posted on the Telegram channel as they happen. Telegram shows the time of every post, and edits are marked.

## What is published and what is not

| Published | Not published |
|---|---|
| Every strong 4h signal, once its candle closed **24 hours** ago | Money amounts, balances, position sizes, leverage |
| Candle time, entry (candle close), SL, TP3, result in R | The bot's own fills, order IDs, logs |
| Signals **blocked by the strategy's rules** (overheated market, maximum open positions, opposite of a running position, daily loss stop), not counted | Signals the bot never processed (bot not running) |
| Running signals, but only **24 hours** after the candle closed | Test trades and demo-account trades |

Why the 24-hour delay on the website? Entering hours after the candle close usually gets a much worse price, so the site is not meant for copying entries. Live signals go to the Telegram channel.

## Data files

### `data/signals.csv`

One row per signal, oldest first. Times are UTC, ISO 8601.

| Column | Meaning |
|---|---|
| `symbol` | Binance USDⓈ-M perpetual, e.g. `KITEUSDT` |
| `side` | `LONG` or `SHORT` |
| `signal_candle_close_utc` | Close time of the 4h signal candle |
| `status` | `tp` hit TP3 · `sl` hit SL · `open` still running · `rule` blocked by a rule (not counted) |
| `entry`, `sl`, `tp3` | Entry (close of the signal candle), stop loss, take profit 3 |
| `r` | Result in R after fees both ways, no funding (empty while running and for `rule`) |
| `closed_at_utc` | Close time of the 4h candle that touched SL or TP3 |

### `data/monthly/YYYY-MM.txt`

The share text of each finished month, as posted on the Telegram channel. The month's image is in `assets/monthly/YYYY-MM.png`.

### `data/summary.json`

Totals at the time of the update:
- `tracked_since`: when the first signal closed; `method`: how results are counted.
- `signals`: closed signals, TP3 / SL counts, win rate (TP3 ÷ (TP3 + SL)), total R, R per signal, max drawdown in R, running signals shown / not yet shown.
- `backtest`: trades, win rate, total R, R per trade, max drawdown, data end, and the date the current rules were frozen (`rules_since`).

## Results in R

Every signal risks a fixed amount if the SL is hit; that amount is **1R**. Results are in R so they do not depend on account size: with 1R = 10 USDT, +2.5R means +25 USDT.

- An SL hit is exactly **−1R**, fees included.
- `Total R` on the site adds the result of every closed signal; running signals are not included.

## Backtest

The [Backtest page](https://smt-signals.github.io/backtest/) replays the current rules on past 4h candles from 2019. It counts results exactly like the signals on this site (entry at the candle close, after fees, no slippage or funding). It is **in-sample**: the rules were chosen after seeing that data, so expect future results to be lower. The vertical line on the chart marks the date the rules were frozen; trades after it are close to out-of-sample.

## Beware of impersonators

SMT Signals will never:
- message you first to offer investments or ask for money;
- hold funds or manage money for anyone;
- ask for passwords, 2FA codes, or API keys with withdrawal permission.

The only official channels are **smtsignals.contact@gmail.com**, **[@smt_bot_signals](https://t.me/smt_bot_signals)** and **[@smt_trading_signals](https://t.me/smt_trading_signals)**.
