# RadarWeb

[English](README.md) | [简体中文](README.zh-CN.md)

**An A-share market workspace** · 11 feature screenshots · December 2026

Start with sector activity, follow a stock through the limit-up ladder, then compare its intraday and longer-term charts. Click any screenshot for the full image.

[![Featured sectors · Kurumi theme · December 11 close](images/00-market-workbench.png)](images/00-market-workbench.png)

**Featured sectors** · The left panel tracks five days of sector activity. The center compares December 10 and 11 by consecutive limit-up count. The seven-axis radar on the right shows Kweichow Moutai (600519). The CSI 1000 panel combines daily candles, intraday prices and breadth. The ladder retains its indicator for pending cache entries.

> Captured from RadarWeb using real market records and saved snapshots. The trading date is December 11, 2026 unless noted. Exchanges close at different times. The cross-market panel can use the latest close when minute data is unavailable.

## Kurumi startup · Midday position review

The progress bar advances as the dashboard loads. At 67%, the labels below it show which data items are still pending.

[![Kurumi reviewing positions at midday while RadarWeb loads at 67%](images/05-startup.png)](images/05-startup.png)

## Feature gallery

[Market rhythm](#market-rhythm) · [Capital flows](#capital-flows) · [Trading desks](#trading-desks) · [Market leaders](#market-leaders) · [Trend analysis](#trend-analysis) · [Factor explorer](#factor-explorer) · [Opening auction](#opening-auction) · [Stock search](#stock-search) · [Multi-timeframe charts](#multi-timeframe-charts) · [News radar](#news-radar)

### Market rhythm

Follow a column from the review notes down to sentiment, the number of stocks on consecutive limit-ups and the longest streak. The board covers 15 sessions from November 23 to December 11.

[![Market rhythm](images/02-node-rhythm.png)](images/02-node-rhythm.png)

### Capital flows

Sector flows at 09:42 on December 10. Red indicates net inflows and green indicates net outflows. Bubble area scales with the absolute net amount. The replay has 109 frames covering 45% of that session.

[![Capital flows](images/03-capital-flow.png)](images/03-capital-flow.png)

### Trading desks

The December 11 exchange disclosures show the five largest net purchases and sales side by side. Each row pairs the reason for disclosure with the price change.

[![Trading desks](images/07-seats.png)](images/07-seats.png)

### Market leaders

Compare the two leading candidates, then read the full ranking below. This research view uses its own stock universe, so counts can differ from the home screen.

[![Market leaders](images/08-leaders.png)](images/08-leaders.png)

### Trend analysis

The CSI 300, moving averages, A-share turnover and MACD share a time axis. This view shows price and volume. Insufficient breadth data precluded an overall risk score.

[![Trend analysis](images/09-trend.png)](images/09-trend.png)

### Factor explorer

Each row represents a Shenwan sector. Color shows the share of stocks closing above their 20-day moving average. The December 8 snapshot includes coverage and sample-bias notes.

[![Factor explorer](images/10-factors.png)](images/10-factors.png)

### Opening auction

An excerpt from the December 11 opening auction screen compares opening gaps, auction value and volume relative to the previous session. The rightmost column identifies fields retrieved after 09:25.

[![Opening auction](images/11-auction.png)](images/11-auction.png)

### Stock search

Searching for Kweichow Moutai (600519) and expanding its chart reveals the opening auction, intraday prices, volume and MACD.

[![Stock search](images/04-stock-research.png)](images/04-stock-research.png)

### Multi-timeframe charts

Six panes compare the same stock across intraday, daily, weekly and three minute-based intervals, with volume and price distributions alongside the charts.

[![Multi-timeframe charts](images/12-multichart.png)](images/12-multichart.png)

### News radar

The December 13 feed snapshot summarizes 120 items. The excerpt shows the source, timestamp and one highlighted headline.

[![News radar](images/13-news.png)](images/13-news.png)

## Built-in AI assistant

<details>
<summary>Show the assistant panel with a scripted conversation (no private chats)</summary>

[![Scripted AI conversation](images/06-ai-assistant.png)](images/06-ai-assistant.png)

</details>

## Technical design

| Layer | Technology and responsibility |
| --- | --- |
| Interface | **React, TypeScript, Tailwind CSS, and Zustand** for layout, workspace state, and navigation. |
| Charts | **ECharts and Lightweight Charts** for market summaries, time series, and candlestick views. |
| Application service | **Python and FastAPI** expose dated reads over **REST** and send updates over **WebSocket**. |
| Data and processing | Source adapters normalize data, aggregation services build market and sector views, and memory caches and **SQLite** back dated snapshots. Background jobs handle collection and snapshot updates separately from interactive reads. |

The interface distinguishes a saved snapshot from live data. When a value is missing, it is not treated as zero or silently filled from a different trading day.

## What is public

This portfolio contains screenshots and documentation. Source code, deployment settings and raw data files remain private. Stocks shown illustrate the interface. The screenshots provide neither investment advice nor a performance record.
