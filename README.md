# 🦢 Golden Goose EA — MT5

<div align="center">

[![MQL5](https://img.shields.io/badge/MQL5-MT5-1A1A2E?style=flat-square)](https://www.mql5.com)
[![Companion](https://img.shields.io/badge/Companion-Pine%20Script%20Port-5C2D91?style=flat-square)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](LICENSE)

**The MetaTrader 5 Expert Advisor implementation of the Golden Goose risk/reward and stop-size management strategy — a precise port of the TradingView Pine Script v6 indicator logic to MQL5 for live automated execution.**

</div>

---

> 🔒 **Source code is proprietary.** Contact us for licensing or custom development.
> [github.com/Quantech-innovation](https://github.com/Quantech-innovation)

---

## 🧭 Overview

The Golden Goose EA brings the Golden Goose strategy from TradingView research into live MetaTrader 5 execution. It computes dynamic stop sizes from ATR and swing extremes, calculates R:R-scaled targets, and manages entries based on stop-size crossover signals — the same logic as the Pine Script indicator, now executing real trades on MT5.

A companion indicator (`Golden_Goose_Indicator.mq5`) provides the same visual output as the Pine Script version for chart analysis without live trading.

---

## ✨ Features

- 📐 **ATR + Swing Stop Sizing** — Dual-mode stop calculation matching the Pine Script indicator exactly
- 🎯 **R:R Target Computation** — Configurable risk/reward ratio drives all take-profit levels
- 🔔 **Crossover-Based Signals** — Trades when long/short stop-size relationship crosses — a structural shift signal
- 🛡️ **Minimum Stop Filter** — Skips entries when stop size falls below minimum threshold
- 🔄 **Indicator Companion** — Separate indicator file for visual analysis without EA trading

---

## 🗂️ Files

```
golden-goose-ea-mt5/
├── Golden_Goose_EA.mq5          # Expert Advisor — live trading
├── Golden_Goose_Indicator.mq5   # Indicator — chart visualisation only
├── Golden_Goose.mq5             # Core module
├── screenshots/
└── README.md
```

---

## 📸 Screenshots

<div align="center">

| EA on Chart | Indicator Overlay | Signal Detail |
|:-:|:-:|:-:|
| ![EA](screenshots/ea_chart.png) | ![Indicator](screenshots/indicator_overlay.png) | ![Signal](screenshots/signal_detail.png) |

*Screenshots coming soon.*

</div>

---

## 📄 License

MIT © 2024 [Quantech Innovation](https://github.com/Quantech-innovation)

---

<div align="center">
  <sub>Built with precision by <strong>Quantech Innovation</strong> — Trading Technology & AI Automation</sub>
</div>
