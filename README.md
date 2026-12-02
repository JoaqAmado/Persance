# Persance

A personal investing research platform: portfolio tracking, security analysis,
a backtesting engine for low–medium frequency strategies, and an AI research
assistant — built to help you form your own opinions, not to make decisions for you.

## Features

### Portfolio
- Holdings, performance, and allocation at a glance
- Benchmark comparison (e.g. VFV, VIU)
- Investment journal: record a thesis for each position and track it over time

### Securities Dashboard & Statistics
- Interactive charts for price, volume, and key fundamentals
- Side-by-side comparison of two or more securities
- Recent, relevant news for each security

### Backtesting Engine
- C++ core with a Python strategy API (pybind11)
- Designed for low–medium frequency strategies (daily/hourly bars)
- Models commissions, slippage, and rebalancing
- Guards against look-ahead bias; supports walk-forward / out-of-sample testing
- Metrics: CAGR, Sharpe, Sortino, max drawdown, turnover, benchmark comparison

### Research Assistant (Chatbot)
- Answers questions using the app's own data plus retrieved news
- Cites sources for every claim
- Flags events against your own rules and journaled theses
- Optional daily email summary of your portfolio

## Design Principles
- **Not financial advice.** The assistant informs; it never recommends buys or sells.
- **Read-only by design.** No agent can place trades or move money. Order execution
  does not exist in this codebase.
- **Numbers come from code, not the LLM.** Metrics are computed deterministically;
  the model only explains them.
- **Untrusted input is treated as untrusted.** News content cannot trigger actions.
