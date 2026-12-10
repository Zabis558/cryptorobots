<p align="center">
  <img src="media/icon.png" width="110" alt="AI Trading Bot PRO icon">
</p>

<h1 align="center">AI Trading Bot PRO · CryptoRobots</h1>

<p align="center">
  <b>A Windows desktop app where trading robots work in a virtual office. You can watch them, teach them and race them against friends.</b><br>
  Crypto · metals · stocks · commodities · currencies, with live prices, backtesting and plain-language strategies.
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.12+-3776AB?logo=python&logoColor=white">
  <img alt="Qt" src="https://img.shields.io/badge/PySide6-Qt-41CD52?logo=qt&logoColor=white">
  <img alt="Lines" src="https://img.shields.io/badge/code-~40k%20lines-blueviolet">
  <img alt="Tests" src="https://img.shields.io/badge/tests-80%2B%20files-success">
  <img alt="Languages" src="https://img.shields.io/badge/UI-LT%20%C2%B7%20EN%20%C2%B7%20RU-orange">
  <img alt="Status" src="https://img.shields.io/badge/status-coming%20soon-ff4f8b">
</p>

<p align="center">
  <img src="media/demo.gif" width="720" alt="App tour">
</p>

> **This is a showcase page.** The app is a commercial product, so its source code is private.
> I can walk through the code in an interview or give read access on request.

---

## The idea

Trading apps are usually walls of numbers. This one turns every strategy into a **robot at a desk**:
each market has a room, every robot has a live chart above its head, and you can click a robot to see **what it is
thinking right now**, why it entered a trade and what happened afterwards.

<table>
  <tr>
    <td width="50%"><img src="media/office.jpg" alt="Office with rooms for each market"></td>
    <td width="50%"><img src="media/desk.jpg" alt="Robot at its desk with a live chart"></td>
  </tr>
  <tr>
    <td align="center"><b>The office</b>: one room per market group</td>
    <td align="center"><b>A robot at its desk</b>: live chart, free desks for more robots</td>
  </tr>
  <tr>
    <td><img src="media/robot-chart.png" alt="Robot's chart and reasoning"></td>
    <td><img src="media/office-map.png" alt="Office map"></td>
  </tr>
  <tr>
    <td align="center"><b>Inside a robot</b>: candles, EMA, entries and exits, plus its reasoning in plain words</td>
    <td align="center"><b>Office map</b>: robots, open positions, director's office</td>
  </tr>
</table>

## Features

| | |
|---|---|
| 🤖 **Robots that learn** | Every trade earns XP. Robots level up and remember losing setups so they skip them next time. |
| ✍️ **Strategy in words** | Write *"buy gold on dips in an uptrend, stop −1 %, take profit +2 %"* and the robot turns it into rules. |
| 📈 **Live markets** | Live prices over Binance WebSocket streams, 24/7 including TradFi pairs (gold, oil, S&P 500). New markets load in about 4 s through parallel paged history downloads. |
| 🧪 **Backtesting** | Test any strategy on real historical candles (15 min / 1 h / 4 h / 1 day) with fees included before using it. |
| 🏆 **TOP 100 and friends race** | A yearly leaderboard with prizes, traders shown as avatars on the chart, invite links. |
| 🛡️ **Real-money mode (optional)** | Gate / Binance API with a daily loss limit, key-permission check and a mirror of every order. |
| 📲 **Telegram bot** | Results and robot signals on your phone. `/stop N` stops a robot remotely. |
| ⏪ **Catch-up** | When you reopen the app, it replays the whole period it was closed so balances stay accurate. |
| 🔐 **Licences and updates** | Ed25519-signed licences and update manifests, SHA-256-verified silent auto-update, Inno Setup installer. |
| 🌍 **3 languages** | Lithuanian, English and Russian, switched with one click on the flags. |

<table>
  <tr>
    <td width="33%"><img src="media/levels.jpg" alt="Robot levels"></td>
    <td width="33%"><img src="media/strategy.jpg" alt="Strategy in words"></td>
    <td width="33%"><img src="media/top100.jpg" alt="TOP 100"></td>
  </tr>
  <tr>
    <td align="center">Robots level up</td>
    <td align="center">Tell a robot your idea</td>
    <td align="center">Yearly TOP 100</td>
  </tr>
</table>

<p align="center"><img src="media/backtest.jpg" width="720" alt="Backtest results"></p>
<p align="center"><sub>Backtest on 6 months of real prices. Past results do not guarantee future results.</sub></p>

## How it is built

```
PySide6 UI (office, charts, chat, settings)
        │
Services ── robots & strategies ── backtester ── risk / loss limits
        │            │                    │
   Market data  ◄── Binance WebSocket + REST (parallel paging, cache)
        │
   Accounts · licences (Ed25519) · updater (signed manifest, SHA-256) · Telegram
```

- **Stack:** Python 3.12, PySide6 / Qt, pyqtgraph, NumPy, pandas, WebSockets, PyInstaller, Inno Setup
- **Testing:** pytest + pytest-qt, 80+ test files including UI smoke tests and full backtests
- **Performance:** concurrent fetching cut cold start from 38 s to 4 s and all 21 live prices now arrive in about 7 s instead of 22 s
- **Honesty rules in code:** no simulated fills the market could not give, SL/TP from real candle data, and clear "not financial advice" notices

---

<p align="center"><i>Designed and built by <a href="https://github.com/Zabis558">@Zabis558</a> · © All rights reserved</i></p>
