# ⚡ Hyperliquid × Bitcoin Sentiment — Trading Intelligence Dashboard

An interactive analysis dashboard exploring the relationship between **Bitcoin market sentiment (Fear & Greed Index)** and **Hyperliquid trader performance** across 211,000+ trades from 32 accounts (May 2023–May 2025).

![Dashboard Preview](preview.png)

---

## 🔑 Key Findings

| Sentiment | Win Rate | Avg PnL/Trade | Bias |
|---|---|---|---|
| Extreme Fear | 76.2% | $34.54 | 🟢 Long (2.2×) |
| Fear | 87.3% | $54.29 | 🟢 Long (1.6×) |
| Neutral | 82.4% | $34.31 | 🟢 Long (1.6×) |
| Greed | 76.9% | $42.74 | 🔴 Short (1.4×) |
| **Extreme Greed** | **89.2%** | **$67.89** | 🔴 Short (1.2×) |

- **Best regime:** Extreme Greed — 89% win rate, $67.89 avg PnL
- **Contrarian behavior:** Traders go 2.2× more long during Extreme Fear
- **Top asset:** HYPE token — 68K trades, profitable across all regimes
- **Top trader:** $2.14M realized PnL with 33.7% win rate (asymmetric sizing)
- **Best hour:** 12:00 PM IST — peak average profitability

---

## 📁 Project Structure

```
├── index.html               # Interactive dashboard (Chart.js)
├── data/
│   ├── dashboard_data.json  # Pre-computed analysis results
│   └── analysis_results.json
└── README.md
```

> **Raw datasets** (not included due to size):
> - [Historical Trader Data](https://drive.google.com/file/d/1IAfLZwu6rJzyWKgBToqwSmmVYU6VbjVs/view) — 47.5MB
> - [Fear & Greed Index](https://drive.google.com/file/d/1PgQC0tO8XN-wqkNyghWc_-mnrYv_nhSf/view) — 90KB

---

## 🚀 Running Locally

```bash
# Serve the dashboard locally
python3 -m http.server 8765

# Open in browser
open http://localhost:8765
```

To regenerate the analysis data from raw CSVs, place both datasets in `data/` then run the analysis script.

---

## 🛠 Tech Stack

- **Dashboard:** Vanilla HTML/CSS/JS + [Chart.js 4](https://www.chartjs.org/)
- **Analysis:** Python · pandas · numpy
- **Data sources:** Hyperliquid on-chain trade history · Alternative.me Fear & Greed API
- **Design:** Editorial dark fintech aesthetic — single accent (#d4ff00), JetBrains Mono, Syne

---

## 📊 Datasets

| Dataset | Records | Period |
|---|---|---|
| Hyperliquid Trades | 211,224 rows | May 2023 – May 2025 |
| Bitcoin Fear & Greed | 2,644 daily readings | Feb 2018 – May 2025 |

**Columns (Trader Data):** Account, Coin, Execution Price, Size USD, Side, Direction, Closed PnL, Fee, Timestamp  
**Columns (Sentiment):** date, value (0–100), classification (Extreme Fear → Extreme Greed)

---

*Built for the Hyperliquid Web3 Trading Data Science challenge.*
