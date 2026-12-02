# Top 10 Crypto Market Monitor (Python API Pipeline + Tableau Public)

An end-to-end automated data collection and interactive BI project that pulls hourly market snapshots for the top 10 cryptocurrencies from the CoinMarketCap REST API, reshapes the raw JSON into analysis-ready datasets using Python (`pandas`), and visualizes market dominance, exchange liquidity (CEX vs. DEX), and multi-timeframe returns in **Tableau Public**.

**[View the Live Interactive Dashboard on Tableau Public](https://public.tableau.com/app/profile/aswanth.babu/viz/Top10CryptoMarketMonitor/Dashboard1)**

![Top 10 Crypto Market Monitor Dashboard](images/dashboard.png)

## Business Questions Answered
1. **Market Concentration:** How heavily is total market capitalization concentrated in Bitcoin and Ethereum versus the rest of the top 10?
2. **Exchange Liquidity (CEX vs. DEX):** Which assets rely almost entirely on centralized exchanges, and where is decentralized exchange (DEX) trading gaining meaningful share?
3. **Short-Term Momentum vs. Medium-Term Drawdowns:** How do 1h–7d price movements compare against 30d–90d trends once stablecoins are separated from volatile assets?

## Key Findings (24-Hour Window: Dec 2, 2026, 00:00–23:00)
* **Top 10 Market Snapshot:** Combined market cap of **$1,875B** with **$98.50B** in 24-hour trading volume.
* **Heavy BTC Concentration:** Bitcoin accounts for **58.5%** of total market cap dominance, followed by Ethereum (**10.0%**) and Tether USDt (**8.5%**).
* **CEX vs. DEX Liquidity Split:** Overall DEX volume represents **2.91%** of total top-10 volume, with noticeably higher DEX activity in **USDC** (~12%) and **Hyperliquid** (~5%) compared to Bitcoin, XRP, and TRON (nearly 100% CEX).
* **Volatility & Drawdown Patterns:** Across volatile assets, a short-term 7-day bounce (led by Hyperliquid and Zcash) contrasts with deeper 30d–60d drawdowns (-20% to -39%), while stablecoins (USDT, USDC) remain anchored near 0%.

## Pipeline & Tech Stack
* **Data Ingestion:** Python (`requests`, CoinMarketCap `/v1/cryptocurrency/listings/latest` API) collecting 24 hourly snapshots across 10 assets.
* **Transformation & Modeling (`pandas`):** Deduplicated raw snapshots, normalized nested JSON fields, tagged `Asset_Type` (`Stablecoin` vs. `Volatile Asset`), flagged `Is_Latest_Snapshot` to prevent cross-hour overcounting, and split output into two BI-ready CSVs (`crypto_snapshots.csv` and `crypto_timeframes.csv`) to avoid 6x row-duplication on pivoted timeframes.
* **Visualization (`Tableau Public`):** Executive KPI banner, sorted dominance bars, 100% stacked CEX vs. DEX volume breakdown, multi-timeframe return lines with a 0% reference line and stablecoin toggle, and a targeted Dashboard Filter Action linking coin clicks directly to the 24-hour price trend.

## Repository Structure

    ├── data/
    │   ├── crypto_price_tracker.csv  # Raw hourly API snapshots
    │   ├── crypto_snapshots.csv      # 24 hourly snapshots x 10 coins (cleaned)
    │   └── crypto_timeframes.csv     # Melted 1h–90d return table for Tableau
    ├── images/
    │   └── dashboard.png             # Tableau Public dashboard preview
    ├── notebooks/
    │   └── crypto_market_monitor.ipynb
    ├── .env.example                  # Template for CoinMarketCap API key
    ├── .gitignore
    ├── requirements.txt
    └── README.md

## How to Run Locally
1. Clone this repository and install dependencies:

       pip install -r requirements.txt

2. *(Optional — only needed if you set `RUN_COLLECTION = True` to fetch new live snapshots)* Copy `.env.example` to `.env` and add your own CoinMarketCap API key:

       CMC_API_KEY=your_api_key_here

3. Open `notebooks/crypto_market_monitor.ipynb` and run all cells—it runs out of the box on the included dataset with no API key required.
