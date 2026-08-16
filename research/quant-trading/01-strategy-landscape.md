# 01 · Strategy Landscape

What quant strategies are actually being run in 2026, organised by the thing that
matters most for whether you can run them: **where the money comes from**.

---

## The organising question

Every strategy family answers one question: *why does this money exist, and why
hasn't someone already taken it?* There are only four durable answers.

| Edge source | You are paid for | Durability |
|---|---|---|
| **Risk premium** | Bearing a risk others won't (volatility, illiquidity, crash exposure) | High — the risk is real, so the premium persists |
| **Liquidity provision** | Being there when someone needs to trade *now* | High — but requires infrastructure to defend |
| **Structural constraint** | Trading around a rule someone else must obey (index rebalances, mandate limits, tax dates, margin rules) | Medium — constraints change |
| **Information asymmetry** | Knowing sooner or modelling better | Low — this is the one that decays |

A strategy whose only answer is "the model found a pattern" has no answer. That is
the single most useful filter in this document.

---

## Strategy families

### Comparative overview

Figures are **indicative industry ranges**, not measured results. They convey
relative magnitude only; dispersion within a family exceeds the gap between
families.

| Family | Horizon | Edge source | Gross Sharpe | Capacity | Primary risk | Decay |
|---|---|---|---|---|---|---|
| Market making / liquidity provision | µs–minutes | Liquidity provision | 4–10+ | Low (risk-bound, not capital-bound) | Adverse selection, inventory, tech failure | Slow but infra-gated |
| Order-flow / microstructure alpha | seconds–hours | Information asymmetry | 2–5 | Low–medium | Latency arms race, signal crowding | **Fast** |
| Statistical arbitrage | days–weeks | Structural + information | 1–2.5 | Medium | Correlation breaks, crowded unwinds | Medium |
| Volatility / derivatives RV | days–months | Risk premium | 0.8–2 | Medium–high | Tail events (negative skew) | Slow |
| Time-series momentum (CTA) | weeks–months | Risk premium + behavioural | 0.4–1 | **High** | Whipsaw in ranging markets | Very slow |
| Cross-sectional equity factors | months | Risk premium | 0.3–0.8 | **Very high** | Factor drawdowns, crowding | Very slow |
| Event / merger / index arb | days–months | Structural constraint | 0.8–2 | Medium | Deal breaks, regulatory | Slow |
| ML cross-sectional forecasting | days–weeks | Information asymmetry | 0.5–2 | Medium | Overfitting, regime shift, feature decay | **Fast** |
| Crypto-native (basis, funding, cross-venue) | minutes–weeks | Risk premium + structural | 1–4 | Low–medium | Venue/counterparty, protocol risk | Medium |

Read the table as a trade-off surface, not a ranking. **Sharpe and capacity trade
against each other almost perfectly** — the high-Sharpe families at the top cannot
absorb meaningful capital, and the high-capacity families at the bottom have Sharpes
low enough that you need years of data to distinguish them from noise. Institutional
money lives at the bottom; the top is where small, fast, technically deep operations
compete.

---

### 1. Market making / liquidity provision

Continuously quote a two-sided market; earn the spread plus any exchange rebate;
manage inventory so you are not caught long into a move.

- **Mechanics:** quote skewing against inventory, queue-position management, fast
  cancellation on toxic flow.
- **What kills it:** adverse selection — the counterparty who lifts your offer knows
  something. Profitability is a race between spread capture and adverse selection cost.
- **Reality check:** capacity is bounded by *risk appetite and technology*, not
  capital. Doubling AUM does not double P&L. Entry requires colocation, direct feeds,
  and an execution stack measured in microseconds.
- **Crypto note:** crypto venues are algorithmic by construction, and market making
  there is more accessible than in equities — but venue and counterparty risk
  substitute for the latency barrier.

### 2. Order-flow and microstructure alpha

Predict very short-horizon price movement from limit-order-book state: queue
imbalance, order-flow imbalance (OFI), trade sign autocorrelation, hidden liquidity
inference.

- **Highest information ratios in the business, shortest half-life.** Signals of this
  type are documented, replicated, and arbitraged quickly.
- **Cost-dominated:** at this horizon, the edge per trade is often smaller than the
  spread. The strategy only exists if you are crossing rarely or providing liquidity.
- If your backtest of a microstructure signal assumes mid-price fills, it is not a
  backtest. See [03 · Backtesting](03-backtesting.md#the-fill-assumption-is-the-whole-strategy).

### 3. Statistical arbitrage

Relative-value convergence trades across related securities — classic pairs
cointegration, and its modern generalisation, cross-sectional mean reversion on
residuals after factor neutralisation.

- **Modern form:** hundreds to thousands of simultaneous positions, dollar- and
  factor-neutral, holding days to weeks, with the "signal" being a residual the risk
  model can't explain.
- **What kills it:** the assumption is that the spread mean-reverts. When a
  relationship breaks structurally (an acquisition, a regime change, a balance-sheet
  event), it does not revert — it keeps going. Position-level stop discipline and
  hard concentration limits are not optional.
- **Crowding is the systemic risk here.** When many funds hold the same residual
  positions, a forced deleveraging by one becomes a correlated unwind for all — the
  August 2007 quant quake remains the canonical event, and the mechanism has not
  changed.
- ML has largely replaced linear cointegration for residual formation, which improves
  in-sample fit and materially raises overfitting risk.

### 4. Volatility and derivatives relative value

Harvest the volatility risk premium (implied > realised on average), or trade
relative value in the vol surface: term structure, skew, dispersion (index vol vs
constituent vol), gamma scalping.

- **You are being paid to insure someone.** That is a genuine, durable risk premium —
  and it means the return distribution is *negatively skewed*: many small gains, rare
  large losses.
- **Sharpe ratio actively lies here.** A short-vol book shows a beautiful Sharpe right
  up until it doesn't. Judge these strategies on tail metrics (CVaR, worst-day,
  stress-scenario P&L), never on Sharpe alone.

### 5. Time-series momentum / managed futures (CTA)

Long assets that have been rising, short those falling, across a diversified futures
universe (equity indices, rates, FX, commodities).

- **Durable and heavily documented** across decades and asset classes; attributed to
  gradual information diffusion, herding, and institutional flow.
- **Positive skew — the mirror image of short-vol.** Many small losses, rare large
  gains. Produces "crisis alpha": tends to perform when equities fall in extended
  trends (though not in sharp reversals).
- **Very high capacity** because it trades liquid futures. The cost is a low standalone
  Sharpe and long, morale-destroying flat periods. Its value is mostly diversification
  in a portfolio, not standalone return.

### 6. Cross-sectional equity factors

Systematic exposure to documented return drivers — value, momentum, quality, size,
low volatility — usually long/short and risk-model-neutralised.

- **The highest-capacity quant strategy that exists**; this is what most systematic
  equity AUM actually runs.
- Low standalone Sharpe means you need *many years* of data to establish significance,
  and factor drawdowns can run for years (value's 2010s drawdown being the obvious case).
- **The competitive frontier is no longer "which factor"** — those are commoditised
  and available in ETF form — but factor *timing*, *interaction*, and *cleaner
  construction* (better neutralisation, cost-aware rebalancing, capacity-aware weighting).

### 7. Event-driven and structural-constraint strategies

Merger arbitrage, index inclusion/exclusion, convertible arbitrage, tender offers,
rebalance-flow anticipation, corporate actions.

- The edge is a **rule someone must obey**: an index fund *must* buy the added name;
  a mandate *must* sell the downgraded bond.
- Robust because the constraint is real, but capacity is capped by deal flow, and the
  return profile is again negatively skewed (small spread captured repeatedly, large
  loss when a deal breaks).

### 8. ML cross-sectional forecasting

Gradient-boosted trees and deep nets over wide feature sets — price/volume
derivatives, fundamentals, and alternative data — predicting forward relative returns.

- Now standard in the research layer rather than a differentiator. The frontier claim
  is that ML captures non-linear interactions and adapts to changing conditions.
- **This is where selection bias does the most damage.** A flexible model plus a wide
  feature set plus repeated evaluation produces impressive backtests almost
  regardless of whether an edge exists. Validation methodology (purging, embargo,
  CPCV, deflated Sharpe) is not a nicety here — it *is* the strategy.
- **Alternative data has largely commoditised.** Satellite imagery, card transactions,
  web scrape, and sentiment are widely available; the edge has moved from *access* to
  *processing latency and correct point-in-time handling*.

### 9. Crypto-native

- **Funding-rate carry / perpetual basis:** collect funding on perps against a spot or
  dated-future hedge. A genuine risk premium (leveraged longs pay for leverage), with
  the risk being venue solvency and funding regime flips.
- **Cross-venue and cross-instrument arbitrage:** fragmented liquidity across dozens of
  venues creates persistent dislocations; the constraint is capital mobility and
  withdrawal latency, not signal discovery.
- **On-chain / MEV:** a distinct discipline with its own infrastructure and its own
  adversarial dynamics.
- Institutionalisation via ETFs, tokenised funds, and derivatives expansion is pulling
  crypto quant closer to traditional relative-value and liquidity-provision practice.

---

## 2026 context: what has actually changed

**Machine learning moved into the research layer, not the decision layer.** The
consequential shift is not "AI picks trades" — it is that feature engineering,
residual modelling, and signal combination are ML-mediated at essentially every
serious shop. This raises the ceiling on what is discoverable and raises the floor on
validation rigour required, simultaneously.

**LLMs accelerate researchers; they do not generate strategies.** The honest 2026
assessment is that fine-tuned language models are excellent at *processing text-based
alternative data* — filings, transcripts, news, sentiment — at low cost and high
accuracy. Several attempts to have LLMs generate profitable strategies end-to-end
have disappointed. The bottleneck was never idea generation; it was validation, and
LLMs make idea generation cheaper, which makes the multiple-testing problem *worse*.

**Capacity squeeze is the defining constraint.** Allocator demand for systematic
strategies is high — quant was the most-favoured hedge fund category heading into
2026 — and the money is concentrating in large multi-strategy platforms. More capital
chasing similar signals means impact costs rise and edges compress. Strategies that
were priced away over months are now priced away over days.

**Convergence and crowding are rising together.** Common data sources plus common
ML toolkits produce correlated positioning across funds. This is a systemic risk, not
just a return drag: correlated books unwind together.

**Where the remaining edge is:** genuinely novel data, execution quality, capacity
management, faster research iteration, and the unglamorous discipline of not fooling
yourself. That last one is the subject of the next two documents.

---

## Choosing a family

| If you have… | Consider | Avoid |
|---|---|---|
| Small capital, deep technical skill, low latency infra | Market making, crypto cross-venue, microstructure | Equity factors (Sharpe too low to detect at your scale) |
| Large capital, long horizon, institutional constraints | Equity factors, CTA, vol premium | Anything capacity-constrained |
| Strong ML/data capability, medium capital | Stat arb, ML cross-sectional, alt-data events | Latency-sensitive families |
| No latency edge and no novel data | Risk-premium harvesting with excellent cost control | Information-asymmetry strategies — you will be the counterparty being selected against |

**The honest default:** if you cannot articulate a structural or risk-premium reason
the money exists, you are running an information-asymmetry strategy against
better-resourced competitors, and your edge has a short half-life. Size accordingly.

---

**Next:** [02 · Success Factors](02-success-factors.md) — what separates the strategies
in this landscape that survive from the ones that don't.
