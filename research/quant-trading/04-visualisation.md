# 04 · Visualisation

Charts in quant research exist to **falsify**, not to sell. Every chart in a research
tearsheet should be capable of killing the strategy. A chart that can only make the
strategy look good is marketing, and it belongs in a different document.

This is a specification: which charts, what each one is for, and the design rules
that keep them honest.

---

## The three tiers

| Tier | Purpose | Audience | When |
|---|---|---|---|
| **1 · Core tearsheet** | Is this thing any good? | Anyone | Every strategy, always |
| **2 · Diagnostics** | *Why* is it good, and is the reason real? | Researcher | Before deployment |
| **3 · Validation** | Is this an artefact of my search process? | Researcher + reviewer | Before deployment, mandatory for ML |
| **4 · Live monitoring** | Is it still working? | Trader / risk | Continuously post-deployment |

Skipping Tier 3 is the most common and most expensive omission.

---

## Tier 1 — The core tearsheet

Six charts. If you produce nothing else, produce these.

### 1. Equity curve — log scale, with benchmark

- **Log y-axis, always.** Linear scale makes recent performance visually dominate
  history, hiding early drawdowns entirely and exaggerating late compounding.
- Plot **net and gross** as two lines. The gap between them is your cost drag, and
  seeing it is the point.
- Include the benchmark as a reference line, and a buy-and-hold variant where meaningful.
- Annotate regime events (crises, regulatory changes, your own parameter changes).

### 2. Underwater / drawdown curve — directly beneath the equity curve

- **Shared x-axis with the equity curve, vertically stacked.** These two charts are
  one chart split into two panels; they must align.
- Never a dual-axis chart with drawdown on a secondary y-scale. Two y-scales on one
  plot invent a relationship that isn't in the data — the alignment between the scales
  is arbitrary. Stack the panels instead.
- Shows the two things Sharpe hides: **depth** and **duration**. Duration is what
  actually ends strategies, because that is what investors and traders cannot sit through.

### 3. Rolling Sharpe

- 6-month and 12-month windows. A strategy with a headline Sharpe of 1.5 that is
  composed of one year at 4 and four years at 0.4 is a different object from a steady 1.5.
- Draw a zero line and the full-period Sharpe as reference lines.
- **Show a confidence band.** A rolling 6-month Sharpe has enormous estimation error,
  and plotting it without one invites over-reading noise.

### 4. Rolling volatility and exposure

- Realised volatility against the volatility target — the direct check on whether
  your sizing logic is working.
- Gross and net exposure over time. Sudden exposure changes usually indicate a data
  or logic problem, not a signal.

### 5. Monthly return heatmap + annual bars

- Months as columns, years as rows. Excellent for spotting seasonality, single-period
  dependence, and the exact date a strategy stopped working.
- **This is a diverging colour job** — the data has a natural, meaningful zero
  (gain vs loss). Diverging means two opposed hues with a **neutral grey midpoint**,
  never a hue at the middle and never two cool hues as the two poles (blue↔aqua fails;
  blue↔orange or blue↔red works).
- Never use a rainbow ramp. Never use a sequential ramp for signed returns.

### 6. Return distribution vs normal

- Histogram of returns with a fitted normal overlaid, and the mean marked.
- Makes tail risk and skew visible in a way that a Sharpe ratio structurally cannot.
- Annotate skew and excess kurtosis on the chart. For a short-vol or event strategy,
  **this chart is the risk disclosure** — the left tail is the entire story.

---

## Tier 2 — Diagnostics

These answer "is the edge real, and where does it come from?"

| Chart | Reveals | Read it for |
|---|---|---|
| **P&L attribution over time** (stacked area by sector/factor/asset/signal) | Where returns come from | Concentration — one contributor supplying everything |
| **Signal decay curve** (IC by forward horizon, 1…N days) | How fast the signal's predictive power dies | Your correct holding period; a curve peaking at day 0 and collapsing means costs will eat it |
| **Rolling IC / rank-IC time series** | Whether predictive power is stable or eroding | Alpha decay, in advance of P&L telling you |
| **Turnover and cost drag** (stacked bars: gross return, costs, net return) | The cost stack, honestly | Whether you have a strategy or a cost estimate |
| **Trade P&L scatter** (P&L vs holding period, sized by notional) | Trade-level structure | Whether P&L comes from many small wins or a few outliers |
| **Factor exposure over time** (stacked area of loadings) | Unintended bets | A "market-neutral" strategy that is actually short value |
| **Capacity curve** (Sharpe vs simulated AUM) | Where impact eats the edge | The AUM number to put in the report card |
| **Cost sensitivity curve** (Sharpe vs cost multiplier) | Fragility to execution | The multiplier at which the edge dies — publish it |

**The two most under-used are the signal decay curve and the cost sensitivity curve.**
Together they tell you whether the edge survives the act of trading it, which is the
question most tearsheets never ask.

---

## Tier 3 — Validation visuals

These test the *research process*, not the strategy. Mandatory for anything ML-driven.

### CPCV out-of-sample Sharpe distribution

A histogram of OOS Sharpe across all combinatorial purged folds, with **your selected
configuration marked**. This is the single most honest chart in quant research.

If your selection sits in the middle of the distribution, you have selected noise. The
chart makes that impossible to talk around, which is exactly why it is uncomfortable
and exactly why it should be mandatory.

### Parameter surface heatmap

Performance across two parameter dimensions, as a heatmap.

- **Look for a plateau, not a peak.** A bright spike surrounded by dark cells is a
  fitted artefact.
- Deploy the **centre of the plateau**, not the maximum.
- This is a **sequential** colour job — magnitude with no meaningful zero — so: one
  hue, light→dark, with a scale legend. Not a rainbow.

### Monte Carlo equity cone

Bootstrap the trade sequence a few thousand times and plot the resulting envelope of
equity paths, with the realised path overlaid.

- Shows that your actual path was one draw from a distribution, not destiny.
- The 5th-percentile drawdown from this cone is a far better risk number than the
  single historical max drawdown — and it is usually much worse, which is the useful part.

### PBO distribution

The distribution of out-of-sample ranks achieved by in-sample winners across
combinatorial splits. Concentration below the median means your selection process is
selecting for luck.

### Live vs backtest tracking

Post-deployment, but designed pre-deployment: realised cumulative P&L against the
backtest-implied expectation cone.

- This is the chart that tells you a strategy is decaying **while you still have
  capital to protect**.
- Tracking the bottom edge of the cone for months is a signal, not noise.

---

## Tier 4 — Live monitoring dashboard

Different job entirely: not "is this good?" but "is something wrong *right now*?"
Optimise for anomaly detection at a glance.

**Layout, top to bottom:**

1. **Status row — stat tiles, not charts.** Today's P&L, MTD, current drawdown, gross
   exposure, vol vs target. A single number is a stat tile; a one-bar bar chart is
   the wrong form for it.
2. **P&L vs expectation cone** — the tracking chart above, at daily resolution.
3. **Execution quality** — realised slippage vs modelled slippage, per venue. Divergence
   here means the backtest is now wrong.
4. **Risk limits** — current exposure against each limit, as horizontal progress bars.
   These use **status colours** (good/warning/serious/critical), and status colour is
   reserved for status — never reused as a series colour, and always shipped with a
   label or icon so it is never colour-alone.
5. **Data health** — feed freshness, missing bars, stale signals. Most "strategy
   failures" at 09:31 are data failures.

**Alerting principle:** alert on *deviation from modelled behaviour*, not on losses. A
loss inside the expected distribution is not an event. A fill 8bps worse than modelled
is, even on a profitable day.

---

## Design rules

These apply to every chart above. They are the difference between a chart that informs
and one that flatters.

**Form and structure**

1. **Never a dual-axis chart.** Two y-scales on one plot invent a correlation that
   isn't in the data — the alignment of the scales is arbitrary. Use stacked panels
   with a shared x-axis, small multiples, or index both series to 100 at t₀ on one axis.
2. **Equity always log-scale.** Non-negotiable for multi-year series.
3. **Equity and drawdown are always shown together.** Publishing a cumulative return
   chart without the underwater panel beneath it is the visual equivalent of quoting
   return without risk.
4. **Net and gross both, always.** The gap is the cost story.
5. **Pick the form from the data's job:** magnitude → bar/sequential; identity →
   categorical; polarity → diverging; a single headline → a stat tile, not a chart.
   Eight colours when the story is one number is the most common way a chart misses
   its point.

**Colour**

6. **Colour is assigned by job, and it comes last.** Categorical (identity, e.g.
   strategies), sequential (magnitude, e.g. parameter surfaces), diverging (polarity,
   e.g. returns), status (state, e.g. limit breaches). Each has one rule; do not mix them.
7. **Sequential = one hue, light→dark. Diverging = two opposed hues + neutral grey
   midpoint.** Never a rainbow ramp for either.
8. **Colour follows the entity, never its rank.** Filtering a strategy out of a
   comparison must not repaint the survivors — a reader who learned "strategy A is
   blue" is otherwise misled.
9. **Cap categorical series at ~8, and never generate a 9th hue.** Fold the tail into
   "Other" or facet into small multiples.
10. **Validate the palette computationally, don't eyeball it.** Colourblind-safety is
    checkable; the dataviz skill ships `scripts/validate_palette.js` for exactly this.
    Run it for light *and* dark surfaces.
11. **Status colours are reserved.** Red/amber/green mean breach severity. Never reuse
    them as "series 4", and always pair them with a label — never colour alone.

**Marks and honesty**

12. **Thin marks, hairline recessive gridlines, generous padding.** Heavy saturated
    blocks and dashed gridlines read as noise.
13. **Text wears text colours, never the series colour.** A coloured mark beside the
    label carries the identity.
14. **Show sample size and confidence bands** on anything rolling or estimated. A
    rolling 6-month Sharpe without a band invites over-reading noise.
15. **Legend always present for ≥2 series** (one series needs none — the title names
    it), with selective direct labels on ≤4 series. Identity must never be
    colour-alone.
16. **Fixed y-axis ranges when comparing strategies side by side.** Auto-scaling makes
    a 2% drawdown and a 40% drawdown look identical.
17. **Annotate regimes and interventions.** An unlabelled 2020 or an unmarked parameter
    change turns a chart into a puzzle.
18. **Render it and look at it.** The validator checks colour, not layout — open the
    output and check for label collisions and overflow before shipping.

---

## Tooling

| Tool | Use for | Notes |
|---|---|---|
| **[QuantStats](https://github.com/ranaroussi/quantstats)** | Standard HTML tearsheets | 50+ metrics, plots module (performance, drawdowns, rolling stats, monthly heatmaps), reports module for HTML output, built-in Monte Carlo. The fastest path to Tier 1 |
| **pyfolio-reloaded** | Factor/position-level attribution | Community-maintained continuation of pyfolio |
| **matplotlib** | Publication figures, full control | Where you end up for anything custom |
| **plotly / bokeh** | Interactive research notebooks | Hover and zoom matter for long series |
| **[purged-cross-validation](https://github.com/eslazarev/purged-cross-validation)** | Tier 3 validation charts | CPCV backtest-path reconstruction and deflated Sharpe — the data behind the OOS distribution histogram |
| **Grafana / Perspective** | Tier 4 live dashboards | Streaming, alerting, on-call integration |

Generating a Tier 1 tearsheet is a two-line job:

```python
import quantstats as qs

qs.reports.html(returns, benchmark="SPY", output="tearsheet.html")
```

**Which is exactly the risk.** Two lines produces a beautiful report, and a beautiful
report of an overfit strategy is more dangerous than no report at all. The tooling
handles Tier 1 for free; **Tiers 2 and 3 are the ones you have to build, and they are
the ones that determine whether the Tier 1 charts mean anything.**

---

## Minimum publishable chart set

For any strategy proposed for capital, in one document:

- [ ] Equity curve (log, net + gross, vs benchmark)
- [ ] Underwater curve, stacked beneath it on a shared x-axis
- [ ] Rolling 12-month Sharpe with confidence band
- [ ] Monthly return heatmap (diverging, grey midpoint)
- [ ] Return distribution vs normal, with skew/kurtosis annotated
- [ ] Cost sensitivity curve, with the cost-death multiple marked
- [ ] Signal decay curve (IC by forward horizon)
- [ ] CPCV out-of-sample Sharpe distribution, **with the selected config marked**
- [ ] Parameter surface heatmap, showing plateau vs spike
- [ ] Monte Carlo equity cone with 5th-percentile drawdown marked

The last three are the ones that get skipped, and they are the ones that decide
whether the first seven describe an edge or an artefact.

---

**Back to:** [README](README.md) · **Previous:** [03 · Backtesting](03-backtesting.md)
