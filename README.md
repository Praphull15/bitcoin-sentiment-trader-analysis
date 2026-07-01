# Bitcoin Market Sentiment & Trader Performance Analysis

## Overview
This project analyzes the relationship between Bitcoin market sentiment 
(Fear & Greed Index) and trader performance using historical trading 
data from Hyperliquid.

## Objective
To explore how market sentiment (Fear/Greed) impacts trader behavior, 
profitability, position sizing, and win rates — and derive insights 
that can drive smarter trading strategies.

## Datasets Used
1. **Historical Trader Data (Hyperliquid)** — account, execution price, 
   size, side, PnL, etc.
2. **Bitcoin Fear & Greed Index** — daily sentiment classification 
   (Fear, Greed, Extreme Fear, Extreme Greed, Neutral)

## Methodology
1. Data cleaning (handling duplicates, nulls, data types)
2. Merging datasets on date
3. Exploratory analysis: PnL, win rate, trade size, buy/sell behavior 
   across sentiment categories
4. Correlation analysis between trading metrics

## Key Insights
1. Extreme Greed shows the highest win rate (46.49%) and highest 
   average PnL per trade, despite smaller position sizes.
2. Fear phases show the highest total trading volume and aggregate 
   profit, driven by larger average trade sizes.
3. Extreme Fear shows the weakest performance overall (lowest PnL 
   and win rate), suggesting panic-driven trading.
4. Sentiment-performance relationship is non-linear — extremes 
   (Fear, Extreme Greed) drive stronger signals than moderate sentiment.
5. Closed PnL shows weak correlation with trade size or price, 
   indicating profitability depends more on timing/sentiment than 
   trade parameters alone.

## Recommendations
- Apply stricter risk controls during Extreme Fear periods
- Explore contrarian strategies during Fear phases
- Use sentiment index as a supplementary trading signal

## Files
- `[tumhari_file_ka_naam].ipynb` — Full analysis notebook with code, 
  charts, and insights

## Tools Used
Python, Pandas, NumPy, Matplotlib, Seaborn, Google Colab
