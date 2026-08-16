# Quant Trading Research Pack

Autonomous research output on the current state of quantitative trading strategies:
what people actually run, what separates the survivors from the casualties, how to
backtest without lying to yourself, and how to visualise results so the charts can
kill a bad strategy instead of selling it.

**Generated:** 2026-08-16 · **Method:** external-research saturation loop (see below)

---

## Contents

| # | Document | Answers |
|---|---|---|
| 01 | [Strategy Landscape](01-strategy-landscape.md) | What strategy families exist in 2026, their horizons, edge sources, capacity, and decay profiles |
| 02 | [Success Factors](02-success-factors.md) | What actually distinguishes strategies that survive contact with live markets |
| 03 | [Backtesting](03-backtesting.md) | The bias catalogue, the validation ladder, multiple-testing correction, cost modelling, framework selection |
| 04 | [Visualisation](04-visualisation.md) | The chart set for research, validation, and live monitoring — and the design rules that keep them honest |

Read in order for a full picture. Each document stands alone if you only need one.

---

## The one-paragraph version

Quant trading in 2026 is not short of strategy ideas — it is short of *surviving*
ones. Machine learning is now embedded in the research layer of essentially every
serious shop, alternative data has largely commoditised, and allocator demand for
systematic strategies is at a high. The binding constraints have moved downstream:
**selection bias** (you tested 10,000 things and kept the luckiest), **capacity and
crowding** (your edge is someone else's edge, and the trade is full), and **cost
realism** (the backtest didn't pay the spread it would actually have paid). The
disciplines that address those three — honest validation, capacity-aware sizing,
and cost modelling that can kill the strategy — matter more than the signal itself.

---

## How this research was run

The repo's `/autoresearch` engine is a *code*-iteration loop: modify → verify a
mechanical metric → keep or `git revert`. It has no metric to optimise for a
domain-knowledge question like this one, so the **saturation loop** pattern that
`/autoresearch:improve` uses for external research was applied instead, manually:

```
LOOP:
  1. Query a research dimension (strategies / failure modes / validation / visualisation)
  2. Extract net-new claims; discard duplicates of claims already held
  3. Repeat until net-new drops below threshold for consecutive rounds → SATURATED
```

Six query rounds across four dimensions. Rounds 5–6 returned no net-new structural
claims — only restatements of material already captured — so the loop terminated on
saturation rather than on an iteration cap.

**Scope of the claims here.** This is a synthesis of publicly available research and
industry commentary, structured for practitioners. Sharpe ratios, capacity figures,
and decay rates quoted are *indicative industry ranges*, not measured results from
any specific book — they are there to convey relative magnitude between strategy
families, and the spread within any single family is wider than the gap between
families. Nothing here is investment advice, and no strategy described is
backtested or endorsed.

---

## Sources

Primary literature underpinning the validation and overfitting material:

- Bailey & López de Prado — [The Deflated Sharpe Ratio](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2460551) (SSRN)
- Bailey, Borwein, López de Prado & Zhu — [The Probability of Backtest Overfitting](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2326253) (SSRN)
- Bailey et al. — [Statistical Overfitting and Backtest Performance](https://sdm.lbl.gov/oapapers/ssrn-id2507040-bailey.pdf) (LBL)
- López de Prado — [The 10 Reasons Most Machine Learning Funds Fail](https://www.garp.org/hubfs/Whitepapers/a1Z1W0000054x6lUAA.pdf) (GARP)
- [Purged cross-validation](https://en.wikipedia.org/wiki/Purged_cross-validation) — method overview and CPCV
- [Spurious Predictability in Financial Machine Learning](https://arxiv.org/pdf/2604.15531) (arXiv, 2026)
- [Implementation Risk in Portfolio Backtesting](https://arxiv.org/pdf/2603.20319) (arXiv, 2026)

Market structure, strategy landscape, and 2026 context:

- [Quant Hedge Funds in 2026: A Due Diligence Framework by Strategy Type](https://resonanzcapital.com/insights/quant-hedge-funds-in-2026-a-due-diligence-framework-by-strategy-type) — Resonanz Capital
- [Quant Funds Face a "Capacity Squeeze"](https://www.hedgeco.net/news/04/2026/quant-funds-face-a-capacity-squeeze-when-too-much-capital-threatens-alpha.html) — HedgeCo
- [Quant and Systematic Strategies Stay in High Demand](https://hedgeco.net/news/05/2026/quant-and-systematic-strategies-stay-in-high-demand.html) — HedgeCo
- [The AI Revolution in Quant Trading 2026](https://www.quantt.co.uk/resources/ai-revolution-in-quant-trading-2026) — Quantt
- [Alpha Decay in Trading: Why Strategies Stop Working Over Time](https://www.tradingengineeringlab.com/alpha-decay-in-trading-why-strategies-stop-working-over-time/)
- [On the Effect of Alpha Decay and Transaction Costs on the Multi-period Optimal Trading Strategy](https://arxiv.org/abs/2502.04284) (arXiv)

Tooling:

- [The Python Backtesting Landscape (2026)](https://python.financial/)
- [Python Backtesting Frameworks (2026): 7 Compared Honestly](https://quanttradingtools.com/python-backtesting-frameworks/)
- [QuantStats](https://github.com/ranaroussi/quantstats) — portfolio analytics and tearsheets
- [purged-cross-validation](https://github.com/eslazarev/purged-cross-validation) — scikit-learn-compatible purging, embargo, CPCV, DSR
