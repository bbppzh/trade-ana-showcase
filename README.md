# TradingAgents Platform
**Case study by Hung Pan Zhao**

TradingAgents Platform is a web interface for running and reviewing multi-agent market analyses. Users can select a ticker, follow progress, and read the resulting analyst reports. The analysis engine is [TradingAgents by Tauric Research](https://github.com/TauricResearch/TradingAgents).

## My contribution · Daily bar labels

I independently corrected a market-data label that displayed an in-progress daily bar as a confirmed close. The display now uses the quote's bar-status flag to distinguish two states.

![Illustration of the two TradingAgents Platform quote states using sample data](assets/quote-status.png)

| Quote state | What the user sees |
| --- | --- |
| Today's bar is still forming during the US regular session | **盘中实时** with the observation date. The day's price and volume can still change. |
| The returned daily bar is complete | **截至 … 收盘** with the closing date. |

An unfinished bar can also affect volume-based indicators. When a user starts an analysis for today during the US regular session, the analysis form warns that the bar is still forming.

## How the platform fits together

React and TypeScript display the quote status, progress, and reports. A FastAPI service queues analysis runs, starts workers in the background, and streams progress through server-sent events. SQLite stores runs and reports.

The comparison above illustrates the display with sample values. I checked both labels by rendering the quote component with controlled inputs for an in-progress bar and a confirmed close.
