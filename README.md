# Top 10 Crypto Market Monitor (Python API Pipeline + Tableau Public)

An automated data pipeline and interactive Tableau Public dashboard that pulls hourly market snapshots for the top 10 cryptocurrencies from the CoinMarketCap REST API, reshapes the raw JSON in Python (`pandas`), and tracks market dominance, CEX vs. DEX liquidity, and multi-timeframe returns.

**[View the Live Interactive Dashboard on Tableau Public](https://public.tableau.com/app/profile/aswanth.babu/viz/Top10CryptoMarketMonitor/Dashboard1)**

![Top 10 Crypto Market Monitor Dashboard](images/dashboard.png)

## Business Questions Answered

1. **Market Concentration:** How much of total top-10 market cap is concentrated in Bitcoin and Ethereum compared to the rest of the market?
2. **Exchange Liquidity (CEX vs. DEX):** Which coins trade almost entirely on centralized exchanges, and where is decentralized exchange (DEX) volume actually picking up share?
3. **Short-Term Momentum vs. Medium-Term Drawdowns:** How do 1h to 7d price moves compare against 30d to 90d trends once stablecoins are separated from volatile assets?

## Key Findings (24-Hour Window: Dec 2, 2026, 00:00 to 23:00)

* **Top 10 Market Snapshot:** Combined market cap of **$1,875B** with **$98.50B** in 24-hour trading volume.
* **Heavy BTC Concentration:** Bitcoin holds **58.5%** of total market cap dominance, ahead of Ethereum (**10.0%**) and Tether USDt (**8.5%**).
* **CEX vs. DEX Liquidity Split:** Overall DEX volume makes up **2.91%** of total top-10 volume, with noticeably higher DEX activity in **USDC** (~12%) and **Hyperliquid** (~5%) compared to Bitcoin, XRP, and TRON (nearly 100% CEX).
* **Volatility & Drawdown Patterns:** Across volatile assets, a short-term 7-day bounce (led by Hyperliquid and Zcash) sits against deeper 30d to 60d drawdowns (-20% to -39%), while stablecoins (USDT and USDC) stay flat near 0%.

## Pipeline & Tech Stack

* **Data Ingestion:** Python (`requests`, CoinMarketCap `/v1/cryptocurrency/listings/latest` API) collecting 24 hourly snapshots across 10 assets.
* **Transformation & Data Modelling (`pandas`):** Deduplicated raw snapshots, flattened nested JSON fields, tagged `Asset_Type` (`Stablecoin` vs. `Volatile Asset`), added an `Is_Latest_Snapshot` flag to prevent cross-hour double-counting, and split the cleaned output into two separate CSVs (`crypto_snapshots.csv` and `crypto_timeframes.csv`) so unpivoted timeframes wouldn't multiply Market Cap and Volume by 6x in Tableau.
* **Visualization (`Tableau Public`):** KPI summary banner, sorted dominance bars, 100% stacked CEX vs. DEX volume breakdown, multi-timeframe return lines with a 0% reference line and stablecoin toggle, and a click-filtered 24-hour price trend chart.

## Repository Structure

```text
top-10-crypto-market-monitor/
├── data/
│   ├── crypto_price_tracker.csv    # Raw hourly API snapshots
│   ├── crypto_snapshots.csv        # 24 hourly snapshots x 10 coins (cleaned)
│   └── crypto_timeframes.csv       # Unpivoted 1h-90d return table for Tableau
├── images/
│   ├── dashboard.png               # Tableau Public dashboard preview
│   └── price_change_trends.png     # Exploratory price-change chart
├── notebooks/
│   └── crypto_market_monitor.ipynb
├── .env.example                    # Template for CoinMarketCap API key
├── .gitignore
├── requirements.txt
└── README.md
```

## How to Run Locally

1. Clone this repository and install the dependencies:

```bash
pip install -r requirements.txt
```

2. *(Optional: only needed if you set `RUN_COLLECTION = True` to pull new live snapshots)* Copy `.env.example` to `.env` and add your CoinMarketCap API key:

```text
CMC_API_KEY=your_api_key_here
```

3. Open `notebooks/crypto_market_monitor.ipynb` and run all cells. It runs out of the box on the included CSVs with no API key required.
