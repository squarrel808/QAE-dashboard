# Metric definitions for Excel analysis

These apply to constituent analysis in Excel workbooks. Report and dashboard calculations follow the documents listed in `데일리시황/BQL/memory.md`.

## Definitions

- `FY1 EPS Growth = FY1 EPS / FY0 EPS - 1`; `FY2 EPS Growth = FY2 EPS / FY1 EPS - 1`.
- `Rev. 1M/3M/6M`: percentage change in the consensus EPS series over the window.
- Analyst Up/Down: counts of contributor revision events over the window.
- Stock ERI: `(Up - Down) / (Up + Down)`.
- Index breadth: share or count of members revised up or down. State whether a member can appear in both.
- Expected margin delta: forward expected operating/EBIT margin less latest actual, in percentage points.
- P/E percentile: current forward P/E ranked in the stated monthly history.

A percentage change in consensus EPS and a count of revision events are different measures; never label one as the other.

## Contributions

- EPS revision: `Weight * Rev. 1M`
- FY1 EPS growth: `Weight * FY1 EPS Growth`
- Weighted breadth: `Weight * SIGN(Rev. 1M)`
- Earnings yield: `Weight * (1 / Forward P/E)`, for positive P/E
- Implied aggregate P/E: `1 / SUM(Earnings-yield contributions)`

Never aggregate P/E as `SUM(weight * P/E)`.

Weight times growth is an approximation. State that it can differ from Bloomberg's index EPS because of negative earners, currency, divisor, float weights and rebalancing.
