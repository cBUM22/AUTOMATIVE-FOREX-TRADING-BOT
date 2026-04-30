# AUTOMATIVE-FOREX-TRADING-BOT
VDT Volume Delta Trigger is a Pine Script indicator that uses lower timeframe volume delta to detect buy/sell pressure imbalances and generate trade signals. It features adaptive trailing stops, bar colouring, and consolidation detection via Bollinger Band volatility, helping identify reversals and breakouts.


VDT (Volume Delta Trigger)

VDT is a TradingView Pine Script indicator that combines lower-timeframe volume delta analysis with price action triggers to identify potential trend reversals and breakout entries.

🔍 Overview

This indicator analyzes the difference between buying and selling volume (volume delta) using lower timeframe data, then aligns it with price behavior (high/low or close-based triggers) to generate directional signals. It also incorporates a dynamic trailing stop system and highlights consolidation zones using Bollinger Band volatility.

Key Features
Lower Timeframe Volume Delta
Aggregates buy vs sell volume from selectable lower timeframes (seconds to 1-minute).
Calculates net volume pressure (delta) to detect bullish or bearish imbalance.
Smart Entry Signals
Detects:
-Bullish Bear conditions (buy pressure during downward candles)
-Bearish Bull conditions (sell pressure during upward candles)
-Generates long/short signals based on trigger logic (High/Low or Close).
-Dynamic Trailing Stop (TS Line)
-Adaptive stop-loss system based on:
-Fixed percentage adjustment, or
-Multiple of True Range
-Automatically updates with price movement.
-Visual Feedback
-Colored trailing stop lines and fills
-Bar coloring based on volume-pressure anomalies
-Entry level markers
-Consolidation Detection
-Uses Bollinger Band width to identify low-volatility zones
-Marks consolidation periods directly on the chart

Customization Options
-Lower timeframe resolution (1s to 1m)
-Trigger type (High/Low vs Close)
-Stop-loss adjustment method
-Volume classification logic
-Full color customization for signals and bars

Use Cases
-Scalping and intraday trading
-Detecting hidden accumulation/distribution
-Identifying breakout setups after consolidation
-Enhancing trend-following strategies with volume confirmation

Notes
-Works best on liquid markets with reliable volume data.
-Lower timeframe aggregation may vary depending on broker/data feed.
-Not intended as standalone financial advice—use alongside your trading strategy.
