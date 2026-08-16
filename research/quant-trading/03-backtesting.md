# 03 · Backtesting

A backtest is not a simulation of profit. It is a **falsification tool** — its job is
to kill strategies, and a backtesting process that rarely kills anything is broken.

---

## The bias catalogue

Every one of these produces a positive backtest from a non-existent edge.

| Bias | Mechanism | Detection |
|---|---|---|
| **Look-ahead** | Using data not available at decision time | Timestamp audit: is every input stamped by *availability*, not event date? |
| **Survivorship** | Universe excludes dead names | Check whether delisted/bankrupt securities are present |
| **Restatement** | Fundamentals used as later restated, not as first reported | Requires point-in-time data; check vendor semantics |
| **Selection / data-snooping** | Best of N trials reported as if it were the only trial | Count trials; compute deflated Sharpe |
| **Overfitting** | Parameters tuned to noise | OOS folds; parameter surface should be a plateau, not a spike |
| **Fill assumption** | Assuming fills at prices you would not have received | Compare modelled to realised fills; test at pessimistic prices |
| **Cost naivety** | Modelling commission only | Cost sensitivity sweep |
| **Regime cherry-picking** | Start/end dates that flatter the strategy | Subperiod stability table; randomised start dates |
| **Short-availability** | Shorting names that were unborrowable | Borrow feed; exclude hard-to-borrow |
| **Signal leakage in ML** | Label windows overlapping training data | Purging + embargo (below) |
| **Implementation risk** | The live implementation differs from the researched one | Single codebase; deterministic replay |

**The nastiest of these is look-ahead**, because it hides in mundane places: a daily
bar's close used for a decision "at the close," a fundamental field populated on the
report date rather than the filing date, a universe defined using end-of-period
membership, a `pandas` `shift()` in the wrong direction. Recent research is
explicitly targeting automated look-ahead detection in backtests precisely because
manual auditing is unreliable at scale.

---

## The fill assumption is the whole strategy

For short-horizon strategies, the difference between a Sharpe of 3 and a Sharpe of
–1 is entirely in the fill model.

| Fill model | Realism | Appropriate for |
|---|---|---|
| Mid-price, unlimited size | None | Nothing. Do not ship results using this |
| Close price + fixed bps slippage | Low | Monthly-rebalanced factor research, first pass |
| Next-bar open + spread cost | Medium | Daily-horizon strategies |
| Spread + square-root impact by participation rate | Good | Anything where you are >1% of volume |
| Full L2 order-book replay with queue position | High | Market making, microstructure — mandatory |

The square-root impact law is the practical workhorse:

```
impact ≈ σ · Y · √(Q / V)
```

where `σ` is volatility, `Q` your order size, `V` the interval volume, and `Y` a
calibration constant (commonly ~0.5–1.0, and *you should calibrate it from your own
fills* rather than trusting a literature value).

**If you are providing liquidity, you must model queue position.** A backtest that
assumes your resting order fills whenever price touches your level will overstate
fill rates dramatically — you fill when the queue ahead of you clears, which is
preferentially when the move is against you (adverse selection).

---

## The validation ladder

Climb in order. Each rung is cheaper than the next and kills strategies before you
pay for the next rung.

**1 · In-sample fit** — Sanity only. Tells you the code runs and the signal has the
sign you expected. *Never* a decision input.

**2 · Simple holdout** — Train on the first 70%, test on the last 30%. Cheap and
catches gross overfitting. Weakness: a single OOS path, so it is itself a single
trial you will be tempted to re-use. Once you have looked at it twice, it is in-sample.

**3 · Walk-forward analysis** — Repeatedly train on a rolling/expanding window, test
on the next block, step forward. Mimics real deployment and produces a realistic
equity path. Weakness: still only *one* path through history, and it usually yields
optimistic estimates due to leakage at fold boundaries.

**4 · Purged k-fold with embargo** — The correction for financial time series.

The problem it solves: in finance, **labels overlap in time**. If your label is
"return over the next 5 days," an observation at *t* shares information with
observations at *t±5*. Standard k-fold puts those in different folds, leaking the
test set into training and producing spectacular, fake OOS results.

- **Purging:** remove from the training set any observation whose *label window*
  overlaps the test set.
- **Embargo:** additionally drop a small buffer of observations immediately *after*
  the test set, because serial correlation leaks forward too.

Developed by López de Prado for exactly this failure mode, and now the baseline
expectation for any ML-driven strategy.

**5 · Combinatorial Purged Cross-Validation (CPCV)** — The current best practice for
ML strategies. Rather than one backtest path, CPCV generates many train/test
partitions so that **every part of the series is tested multiple times**, producing a
*distribution* of out-of-sample Sharpe ratios instead of a point estimate.

This is the key conceptual upgrade: **you stop asking "what Sharpe did it get?" and
start asking "what is the distribution of Sharpes, and where does my selected
configuration sit within it?"** Comparative work finds CPCV superior to walk-forward
and standard CV at mitigating overfitting risk. Practical implementations are
available in the [purged-cross-validation](https://github.com/eslazarev/purged-cross-validation)
package (purging, embargo, CPCV, backtest-path reconstruction, and deflated Sharpe).

**6 · Paper trading** — Runs the live code path against live data with no capital.
Catches implementation bugs, data-feed differences, and timing assumptions. Does not
catch impact or adverse selection, because you are not actually in the queue.

**7 · Small live capital** — The only rung that measures impact, adverse selection,
and fill quality. Budget for it as a *research cost*, not as a return-generating
allocation. Deploy at a size where the information is worth more than the loss.

---

## Correcting for multiple testing

Three tools, all from the same research programme, all addressing Factor 2 of
[02 · Success Factors](02-success-factors.md#factor-2--controlling-the-number-of-trials).

### Deflated Sharpe Ratio (DSR)

Adjusts an observed Sharpe for **number of trials, skewness, and kurtosis**, returning
the probability that the true Sharpe exceeds zero. It corrects the two leading sources
of performance inflation: selection bias under multiple testing, and non-normal returns.

Practical use: report DSR next to Sharpe, always. A Sharpe of 1.8 from 8 trials and a
Sharpe of 1.8 from 8,000 trials deflate to very different numbers, and only the
deflated one is a claim about the future.

### Probability of Backtest Overfitting (PBO)

A cross-validation procedure that asks: **does my selection process tend to pick
strategies that underperform the median out-of-sample?** Split the trial set
combinatorially into in-sample and out-of-sample halves; in each split, select the
best in-sample configuration and record its OOS rank. PBO is the fraction of splits
where the in-sample winner lands below the OOS median.

A PBO above ~0.5 means your selection procedure is worse than random — it is actively
selecting for luck. This tests *the process*, not the strategy, which is what makes it
valuable.

### Minimum Backtest Length

Given the number of trials, there is a minimum history length below which a high
Sharpe carries no information at all. Short histories plus many trials guarantee an
impressive-looking winner. If your data does not clear the bar, no amount of
methodology fixes it — you need more history or fewer trials.

**The uncomfortable implication:** these three tools all reduce the number of
strategies you can honestly claim to have found. That is the point. A research
process whose output rate does not fall after adopting them has not adopted them.

---

## Robustness protocol

A strategy that passes the ladder should still survive all of these before deployment.

| Test | What it catches | Pass criterion |
|---|---|---|
| **Parameter sensitivity** | Overfit parameters | Performance forms a *plateau*, not a spike. A peak surrounded by cliffs is noise |
| **Subperiod stability** | Regime dependence | Positive in most subperiods; no single period supplying all P&L |
| **Universe perturbation** | Cherry-picked instruments | Drop a random 20% of the universe, repeat 100×; distribution stays positive |
| **Trade-order Monte Carlo** | Path luck | Bootstrap the trade sequence; drawdown distribution acceptable at the 95th percentile |
| **Entry-timing jitter** | Fragile timing | Randomise entry by ±1 bar; edge survives |
| **Cost multiple sweep** | Cost fragility | Report the multiple at which Sharpe hits zero |
| **Noise injection** | Precision dependence | Add realistic noise to inputs; edge survives |
| **Leave-one-out by contributor** | Concentration | Removing the single best name/day/trade doesn't erase the edge |

**The parameter plateau test is the most informative single check.** Plot performance
across the parameter surface. A real edge is a broad region of acceptable
performance. A spike is a fitted artefact — and importantly, you should then deploy
*the centre of the plateau*, not the peak.

---

## Statistical checks worth running

- **Bootstrap confidence interval on Sharpe** — a point estimate without an interval
  is not a measurement. Block-bootstrap to preserve autocorrelation.
- **t-statistic on mean return** — with the caveat that it is inflated by trial count;
  use DSR for the decision.
- **White's Reality Check / Hansen's SPA** — formal tests for whether the best of N
  strategies beats a benchmark after accounting for the full search.
- **Skewness and kurtosis, always reported.** A Sharpe of 2 with skew of –4 is a
  different object from a Sharpe of 2 with skew of +1, and the summary statistic
  conceals it.
- **Autocorrelation of returns** — positive serial correlation inflates Sharpe;
  it is also a signature of stale marks in illiquid instruments.

---

## Vectorised vs event-driven

The frameworks split on one axis, and the choice determines what you can trust.

**Vectorised** runs the strategy as array operations across the whole history at once.
Fast, expressive for signal research — and it lies to you about microstructure.
Position changes are computed from signal arrays without an order lifecycle, so
partial fills, queue position, and order rejection do not exist.

**Event-driven** walks the data bar-by-bar or tick-by-tick, re-evaluating order state,
slippage, and fills at each step. Slower, more code, and the only kind of result you
should trust for anything execution-sensitive.

**The pragmatic pattern:** use vectorised for *search* (screening thousands of
variants for candidates) and event-driven for *validation* (confirming the handful of
survivors under realistic execution). Report only the event-driven numbers.

### Framework selection (2026)

| Framework | Paradigm | Best for | Watch out for |
|---|---|---|---|
| **NautilusTrader** | Event-driven | Execution-sensitive strategies; backtest→live parity; realistic fills on thin books | Steeper learning curve; more infrastructure to stand up |
| **VectorBT** | Vectorised | Massive parameter search — thousands of variants quickly | Light execution semantics; open-source tier has less infra than PRO |
| **Zipline-Reloaded** | Event-driven | Long/short equity factor research; the Pipeline API remains uniquely expressive for dynamic universes | Data ingestion is a project in itself; asset model assumes US equities |
| **Backtrader** | Event-driven | Inheriting existing code; large tutorial corpus | Frozen project — starting fresh on it in 2026 is choosing yesterday's tooling |
| **backtesting.py** | Event-driven | Small single-asset studies, teaching | Not built for portfolio-level work |
| **QuantConnect LEAN** | Event-driven | Integrated data + live deployment across asset classes | Platform coupling |

The decision rule: **if your strategy lives or dies by execution mechanics, choose
event-driven with realistic order modelling** — that is the category that survives the
jump to live. If you are screening signals at a monthly horizon, vectorised is the
right tool and the execution shortcuts are immaterial.

---

## Reproducibility requirements

Non-negotiable, because a backtest you cannot reproduce is an anecdote.

- **Versioned data snapshots.** Vendors revise history. Pin the snapshot ID with the result.
- **Seeded randomness** everywhere, including train/test splits and any stochastic model.
- **Pinned dependencies.** A minor version bump in a numerical library changes results.
- **Single codebase for backtest and live.** The most valuable structural property you
  can have — it makes implementation risk structurally impossible rather than merely unlikely.
- **Deterministic replay.** Reproduce any historical decision exactly, from stored inputs.
- **Recorded trial log.** Every run, with parameters and outcome. This is what makes
  DSR and PBO computable rather than aspirational.

---

## The backtest report card

The minimum set of numbers to publish for any strategy. Anything missing is a finding,
not an omission.

```
STRATEGY:            <name>            MECHANISM: <one sentence: why this money exists>
PERIOD:              <start> – <end>   UNIVERSE:  <n> instruments, survivorship-free: Y/N
DATA SNAPSHOT:       <version id>      TRIALS RUN: <n>

RETURN
  CAGR                    x.x%          Gross / Net:        x.x% / x.x%
  Sharpe (net)            x.xx          Deflated Sharpe:    x.xx
  Sortino                 x.xx          PBO:                x.xx
  Skew / Kurtosis         x.x / x.x     Sharpe 95% CI:      [x.xx, x.xx]

RISK
  Max drawdown            xx.x%         Longest DD (days):  xxx
  Calmar                  x.xx          CVaR (95%, daily):  x.x%
  Worst day               x.x%          Vol (annualised):   xx.x%

IMPLEMENTATION
  Annual turnover         xxx%          Cost as % of gross edge: xx%
  Edge dies at cost mult. x.x×          Capacity (Sharpe>1):     $xxM
  Avg participation rate  x.x%          Borrow-constrained names: xx%

VALIDATION
  Method: <walk-forward | purged k-fold | CPCV>    OOS folds: <n>
  OOS Sharpe distribution: median x.xx, 5th pct x.xx
  Parameter surface: plateau / spike               Subperiod positive: x of y

KILL CRITERIA: <mechanical rule for size reduction and retirement>
```

If the DSR is low, the PBO is high, or the cost-death multiple is under 2×, the
strategy does not deploy — regardless of how good the headline Sharpe looks.

---

**Next:** [04 · Visualisation](04-visualisation.md) — the charts that make these numbers
legible, and the design rules that stop charts from flattering a bad strategy.
