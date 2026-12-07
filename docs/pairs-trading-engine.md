---
layout: default
title: Pairs Trading Engine
nav_order: 13
description: Research and proposed institutional-grade specification for GeFi's Pairs Trading Engine.
---

# Pairs Trading Engine
{: .no_toc }

**Research and proposed model specification**  
**Model reference:** GF-M58  
**Current product status:** Research specification; not runnable; not evaluated  
**Research date:** 7 December 2026

{: .warning }
This document is a research and design proposal. It does not describe a deployed trading system, verified live signals, historical performance, or investment advice. The live model page explicitly states that the model is not runnable and not evaluated. No performance, accuracy, capacity, latency, or profitability claims are made here.

## Executive summary

Pairs trading is a relative-value strategy that takes offsetting positions in two securities whose historical relationship is sufficiently stable to support a mean-reverting spread hypothesis. The strategy seeks to monetize temporary relative mispricing while reducing selected common market exposures. It is a form of statistical arbitrage, not risk-free arbitrage: convergence is uncertain, relationships can break, and financing, borrow, execution, liquidity, corporate actions, and model-selection costs can overwhelm a paper signal.

The current GeFi page describes an intended signal-only workflow: identify cointegrated pairs, calculate a live spread z-score, compare it with entry and exit bands, and emit a signal when a threshold is crossed. This is a reasonable research starting point, but it is not yet a complete institutional model specification. A credible implementation must define the eligible universe, pair-selection protocol, hedge-ratio estimation, spread construction, entry/exit/stop logic, portfolio aggregation, execution assumptions, risk controls, and out-of-sample evaluation.

**Recommended product direction:** retain the initial model as an explainable, deterministic, signal-only cointegration engine. Treat machine learning and regime detection as optional ranking or risk overlays only after the classical baseline is independently validated. Do not use a black-box predictor to replace the economic and statistical definition of the spread.

## 1. Strategy definition and economic intuition

For two non-stationary price series, a linear combination may be stationary even when each price series is not. If log prices are (p^A_t) and (p^B_t), a candidate spread is:

$$
s_t = p^A_t - \alpha - \beta p^B_t
$$

where \(\alpha\) is the intercept and \(\beta\) is the hedge ratio estimated from a training window. If the spread is stationary and sufficiently persistent in its relationship, deviations from its estimated equilibrium may provide a signal to trade the two legs in opposite directions.

This is distinct from correlation. Correlation measures co-movement over a selected sample; cointegration tests whether a linear combination of non-stationary series is stationary. High correlation alone does not establish a long-run equilibrium, and a cointegrating relationship does not guarantee profitable convergence over the investor's holding horizon.

A pair trade is also not automatically dollar-neutral, beta-neutral, sector-neutral, or market-neutral. The hedge ratio in a log-price or regression spread is not necessarily the same as the share ratio, dollar exposure, beta hedge, or risk contribution. The implementation must state which neutrality objective it targets and measure the residual exposures.

## 2. Research findings and implications

### 2.1 Distance, cointegration, time-series and copula approaches

The literature identifies several broad approaches:

- **Distance approach:** ranks normalized price paths by historical distance. It is comparatively simple and computationally efficient, but path similarity does not prove a stable equilibrium.
- **Cointegration approach:** tests whether a hedge-ratio-weighted combination of price series is stationary. It offers an interpretable long-run relationship, but inference is sensitive to sample choice, model specification, multiple testing and structural change.
- **Time-series / stochastic-control approach:** models spread dynamics and optimizes entry, exit, holding and position rules. It can make trading decisions more economically explicit, but parameter uncertainty and process misspecification remain material.
- **Copula approach:** models dependence beyond linear correlation and can describe tail dependence. It is more flexible, but adds estimation and model-selection complexity.
- **Machine-learning approach:** can rank candidate pairs, estimate conditional outcomes or adapt thresholds. It must be evaluated against simple baselines and must not be judged by classification accuracy alone.

Rad, Low and Faff (2016) compare distance, cointegration and copula approaches across US equities and show why results depend on method, sample period and trading costs. Their evidence is historical, not a guarantee of current or future profitability. Gatev, Goetzmann and Rouwenhorst (2006) provide the foundational distance-based evidence over 1962–2002. The 2016 review by Krauss organizes the broader statistical-arbitrage literature and emphasizes market frictions.

**Design implication:** GeFi should expose the method used to select each pair, retain a benchmark distance method for comparison, and report the incremental contribution of any more complex approach.

### 2.2 Cointegration is a filter, not a profit forecast

The Engle–Granger two-step method estimates a long-run relationship and tests residual stationarity. The Johansen framework provides a system-based maximum-likelihood approach and can identify the cointegration rank in a multivariate system. They are not interchangeable in every setting.

Important implementation cautions:

1. Standard critical values and p-values depend on the deterministic terms, lag structure, integration assumptions and test specification.
2. A p-value threshold does not measure the probability that a pair will remain cointegrated or that a trade will be profitable.
3. Testing many candidate pairs creates a multiple-hypothesis problem. A nominal 5% threshold can produce many false discoveries when the search universe is large.
4. The hedge ratio and spread parameters must be estimated only from information available at the decision time.
5. Repeatedly retesting and selecting the best historical pairs can introduce selection bias and inflate apparent performance.
6. Cointegration can weaken or disappear after mergers, spin-offs, index changes, business-model changes, regulation, commodity shocks or other structural breaks.

**Recommendation:** use a staged discovery pipeline: economic/sector eligibility → data quality → integration-order checks → cointegration test → stability checks → spread-dynamics checks → liquidity/borrow feasibility → portfolio diversification constraints. Correct for multiple testing or use a false-discovery-rate procedure, and log the complete number of pairs and parameter trials.

### 2.3 Spread dynamics, half-life and z-scores

For a spread with estimated mean \(\mu_s\) and standard deviation \(\sigma_s\), a rolling standardized deviation is:

$$
z_t = \frac{s_t - \mu_{s,t}}{\sigma_{s,t}}
$$

The mean and volatility estimates must be causal: at time \(t\), they may use only observations available before the order decision. The implementation must specify whether the current bar is included, how missing observations are handled, and how parameters are refreshed.

A common mean-reversion approximation is an Ornstein–Uhlenbeck process:

$$
ds_t = \kappa(\mu-s_t)dt + \sigma dW_t
$$

For \(\kappa>0\), the continuous-time half-life is \(\ln(2)/\kappa\). In a discrete autoregressive representation \(\Delta s_t = a + \phi s_{t-1} + \epsilon_t\), a stable mean-reverting process requires an appropriate negative adjustment coefficient; the half-life approximation is \(-\ln(2)/\ln(1+\phi)\) when the mapping and parameter range are valid.

Half-life is a descriptive estimate, not a reliable timer or guarantee of convergence. Confidence intervals, parameter stability, sampling frequency and regime changes matter. Very short estimated half-lives can be dominated by microstructure noise; very long ones can imply capital is tied up while the relationship drifts.

**Recommendation:** publish half-life with uncertainty and sample frequency; use it as an eligibility/risk feature, not a standalone entry trigger.

### 2.4 Market regimes and adaptive models

Recent research explores regime-aware approaches, including hidden Markov models and reinforcement learning, to condition allocation on spread volatility and mean-reversion state. Such approaches are promising research extensions, but results from simulations or selected samples are not evidence of production performance.

A sensible sequence is:

1. Establish a fully specified deterministic baseline.
2. Add a regime classifier using only lagged and observable features.
3. Test whether the regime overlay improves net, out-of-sample portfolio outcomes after costs.
4. Run ablation tests to isolate the overlay's contribution.
5. Retain a safe fallback to the baseline or no-trade state when the regime model is uncertain or out of distribution.

The model should not assume that a bullish/bearish market label directly determines whether a pair will converge. Spread-specific dynamics and the economic relationship between the assets remain central.

### 2.5 Portfolio-level diversification

Choosing the individually strongest cointegrated pairs can create a concentrated portfolio. Multiple selected pairs may share the same issuer, sector, factor, funding source or underlying economic shock. A network-science study by Grande and Borondo (2025) highlights the importance of considering the broader cointegration network and pair interactions when constructing diversified portfolios.

**Recommendation:** construct a portfolio, not just a ranked list. Limit overlapping legs and correlated spread exposures; estimate aggregate sector, market beta, size, value, momentum, volatility and currency exposures; and allocate risk by spread volatility or expected shortfall rather than equal pair counts alone.

### 2.6 Trading frictions and short-sale constraints

A backtest that ignores trading frictions is not an investable result. At minimum, model:

- Commissions, exchange and regulatory fees.
- Bid–ask spread and slippage on both legs.
- Market impact as a function of order size and liquidity.
- Borrow availability, borrow fees and recalls for short positions.
- Financing and margin requirements.
- Partial fills, asynchronous leg execution and legging risk.
- Trading halts, price limits, settlement calendars and venue constraints.
- Corporate actions, dividends, splits, spin-offs and delistings.

Xu and Yang (2024) show that short-selling costs can alter optimal allocations asymmetrically and that margin constraints can materially affect the strategy. The engine should therefore distinguish a statistical signal from an executable trade. If a required short cannot be borrowed, the correct state is unavailable / no trade, not a simulated fill.

## 3. Proposed model architecture

The following is a proposed research architecture, not a statement about current GeFi implementation.

### Stage A — Universe and data eligibility

Define supported asset classes and venues explicitly. Begin with liquid, borrowable equities or ETFs within economically related groups. Crypto spot pairs, perpetual futures, FX and cross-listed securities have different funding, trading-hour, custody and shorting mechanics and should be separate configurations rather than silently pooled.

For each instrument, require point-in-time identifiers, exchange and currency, timestamps/time zone, trading calendar, corporate-action history, adjusted and unadjusted prices, volume, bid/ask or a documented spread proxy, borrow/locate data where applicable, and delisting coverage. Reject stale, duplicated, crossed, non-positive or materially incomplete observations. Never forward-fill a missing close into a tradable price without an explicit policy.

### Stage B — Candidate pair generation

Prefer economically plausible candidate groups before statistical screening: same industry, close substitutes, share classes, related ETFs, dual listings or assets with a documented common driver. This reduces an unconstrained combinatorial search and improves interpretability.

Record why each pair entered the candidate universe. Keep pair direction canonical so that (A, B) and (B, A) are not counted as independent discoveries. Use a point-in-time universe to avoid survivorship bias.

### Stage C — Statistical validation

For each candidate pair:

1. Check data continuity, corporate actions and compatible trading calendars.
2. Test integration order using appropriate unit-root tests, with deterministic terms and lag selection documented.
3. Estimate the cointegrating relationship using Engle–Granger or Johansen, selected according to the dimensionality and research design.
4. Apply multiple-testing controls across the full candidate set.
5. Test parameter and residual stability across subperiods and plausible windows.
6. Estimate spread mean-reversion speed, volatility, half-life and uncertainty.
7. Check economic plausibility, liquidity, borrow and execution feasibility.

Do not label a pair “cointegrated” based only on a single in-sample p-value. Preserve the test statistic, critical value or p-value, model specification, sample period, number of trials, adjustment method and result timestamp.

### Stage D — Signal generation

A transparent baseline can use z-score bands, but the rules must be explicit. For a spread defined as A minus beta times B:

- If \(z_t\) exceeds a positive entry threshold, the candidate signal is long B / short A.
- If \(z_t\) falls below a negative entry threshold, the candidate signal is long A / short B.
- Exit when the spread returns to a pre-defined equilibrium band or another explicit take-profit rule is met.
- Exit or reduce exposure when a stop threshold, maximum holding period, stability failure, borrow failure or risk limit is reached.

The sign convention must be tested and displayed in the product. The engine must define whether thresholds are crossed on close or intraday, whether orders are placed at the next executable quote, and how overlapping signals are handled. Entry and exit thresholds must be calibrated on training/validation data and frozen before the final test.

A z-score crossing is a signal condition, not an execution price or expected return. A signal should include timestamp, pair and leg identifiers, spread definition, hedge ratio, z-score, thresholds, direction, confidence/quality diagnostics, validity window, and reasons for rejection or no-trade.

### Stage E — Sizing and portfolio controls

Size both legs from a documented risk budget. Avoid treating a regression hedge ratio as a complete sizing rule. Compute shares and notionals using executable prices and explicit currency conversion. Report gross and net exposure, pair-level and portfolio-level beta, factor and sector exposure, concentration, liquidity usage, borrow utilization, margin and stress losses.

Recommended controls include:

- Maximum gross exposure and per-pair risk budget.
- Maximum issuer, sector, factor and currency concentration.
- Maximum participation rate relative to ADV.
- Minimum borrow availability and maximum borrow fee.
- Maximum spread volatility and maximum holding period.
- Stop trading on data-quality failures, stale prices, broken market data or unstable parameters.
- Portfolio drawdown and expected-shortfall limits.
- A kill switch and deterministic no-trade fallback.

These are configurable controls; thresholds should be set from the mandate and market, not invented as universal constants.

### Stage F — Monitoring and model governance

Monitor live pair stability, rolling test statistics, hedge-ratio drift, spread residuals, realized versus expected slippage, borrow cost, fill quality, exposure drift, rejected orders and data latency. A statistical break should trigger review, position reduction or suspension according to a documented policy. Avoid automatic re-estimation that silently changes the economic relationship while a position is open.

Version the data, universe, feature definitions, model code, parameter set, calibration window and decision output. Preserve reproducible signal records and audit logs. Any model change should be independently validated and compared with the prior approved version.

## 4. Backtesting and validation protocol

A credible evaluation should use chronological, point-in-time testing and separate discovery from evaluation.

### 4.1 Recommended experimental design

- **Universe:** document the point-in-time asset universe, venue eligibility, delisted securities and pair-generation logic.
- **Data:** use adjusted prices for return accounting while retaining unadjusted prices and corporate-action events for execution reconstruction. Apply a consistent timestamp and calendar policy.
- **Discovery:** select candidate pairs using only the training window.
- **Validation:** select model and parameters using a later validation window.
- **Final test:** evaluate once on a held-out period not used for pair selection, threshold tuning or model choice.
- **Walk-forward:** repeat the process through rolling or expanding windows to test stability over time.
- **Execution:** generate signals from information available at the decision time and execute at the next realistically available price/quote, with costs and partial-fill assumptions.
- **Benchmark:** compare with no-trade, random eligible pairs, distance-based pairs, simple cointegration/z-score, and relevant market/sector or factor benchmarks.
- **Ablation:** remove each optional component (regime model, ML ranking, network filter, dynamic hedge ratio) to measure incremental value.

Do not randomly shuffle time-series observations. If supervised learning labels or features overlap in time, use purging and embargoes appropriate to the label horizon to prevent leakage between training and test folds.

### 4.2 Required metrics

Report gross and net total return, annualized return, annualized volatility, Sharpe and Sortino ratios, maximum drawdown, Calmar ratio, profit factor, win rate, average win/loss, turnover, trade count, average and maximum holding period, exposure utilization, capacity estimate, and tail loss metrics. Include benchmark-relative returns and factor exposures where relevant.

Report transaction-cost decomposition by commissions, spread, slippage, impact, borrow and financing. Show sensitivity under base, stressed and conservative cost assumptions. Include pair-level and portfolio-level distributions, not only the best-performing pair or aggregate Sharpe ratio.

For every result, show the evaluation dates, frequency, universe, number of pairs tested, number selected, parameter-search count, rebalance schedule, execution assumptions and confidence intervals where feasible.

### 4.3 Statistical safeguards

- Correct for multiple testing in pair discovery and parameter selection.
- Use a Deflated Sharpe Ratio or comparable adjustment when many strategies or configurations are tested.
- Estimate uncertainty using block/bootstrap methods that preserve serial dependence where appropriate.
- Evaluate performance across distinct market regimes and subperiods.
- Test parameter sensitivity; a strategy that works only at one narrow threshold is fragile.
- Keep a final untouched test set and do not repeatedly tune against it.
- Compare the live or paper-trading period with the pre-registered backtest after deployment.

Bailey and López de Prado (2014) explain how selection bias, multiple testing and non-normal returns can inflate reported Sharpe ratios. A high backtest Sharpe ratio is not sufficient evidence of a robust strategy.

### 4.4 Minimum acceptance gates (proposed, not measured)

The following are suggested governance gates to be agreed before testing; they are not observed GeFi results:

1. No look-ahead, survivorship or corporate-action leakage in an independently reviewed test.
2. Positive net expectancy under a conservative, documented cost model.
3. Performance not dependent on a single pair, sector, regime or narrow parameter choice.
4. Risk-adjusted performance that remains credible after multiple-testing adjustment.
5. No material breach of pre-defined exposure, liquidity, borrow or drawdown limits.
6. Stable or explicitly suspended behavior when cointegration and hedge-ratio diagnostics deteriorate.
7. Reproducible results from versioned inputs, code and configuration.
8. Paper-trading evidence before any claim of live readiness.

A numeric Sharpe, return, drawdown, accuracy or capacity hurdle should be set only after the target market, frequency, mandate, leverage, financing and execution venue are specified.

## 5. Explainability and user-facing output

For each candidate pair and signal, provide:

- Instrument names, tickers, venues, currencies and economic rationale.
- Selection method and selection timestamp.
- Sample window, data frequency and number of observations.
- Cointegration method, statistic, p-value/critical value and multiple-testing adjustment.
- Hedge ratio, intercept, spread formula and parameter uncertainty.
- Current spread, rolling mean/volatility, z-score and entry/exit bands.
- Half-life estimate, confidence interval and stability diagnostics.
- Signal direction, timestamp, expiry and exact rule that fired.
- Liquidity, borrow, estimated costs and feasibility status.
- Gross/net exposure and factor/sector risk estimates.
- Known limitations, warnings and reasons for no-trade.

Distinguish **candidate**, **statistically eligible**, **signal active**, **execution feasible**, **position open**, **suspended** and **retired** states. Do not display a signal as a recommendation to trade or imply guaranteed convergence.

## 6. Risks and failure modes

| Risk | Why it matters | Recommended control |
|---|---|---|
| Spurious selection | Large pair universes generate false positives | Multiple-testing adjustment; economic filters; untouched tests |
| Structural break | Long-run relationship may disappear | Stability monitoring; event flags; suspend/review policy |
| Hedge-ratio drift | Spread definition may become stale | Rolling diagnostics; controlled recalibration |
| Regime dependence | Mean reversion can slow or reverse | Regime tests; stress periods; max holding time |
| Short-sale constraints | Borrow may be unavailable or expensive | Live locate/borrow checks; fee and recall modelling |
| Execution / legging | Two legs may not fill together | Synchronized execution logic; residual-leg limits |
| Liquidity / impact | Capacity can be far below paper notional | ADV limits; order-book/spread-aware costs |
| Corporate actions | Adjusted histories can distort executable prices | Point-in-time corporate-action ledger |
| Data leakage | Future data inflates backtest results | Causal features; time splits; audit and reproducibility |
| Crowding / correlation | Selected pairs may share hidden exposures | Portfolio/network constraints; factor stress tests |
| Model overfit | Parameter search inflates historical results | Trial logging; DSR/PBO-style diagnostics; walk-forward |

## 7. Recommended development roadmap

**Phase 0 — Specification and data contract**
- Select initial asset class, venues, frequency and eligible universe.
- Define instrument identity, calendar, corporate-action, price and borrow schemas.
- Freeze signal semantics, neutrality objective and risk constraints.

**Phase 1 — Transparent baseline**
- Implement candidate generation and Engle–Granger baseline with a documented alternative test.
- Implement hedge ratio, spread, z-score, entry/exit, stop and maximum holding rules.
- Produce deterministic signal records and no-trade reasons.

**Phase 2 — Research-grade backtester**
- Add point-in-time universe, delistings, corporate actions, realistic two-leg execution and full cost decomposition.
- Add chronological walk-forward, multiple-testing controls, benchmarks, stress tests and reproducible reports.

**Phase 3 — Portfolio construction and monitoring**
- Add overlap and factor constraints, borrow-aware sizing, exposure controls and portfolio stress tests.
- Add parameter/stability monitoring, alerts, audit logs and model versioning.

**Phase 4 — Optional intelligence overlays**
- Evaluate ML pair ranking, regime classification, copula dependence or network diversification independently.
- Require ablations and out-of-sample net improvement over the approved baseline.
- Keep the deterministic baseline and no-trade fallback available.

**Phase 5 — Controlled operational validation**
- Run shadow/paper trading with live data and recorded executable quotes.
- Compare predicted costs and fills with observed outcomes.
- Define approval, rollback, kill-switch and incident procedures before any production execution integration.

## 8. Product-page recommendations

The current GeFi page is appropriately explicit that the model is a research specification, not runnable or evaluated. Preserve that status until implementation and validation evidence exists.

Recommended additions to the page as evidence becomes available:

- **Scope:** supported asset classes, venues, data frequency and universe.
- **Method:** pair-generation, cointegration test, spread and hedge-ratio convention.
- **Signal semantics:** entry, exit, stop, maximum holding period and no-trade states.
- **Validation:** dates, point-in-time universe, walk-forward design, costs and benchmark.
- **Risk:** borrow, liquidity, concentration, structural-break and execution controls.
- **Governance:** model version, last evaluation date, limitations and audit trail.
- **Availability:** clearly distinguish research specification, backtested, paper-trading and production states.

Do not publish performance charts, accuracy, Sharpe, return, capacity, latency, customer adoption or live-signal claims without reproducible supporting evidence. A backtest must be labelled as simulated and accompanied by its dates and assumptions. Paper-trading results must not be presented as live investment performance.

## 9. Conclusion

The current signal concept—cointegration-tested pairs with a spread z-score and entry/exit bands—is a defensible baseline for research. The institutional challenge is not calculating a z-score; it is proving that the selected relationship is stable, the signal is causal, the two legs can be executed, the portfolio is diversified, costs and borrow are realistic, and performance survives out-of-sample and multiple-testing scrutiny.

GeFi should prioritize an interpretable econometric baseline, rigorous data and execution contracts, portfolio-level risk, and transparent evaluation. Machine learning should be an evidence-tested extension, not a substitute for statistical validity or operational controls. Until the implementation and validation gates are met, the correct product status remains **research specification — not runnable — not evaluated**.

## References

1. Gatev, E., Goetzmann, W. N., & Rouwenhorst, K. G. (2006). “Pairs Trading: Performance of a Relative-Value Arbitrage Rule.” *The Review of Financial Studies*, 19(3), 797–827. [https://doi.org/10.1093/rfs/hhj020](https://doi.org/10.1093/rfs/hhj020)
2. Krauss, C. (2016). “Statistical Arbitrage Pairs Trading Strategies: Review and Outlook.” *Journal of Economic Surveys*, 31(2), 513–545. [https://doi.org/10.1111/joes.12153](https://doi.org/10.1111/joes.12153)
3. Rad, H., Low, R. K. Y., & Faff, R. (2016). “The Profitability of Pairs Trading Strategies: Distance, Cointegration and Copula Methods.” *Quantitative Finance*, 16(10), 1541–1558. [https://doi.org/10.1080/14697688.2016.1164337](https://doi.org/10.1080/14697688.2016.1164337)
4. Engle, R. F., & Granger, C. W. J. (1987). “Co-Integration and Error Correction: Representation, Estimation, and Testing.” *Econometrica*, 55(2), 251–276. [https://doi.org/10.2307/1913236](https://doi.org/10.2307/1913236)
5. Johansen, S. (1988). “Statistical Analysis of Cointegration Vectors.” *Journal of Economic Dynamics and Control*, 12(2–3), 231–254. [https://doi.org/10.1016/0165-1889(88)90041-3](https://doi.org/10.1016/0165-1889(88)90041-3)
6. Xu, J., & Yang, P. (2024). “Pairs Trading with Costly Short-Selling.” *Journal of Economic Dynamics and Control*, 104941. [https://doi.org/10.1016/j.jedc.2024.104941](https://doi.org/10.1016/j.jedc.2024.104941)
7. Grande, M., & Borondo, J. (2025). “Embedding Pairs Trading in Market Networks: A Network Science Approach to Portfolio Construction.” *Humanities and Social Sciences Communications*, 12, 1477. [https://doi.org/10.1057/s41599-025-05661-7](https://doi.org/10.1057/s41599-025-05661-7)
8. Bailey, D. H., & López de Prado, M. (2014). “The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting and Non-Normality.” *The Journal of Portfolio Management*, 40(5), 94–107. [https://doi.org/10.3905/jpm.2014.40.5.094](https://doi.org/10.3905/jpm.2014.40.5.094)
9. Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2014). “The Probability of Backtest Overfitting.” [https://doi.org/10.2139/ssrn.2326253](https://doi.org/10.2139/ssrn.2326253)
10. Kolapwar, P. G., Kulkarni, U. V., & Waghmare, J. M. (2026). “A Regime-Aware Hybrid Pairs Trading System with Sentiment-Driven Intelligence.” SSRN working paper 6450750, posted 21 March 2026. This is a preprint; do not treat it as independently replicated or as proof of deployable profitability. [https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6450750](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6450750)
11. “Reinforcement Learning for Regime-Aware Pairs Trading.” Delft University of Technology repository. Treat simulation and sample-specific out-of-sample results as exploratory rather than proof of generalizable live performance. [Repository record](https://repository.tudelft.nl/record/uuid:4f4f2e2e-ca16-4fd1-91a6-b17a9580ed73)

## Source and claim discipline

- Academic results are attributed to their original studies and should be read within their sample, market, frequency and cost assumptions.
- Proposed architecture, roadmap, controls and acceptance gates are GeFi recommendations, not claims that the product already implements them.
- The research does not constitute investment, legal or tax advice.
- No historical or simulated performance has been calculated for GeFi's model in this document.
