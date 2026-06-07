# 🐱 NEKO V5 Trading Dashboard — Public Demo

> Automated crypto futures trading bot dashboard. Paper trading on Binance Testnet.

![Dashboard Preview](https://img.shields.io/badge/Status-Live-brightgreen)
![Trades](https://img.shields.io/badge/Trades-223-blue)
![Win Rate](https://img.shields.io/badge/Win_Rate-88.8%25-brightgreen)
![Returns](https://img.shields.io/badge/Returns-%2B140%25-brightgreen)

## 📊 Live Performance (10 Days)

| Metric | Value |
|--------|-------|
| Initial Capital | $500 |
| Current Balance | $1,200 |
| Total Return | **+140%** |
| Win Rate | **88.8%** (198W / 24L) |
| Total Trades | 223 |
| Profit Factor | 2.81 |
| Avg Win | $4.59 |
| Max Win | $45.67 |

## 🎯 Strategy: Neko V5

```
1. Regime Detection
   BTC 4H EMA9 vs EMA21
   → BULL / NEUTRAL / BEAR

2. Signal Scoring (0–19 points)
   Trend, RSI, MACD, Volume, EMA
   → Need ≥8 to proceed

3. Research Queue (5 min delay)
   Re-verify before entry

4. Deep Confirmation
   5/6 indicators must agree
   EMA, RSI, MACD, VWAP, Volume, Regime

5. Risk Management
   TP: $2.00 fixed (leveraged)
   SL: -3% price move
   Trailing stop after 2% profit
   10x leverage, 8% position sizing
```

## 🚀 How It Works

The bot scans **30 crypto pairs** on Binance Futures Testnet every 5 minutes, looking for high-probability entries aligned with the BTC 4-hour trend regime.

### Regime Detection
- **BULL**: EMA9 > EMA21 → only LONG positions (max 3)
- **NEUTRAL**: mixed → 1 LONG + 1 SHORT max
- **BEAR**: EMA9 < EMA21 → only SHORT positions (max 3)

### Entry Criteria
Each signal is scored 0-19 points based on trend alignment, RSI, MACD, volume, EMA structure, and regime match. Minimum score of 8 required.

### Deep Indicator Check
Before entering, 5/6 indicators must agree:
- EMA crossover direction
- RSI zone (oversold/overbought)
- MACD histogram
- Volume confirmation
- Price vs VWAP
- Regime consistency

### Exit Strategy
- **Take Profit**: $2.00 fixed (leveraged returns)
- **Stop Loss**: -3% price move
- **Trailing Stop**: After 2% profit, SL moves to breakeven

## 📁 Project Structure

```
├── index.html              # Dashboard (single file, no deps)
└── README.md               # This file
```

## 🛠️ Tech Stack

- **Bot**: Python 3 (requests, numpy)
- **Dashboard**: Single HTML file (inline CSS/JS)
- **Data**: Binance Futures Testnet API
- **Strategy**: EMA regime + multi-indicator scoring

## ⚠️ Disclaimer

This is a **paper trading bot** for educational and research purposes only. It uses Binance Testnet and does not involve real money. Past performance does not guarantee future results. Trade at your own risk.

## 📜 License

MIT
