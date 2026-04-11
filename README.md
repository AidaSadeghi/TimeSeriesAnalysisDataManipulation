# TimeSeriesAnalysisDataManipulation

🛠️ Core Building Blockspd.Timestamp: 

This is the basic unit for a specific point in time. It is smart enough to understand dates formatted as strings and comes with handy attributes like .year or methods like .day_name() to extract specific details.pd.Period: Unlike a single point in time, this represents a span (like a specific month). You can easily convert between timestamps and periods depending on whether you need a precise moment or a general window.Frequency (freq): Both timestamps and periods can store frequency information, which is the secret sauce that allows for easy date arithmetic (like adding "1" to a month-end timestamp to get the next month-end).


⛓️ Sequences & Seriespd.date_range: 

This tool generates a sequence of dates. You just provide a starting point and specify how many periods you need or what frequency to use (e.g., monthly).DatetimeIndex: When you store these sequences in a DataFrame index, it transforms your data into a true "Time Series". This is crucial because many pandas methods specifically look at the index to unlock advanced time-based features.Creating Time Series: You can build a DataFrame by using a DatetimeIndex, which allows you to align random data or existing variables with specific dates for organized tracking.

📈 Normalizing Time Series DataThe Goal: 

It’s hard to compare different series (like stock prices or property values) when they start at different price levels. Normalizing them to a common starting point (usually 100) makes relative growth easy to see.The Formula: Divide every price in the series by the very first price, then multiply the result by 100.Interpretation: Once normalized, all prices are relative to that first day. Any value above 100 represents a percentage point increase from the start.

💻 Working with Multiple SeriesBulk Normalization: 

In pandas, you can normalize an entire DataFrame at once. Using .div(df.iloc[0]) will automatically align the first row's values with their respective columns to scale everything.Benchmarking: You can combine your data with a benchmark (like the S&P 500) using pd.concat to see how your specific assets are performing against the broader market.Plotting Differences: To see exactly how much an asset is leading or lagging, you can subtract the benchmark from your normalized series using .sub(benchmark, axis=0).

🔄 Resampling LogicUpsampling: 

This involves increasing the frequency of your data (e.g., going from monthly to daily). Since this creates "empty" slots, you usually need to fill or interpolate those new dates.Downsampling: This decreases the frequency (e.g., going from daily to monthly). This requires aggregation, where you summarize the smaller intervals into one larger one (like taking the monthly average or sum).

🪟 Window Functions & Rolling Metrics

The Concept: Window functions allow you to perform calculations on a specific "window" of data points surrounding a particular date.

Rolling Means: Use .rolling(window=n).mean() to calculate the average of the last n periods. This is incredibly useful for smoothing out short-term fluctuations to see the underlying trend.

Standard Deviation: You can also calculate rolling volatility using .rolling().std(), which helps identify periods of high market uncertainty.

🏗️ Expanding & Cumulative Windows

Expanding Windows: Unlike rolling windows that stay a fixed size, an expanding window grows as it moves through the time series. Use .expanding().mean() to calculate the "running" average from the very start of the dataset up to the current point. Cumulative Metrics: Functions like .cumsum(), .cummax(), and .cummin() provide a quick way to track year-to-date totals or all-time highs and lows.

📉 Resampling vs. Rolling

Key Difference: Resampling changes the frequency of the data (e.g., turning daily data into a single monthly value), whereas rolling calculations keep the original frequency but change the value based on surrounding data points.

🔗 Correlation & RelationshipsThe Goal:

Correlation helps you understand how two different time series move in relation to one another.Calculating Correlation: You can use the .corr() method on a DataFrame to see the correlation coefficient between columns. A value close to 1 means they move together, while -1 means they move in opposite directions.Rolling Correlation: To see how a relationship changes over time, you can chain .rolling().corr(). This is great for seeing if a "benchmark" relationship is strengthening or weakening.

📅 Seasonality & TrendsIdentifying Seasonality: 

Time series often contain repeating patterns over specific periods, like weeks, months, or quarters.Decomposition: You can break a series down into its core components: the Trend (long-term direction), Seasonality (repeating cycles), and Residuals (random noise).Autocorrelation: Use .autocorr() to see if a variable is correlated with a past version of itself. For example, does today's price reliably predict tomorrow's?
