# moomoo-desktop-indicators
# Moomoo Desktop Strategy Builder: Indicator Reference Guide

This repository contains a comprehensive guide to the built-in system indicators available within the Moomoo Desktop strategy building tool (**Moomoo Algo**). These indicators can be utilized via the visual drag-and-drop flowchart interface or called directly through Python script strategies.

---

## 1. Main Chart & Trend Indicators
These indicators track the general trajectory of asset prices to identify the direction and strength of market trends.

### MA (Simple Moving Average)
* **What it is:** The average price of an asset calculated over a specific number of periods (e.g., 20, 50, or 200 days).
* **How it works:** Equal weight is given to each data point in the lookback period.
* **Strategy Use:** Acts as dynamic support or resistance. A common strategy involves a faster MA crossing over a slower MA (e.g., Golden Cross).

### EMA (Exponential Moving Average)
* **What it is:** A moving average that places a greater weight and significance on the most recent data points.
* **How it works:** It reacts faster to recent price fluctuations than a Simple Moving Average.
* **Strategy Use:** Ideal for short-term trend following and catching quick breakouts before they lose momentum.

### BBI (Bull and Bear Index)
* **What it is:** A comprehensive trend indicator that merges multiple moving averages into a single line.
* **How it works:** It is calculated by taking the average of a short-term, medium-term, and long-term moving average.
* **Strategy Use:** Serves as a binary market filter. When the price is above the BBI line, the market is bullish; when below, it is bearish.

### VWAP (Volume Weighted Average Price)
* **What it is:** The average price an asset has traded at throughout the day, based on both volume and price.
* **How it works:** `VWAP = Sum(Volume × Price) / Total Volume`. It resets at the opening bell of every trading day.
* **Strategy Use:** Institutional benchmark. Buying below VWAP is considered a discount, while selling above it represents a premium for intraday trading.

### Ichimoku Cloud (Ichimoku Kinko Hyo)
* **What it is:** A collection of five lines that define support/resistance, trend direction, and momentum.
* **How it works:** Uses historical high and low midpoints to project a shaded "cloud" (Kumo) into the future.
* **Strategy Use:** A comprehensive trend-following system. Buying triggers occur when the price breaks above the cloud while the cloud itself turns bullish.

---

## 2. Volatility & Band Indicators
These tools help define price boundaries, standard deviations, and channel levels to identify overextended price action.

### BOLL (Bollinger Bands)
* **What it is:** A volatility indicator consisting of a middle simple moving average and two outer standard deviation bands.
* **How it works:** The bands expand when volatility increases and contract (squeeze) when volatility decreases.
* **Strategy Use:** Mean reversion strategies buy when the price touches the lower band. Breakout strategies buy when the price breaks out of a tight band squeeze.

### KELT (Keltner Channels)
* **What it is:** Volatility-based envelopes set above and below an exponential moving average.
* **How it works:** Uses the Average True Range (ATR) rather than standard deviation to calculate channel distance.
* **Strategy Use:** Smoother than Bollinger Bands. Price pulling away from the channel signals a strong, accelerating trend rather than an immediate reversal.

### SAR (Stop and Reverse)
* **What it is:** A trailing stop indicator represented by dots placed either above or below the price bars.
* **How it works:** Parabolic dots move closer to the price action as a trend matures, eventually flipping to the opposite side when the trend breaks.
* **Strategy Use:** Primary tool for setting automated dynamic stop-losses and trailing exits in trend-following bots.

### ENV (Envelopes)
* **What it is:** Two bands plotted a fixed percentage distance above and below a central moving average.
* **How it works:** `Upper Band = MA × (1 + %)` and `Lower Band = MA × (1 - %)`.
* **Strategy Use:** Helps define the typical trading range of an asset. Useful for identifying overbought or oversold assets in flat, non-trending markets.

---

## 3. Momentum & Overbought/Oversold Indicators
These isolate the speed, velocity, and internal strength of market movements to find exhaustion points.

### MACD (Moving Average Convergence Divergence)
* **What it is:** A trend-following momentum indicator showing the relationship between two long/short moving averages.
* **How it works:** Consists of the MACD Line, Signal Line, and a visual histogram representing the distance between them.
* **Strategy Use:** Standard crossovers indicate shift in momentum. Bullish/Bearish divergences against the price signal impending structural reversals.

### KDJ (Stochastic Oscillator Variant)
* **What it is:** A fast-moving technical indicator used to determine short-term trend reversals via three lines (%K, %D, and %J).
* **How it works:** Derived from standard Stochastics, the %J line represents the divergence of %K from %D.
* **Strategy Use:** Values of %J spiking above 100 or falling below 0 signal extreme overbought or oversold conditions ripe for short-term scaling.

### RSI (Relative Strength Index)
* **What it is:** A bounded momentum oscillator that measures the speed and change of price movements.
* **How it works:** Oscillates on a scale from 0 to 100 based on the ratio of average gains to average losses.
* **Strategy Use:** Readings above 70 indicate overbought conditions (potential short), while readings below 30 indicate oversold conditions (potential buy).

### CCI (Commodity Channel Index)
* **What it is:** An oscillator that measures the current price level relative to an average price level over a given period.
* **How it works:** Identifies cyclical turns by quantifying how far price deviates from its statistical average.
* **Strategy Use:** Values above +100 signal strong uptrends; values below -100 signal strong downtrends. Used for trend-trigger execution.

### WR / WMSR (Williams %R)
* **What it is:** A negative-scale momentum indicator that measures overbought and oversold levels.
* **How it works:** Moves between 0 and -100, measuring where the current close is relative to the highest high of the lookback period.
* **Strategy Use:** Readings from 0 to -20 are overbought; -80 to -100 are oversold. Fast-acting alternative to the classic Stochastic oscillator.

### BIAS (Bias Ratio)
* **What it is:** An indicator measuring the percentage deviation of the closing price from a chosen moving average.
* **How it works:** Calculates how "stretched" the price is away from its baseline equilibrium.
* **Strategy Use:** High positive bias indicates the asset is extended away from its average and due for a mean-reversion pullback.

### ROC (Rate of Change)
* **What it is:** A pure momentum oscillator that measures the percentage change between the current price and the price *n* periods ago.
* **How it works:** Oscillates around a zero line as velocity increases or decreases.
* **Strategy Use:** Crosses above zero signal bullish acceleration; crosses below zero signal bearish acceleration.

### OSC (Oscillator)
* **What it is:** The difference between two moving averages of different lengths.
* **How it works:** Strips away the price trend to display the underlying frequency and rhythm of price velocity.
* **Strategy Use:** When the OSC crosses above zero, it indicates short-term momentum is growing faster than long-term momentum.

---

## 4. Volume & Flow Indicators
These track liquidity distribution and volume anomalies to validate whether price moves are backed by institutional participation.

### VOL (Volume)
* **What it is:** The raw number of shares or contracts traded during a specific time interval.
* **How it works:** Displays as vertical bars color-coded to match the closing direction of the price candle.
* **Strategy Use:** Confirms breakouts. A price breakout on high volume is valid; a price breakout on low volume is often a bull trap.

### OBV (On-Balance Volume)
* **What it is:** A cumulative momentum indicator that uses volume flow to predict changes in asset price.
* **How it works:** Adds volume on up-days and subtracts volume on down-days to form a running total line.
* **Strategy Use:** If OBV is rising while price is flat or falling, it reveals institutional accumulation, predicting an upward price breakout.

### VOLMA (Volume Moving Average)
* **What it is:** A simple arithmetic average of trading volume over a specified number of periods.
* **How it works:** Smoothes out noisy day-to-day volume spikes into an average baseline line.
* **Strategy Use:** Used as a logic filter. Algorithmic entries can be restricted to execute only when raw volume exceeds the VOLMA baseline.

### Chaikin (Chaikin Oscillator)
* **What it is:** An oscillator that measures the Accumulation Distribution Line (ADL) of moving averages.
* **How it works:** Subtracts a 10-day EMA of the ADL from a 3-day EMA of the ADL.
* **Strategy Use:** Monitors institutional cash flow. Surges above zero indicate money flows into the asset, validating buying momentum.

### MFI (Money Flow Index)
* **What it is:** A volume-weighted version of the Relative Strength Index (RSI).
* **How it works:** Incorporates both price and volume data to evaluate buying and selling pressure on a 0 to 100 scale.
* **Strategy Use:** Readings over 80 indicate overbought conditions accompanied by high volume; readings under 20 indicate oversold conditions with volume exhaustion.

---

---

## 5. Sentiment & Specialty Indicators
These measure internal market health, participant psychological thresholds, and structural network strength.

### PSY (Psychological Line)
* **What it is:** An indicator that measures the ratio of rising periods to the total number of periods.
* **How it works:** `PSY = (Number of Up Days in Lookback / Total Lookback Days) × 100`.
* **Strategy Use:** Measures market euphoria or despair. When PSY rises above 75%, retail buying sentiment is unsustainably high.

### AR / BR (Price Momentum / Sentiment Indicators)
* **What it is:** Two coordinate sentiment indicators used in tandem to evaluate buying vs. selling power based on open, high, low, and close dynamics.
* **How it works:** **AR** compares the opening price to the high/low range. **BR** compares the prior closing price to the current high/low range.
* **Strategy Use:** Used to spot systemic market energy turning points before they manifest visually in the price action.

### VR (Volume Ratio)
* **What it is:** A sentiment indicator based on the relationship between upward volume and downward volume.
* **How it works:** Quantifies the structural expansion or contraction of transactional volume energy.
* **Strategy Use:** Helps verify low-volume accumulation troughs and high-volume euphoric blow-off tops.

### DMI (Directional Movement Index)
* **What it is:** A system comprised of three lines (+DI, -DI, and ADX) that identifies trend direction and trend strength.
* **How it works:** +DI and -DI measure direction. The ADX line measures the underlying strength of the trend, regardless of its direction.
* **Strategy Use:** A strategy enters long when +DI crosses above -DI, but only if the ADX line is above 25 (confirming a strong, active trend).


### PSY (Psychological Line)
* **What it is:** An indicator that measures the ratio of rising periods to the total number of periods.
