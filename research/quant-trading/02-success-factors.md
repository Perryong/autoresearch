# 02 · Success Factors

What actually separates quant strategies that survive live trading from the ones
that die. Ordered by how much damage each factor does when you get it wrong.

---

## The uncomfortable framing

Most strategies that fail in production **did not fail** — they never worked. The
backtest was a measurement error, and live trading corrected it. That reframing
matters because it changes what you fix: not the strategy, but the process that
produced confidence in it.

A useful prior: **expect live Sharpe to be roughly half your backtest Sharpe**, and
treat any strategy whose live performance matches its backtest as suspicious rather
than validated (it usually means the backtest period leaked into the live period).

---

## Factor 1 — An economic reason the edge exists

**The single highest-value filter, and the cheapest to apply.**

Before any code: write one paragraph answering *why does this money exist, and why
hasn't it been taken?* The valid answers are risk premium, liquidity provision,
structural constraint, or information asymmetry ([see 01](01-strategy-landscape.md#the-organising-question)).

| Answer given | Verdict |
|---|---|
| "I'm paid for bearing crash risk others avoid" | Valid — durable, but size for the tail |
| "Index funds must buy at the close on rebalance day" | Valid — check the constraint still binds |
| "I quote both sides and earn the spread" | Valid — check you can defend it technically |
| "My model processes filings faster than the market" | Valid but decaying — measure the half-life |
| "The model found a pattern with high accuracy" | **Not an answer.** This is the failure mode |

Strategies with a stated economic mechanism can be *monitored* — you can watch
whether the mechanism still holds. Pattern-only strategies can only be watched for
P&L, by which point you have already lost the money.

## Factor 2 — Controlling the number of trials

**The most under-appreciated killer.** Selection bias, not bad modelling, is what
makes most backtests worthless.

The mechanism: test enough variants and the best one looks excellent *by
construction*. The probability of selecting an overfit strategy grows rapidly with
the number of trials. If you test 1,000 zero-alpha strategies, your best one will
show a backtest Sharpe near 3 — and will earn nothing.

What this demands in practice:

- **Count your trials and record them.** Every parameter tweak, every universe
  change, every re-run after "fixing" something is a trial. Most teams have no idea
  whether their number is 12 or 12,000. If you don't know it, you cannot correct for it.
- **Correct your significance threshold for that count.** The [Deflated Sharpe Ratio](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2460551)
  adjusts the reported Sharpe for number of trials, skewness, and kurtosis. A Sharpe
  of 2.0 from 5 trials and a Sharpe of 2.0 from 5,000 trials are not the same claim.
- **Hypothesis first, data second.** Form the economic hypothesis, then test it once.
  This is the opposite of a hyperparameter sweep, and it is why sweeps should be a
  last resort rather than the default research mode.
- **Keep a genuinely untouched holdout.** Once you look at it, it is in-sample. Most
  teams burn theirs in the first month and never admit it.

The formal tooling — Probability of Backtest Overfitting (PBO), minimum backtest
length, Combinatorial Purged CV — is covered in [03 · Backtesting](03-backtesting.md#correcting-for-multiple-testing).

## Factor 3 — Cost realism

The most common way a real edge turns into a real loss.

**Full cost stack** — most backtests model the first line and stop:

| Component | Typically modelled? | Notes |
|---|---|---|
| Commission / exchange fees | Yes | The easy part; also the smallest part |
| Bid-ask spread | Sometimes | Use the spread *at your trade time*, not the daily average |
| Market impact | **Rarely** | Scales roughly with the square root of participation rate |
| Borrow cost (shorts) | Rarely | Hard-to-borrow names are often exactly the ones your signal likes |
| Financing / funding | Rarely | Dominant for leveraged and carry strategies |
| Slippage vs decision price | Rarely | The gap between signal generation and fill |
| Opportunity cost of unfilled orders | Almost never | Your best trades are the hardest to fill |

Two rules that catch most of the damage:

1. **Run a cost sensitivity sweep, and report the level at which the edge dies.**
   Plot Sharpe against assumed cost multiplier (1×, 2×, 5× your estimate). A strategy
   that survives 1× and dies at 1.5× is not a strategy — it is a cost estimate with
   a P&L attached. Publish this number alongside the Sharpe.
2. **Compute cost as a fraction of gross edge per trade.** If costs eat >30% of gross
   edge, the strategy is fragile to any deterioration in execution or liquidity.

Turnover is the multiplier on all of this. A signal with a 2% monthly edge and 20×
annual turnover is a very different proposition from the same edge at 2× turnover.

## Factor 4 — Data quality and point-in-time discipline

Bad data produces edges that do not exist, and it does so silently.

| Problem | What it fabricates | Fix |
|---|---|---|
| **Survivorship bias** | Momentum and quality edges that vanish once failures are included | Use a universe including delisted/bankrupt names, with delisting returns |
| **Restatement bias** | Fundamental signals that "predict" using numbers published months later | Point-in-time / as-first-reported data, never the restated series |
| **Look-ahead in timestamps** | Everything | Timestamp by *availability to you*, not by event date |
| **Corporate action errors** | Fake gaps that look like huge alpha | Verify split/dividend adjustment; spot-check outliers manually |
| **Short availability** | Short legs that were never borrowable | Model borrow availability and cost, especially for small caps |
| **Vendor revisions** | Backtests that change when you re-run them | Snapshot and version your data; a backtest must be reproducible bit-for-bit |

**The diagnostic that catches most of these:** sort your backtest's most profitable
trades by contribution and inspect the top 20 by hand. Data errors concentrate in the
tails. If your P&L is dominated by a handful of names on a handful of days, you are
usually looking at a data problem, not an edge.

## Factor 5 — Breadth over strength

The fundamental law of active management:

```
IR ≈ IC × √breadth
```

Information ratio scales with the *square root of the number of independent bets*,
and only linearly with skill. This has a blunt practical consequence: **many weak,
weakly-correlated signals beat one strong signal**, and it is far easier to find
another uncorrelated signal than to improve an existing one.

The word doing the work is *independent*. Fifty signals that are all momentum
variants have a breadth close to one. Measure the correlation of your signals'
returns, not their formulas.

## Factor 6 — Risk management and position sizing

Sizing decides survival; the signal only decides the drift.

- **Volatility targeting.** Scale positions inversely to recent realised volatility so
  risk contribution stays stable. This alone typically improves realised Sharpe and,
  more importantly, prevents the position sizes that end the fund.
- **Fractional Kelly.** Full Kelly maximises long-run growth *under the assumption
  that your estimated edge is correct*. Your edge estimate is upward-biased (see
  Factor 2), and Kelly is brutally sensitive to that. Half-Kelly or less is the
  practitioner standard; the growth cost is small and the ruin-risk reduction is large.
- **Correlation-aware limits.** Position limits per name are insufficient — cluster by
  factor, sector, and realised correlation. Your true concentration is almost always
  higher than your nominal one.
- **Predefined drawdown policy.** Decide *before* trading what drawdown triggers a size
  reduction and what triggers a shutdown. Deciding this mid-drawdown produces the
  worst outcome available: de-risking at the bottom.
- **Match tail risk to strategy skew.** Short-vol and event strategies need CVaR and
  stress-scenario limits, because their Sharpe understates their risk by construction.

## Factor 7 — Capacity and crowding awareness

The strategy scales until it doesn't. Past a threshold, impact costs and competition
eat the edge — this is the "capacity squeeze" now widely discussed as more capital
concentrates into systematic strategies.

- **Estimate capacity explicitly:** at what AUM does modelled impact cost consume the
  edge? Produce a Sharpe-vs-AUM curve, not a single number.
- **Monitor crowding:** correlation of your returns to public systematic benchmarks,
  short interest and borrow rates on your longs, and the behaviour of your book during
  known deleveraging events.
- **The crowding tail risk is asymmetric.** Correlated books unwind together, so your
  worst days are precisely the days everyone else is also forced to sell. Backtests
  never contain this, because it depends on positioning that did not exist historically.

## Factor 8 — Alpha decay monitoring and predefined retirement

Every information-asymmetry edge decays. The failure is not decay — it is *failing to
notice*, and continuing to allocate to a dead strategy.

- **Track live-vs-backtest continuously.** Plot realised cumulative P&L against the
  backtest-implied expectation cone. A strategy tracking the bottom edge of its cone
  for months is telling you something.
- **Define kill criteria in advance,** mechanically: *"if rolling 6-month Sharpe < 0
  and the economic mechanism no longer holds, cut size 50%; if 12-month < 0, retire."*
  Written before deployment, when you are not emotionally invested.
- **Distinguish decay from drawdown.** A CTA in a flat year is experiencing a normal
  drawdown; a microstructure signal whose IC has fallen monotonically for six months
  is decaying. The mechanism tells you which — another reason Factor 1 matters.

## Factor 9 — Execution and infrastructure

- **One codebase for backtest and live.** If research and production are separate
  implementations, they *will* diverge, and the divergence will be discovered
  expensively. This is the single highest-leverage engineering decision.
- **Transaction cost analysis as a feedback loop.** Compare realised fills to modelled
  fills, per strategy, continuously. When they diverge, your backtest is now wrong and
  you should know before your P&L tells you.
- **Latency where it matters, not everywhere.** A monthly-rebalanced factor book does
  not need colocation. A microstructure strategy does. Spending on the wrong one is a
  common and expensive error.
- **Deterministic replay.** You must be able to reproduce any historical day's
  decisions exactly. Without it, post-mortems are guesswork.

## Factor 10 — Research process and organisational discipline

- **Reproducibility:** versioned data snapshots, pinned dependencies, seeded
  randomness. A result you cannot reproduce is not a result.
- **Separate the person who builds from the person who validates** where team size
  allows. Self-validation is where trial-counting quietly fails.
- **Log negative results.** Teams that discard failed experiments re-run them
  eighteen months later and count them as new evidence.
- **Document the mechanism, not just the parameters.** The reason a strategy was
  believed to work is the thing you need when it stops working — and it is the thing
  that is never written down.

---

## Failure taxonomy

Symptom → most likely root cause → what to do.

| Symptom | Likely cause | Action |
|---|---|---|
| Live Sharpe far below backtest, from day one | Selection bias / overfitting | Recompute DSR and PBO; count trials honestly |
| Live P&L tracks backtest, then decays over months | Genuine alpha decay or crowding | Check mechanism; measure signal IC trend |
| Gross P&L positive, net P&L negative | Cost model understated | TCA vs model; re-run cost sensitivity sweep |
| Backtest returns dominated by a few days/names | Data errors or unmodelled illiquidity | Manual inspection of top contributors |
| Excellent Sharpe, occasional catastrophic day | Negative skew, unmodelled tail | Switch to CVaR/stress limits; reduce leverage |
| Performance good in-sample, poor in every OOS fold | Overfitting, confirmed | Retire; do not re-tune on the OOS data |
| Fills systematically worse than modelled | Impact/adverse selection underestimated | Reduce participation rate; re-estimate capacity |
| Correlated losses with peers on stress days | Crowding | Reduce size; diversify signal sources |
| Backtest results change on re-run | No data versioning | Fix reproducibility before any other work |

---

## The pre-deployment checklist

Answer all of these in writing before risking capital. An unanswerable question is a
finding.

- [ ] **Mechanism:** why does this money exist, and why hasn't it been taken?
- [ ] **Trials:** how many variants were tested, and what is the deflated Sharpe?
- [ ] **Holdout:** is there a genuinely untouched period, and what did it show?
- [ ] **Costs:** at what cost multiple does the edge die? (Report the number.)
- [ ] **Data:** point-in-time? survivorship-free? snapshot-versioned?
- [ ] **Capacity:** at what AUM does modelled impact consume the edge?
- [ ] **Skew:** what is the worst plausible day, and can the book survive it?
- [ ] **Breadth:** how many *independent* bets, measured by return correlation?
- [ ] **Sizing:** what is the vol target and the Kelly fraction, and why that fraction?
- [ ] **Kill criteria:** what mechanically triggers size reduction and retirement?
- [ ] **Parity:** is the live code the same code as the backtest code?
- [ ] **Monitoring:** what is tracked daily, and what alerts fire on what threshold?

---

**Next:** [03 · Backtesting](03-backtesting.md) — the methodology that makes Factor 2
and Factor 3 tractable.
