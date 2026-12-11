# RadarWeb

[English](README.md) | [简体中文](README.zh-CN.md)

**A desktop-oriented workspace for tracking and reviewing the mainland China A-share market.**

RadarWeb is my main long-running personal software project. It is more than a single dashboard: it combines data adapters, a backend that prepares dated market views, and several linked research interfaces. This repository is a portfolio tour of the application, not a runnable distribution.

[Interface tour](#interface-tour) · [Technical design](#technical-design) · [What is public](#what-is-public)

## Interface tour

All images are captures of the RadarWeb interface rendered with **synthetic sample data**. Names, prices, flows, and values shown in the images are fictional. The images are not live market records and do not demonstrate trading performance.

### Consecutive limit-up ladder

Compare the current and prior session side by side. Group stocks by consecutive limit-up count and use compact intraday charts for a quick comparison.

![Dual-session limit-up ladder with synthetic stock cards and miniature charts](images/01-market-ladder.png)

### Market rhythm and cycle timeline

Review dated changes in market breadth, consecutive limit-up activity, and market sentiment. The board aligns stock groups and cycle annotations with the same trading-day columns.

![Market rhythm board with a dated timeline and synthetic cycle annotations](images/02-node-rhythm.png)

### Sector capital flows

See which sectors lead inflows and outflows, compare relative strength, and step through a dated sequence of sector snapshots.

![Sector capital-flow overview with synthetic inflows and outflows](images/03-capital-flow.png)

### Stock search and charts

Find a stock and inspect its quote, daily candles, volume, and intraday chart without leaving the research workspace.

![Stock research chart with synthetic daily candles and volume](images/04-stock-research.png)

## Technical design

| Layer | Technology and responsibility |
| --- | --- |
| Interface | **React, TypeScript, Tailwind CSS, and Zustand** for layout, workspace state, and navigation. |
| Charts | **ECharts and Lightweight Charts** for market summaries, time series, and candlestick views. |
| Application service | **Python and FastAPI** expose dated reads over **REST** and send updates over **WebSocket**. |
| Data and processing | Source adapters normalize data, aggregation services build market and sector views, and memory caches and **SQLite** back dated snapshots. Background jobs handle collection and snapshot updates separately from interactive reads. |

The interface distinguishes a saved snapshot from live data. When a value is missing, it is not treated as zero or silently filled from a different trading day.

## What is public

This repository contains only this overview and the reviewed interface images. The original application source remains private. Third-party data and integrations have their own licensing, redistribution, and compliance considerations, so this showcase does not distribute market data, strategy implementation, or private deployment details.
