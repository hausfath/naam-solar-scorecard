# Methodology

This document describes how the predicted and actual values on the scorecard were derived, and the caveats that apply when comparing them.

## 1. The prediction being tested

Ramez Naam, ["Solar's Future is Insanely Cheap (2020)"](https://rameznaam.com/2020/05/14/solars-future-is-insanely-cheap-2020/), May 14, 2020. The tested figure is his "Future Solar Costs by Year" chart: unsubsidized solar cost by year of operation, 2020–2050, assuming a **30% learning rate** (cost decline per doubling of cumulative deployment) and **16% compound annual growth** of the solar industry, in four tiers:

| Tier | 2020 start (read off chart) | Implied 2025 | Naam's regional anchors (from post text) |
|---|---|---|---|
| Ultra-low cost | ≈2.5¢/kWh | ≈1.9¢ | Sunniest regions with low capital/labor/land costs (Gulf-type markets) |
| Low cost | ≈3.3¢/kWh | ≈2.5¢ | Sunny developing markets (India, China) |
| Medium cost | ≈5.0¢/kWh | ≈3.6¢ | "California (typical of the green line)" |
| High cost | ≈8–9¢/kWh | ≈5.8¢ | Northern Europe ("4–5 US cents" at maturity) |

**Digitization:** Naam did not publish the underlying numbers, so tier values were read manually off the chart image. Predicted intermediate years are exponential interpolations between the digitized 2020 and 2025/2030 values. Treat predicted values as approximate to ±0.1¢/kWh. The post does not state a dollar-year basis; curves are treated as nominal.

## 2. Actual data, by panel

All values are expressed in nominal US cents per kWh as reported at the time (no inflation adjustment — see caveats).

### Ultra-low cost: record auction awards
As-bid tariffs from utility-scale tenders: Al Kharsaah, Qatar (1.567¢, Jan 2020); Al Dhafra, UAE (1.35¢, 2020); Al Shuaibah/Sudair, Saudi Arabia (1.04¢, Apr 2021 — still the world record); Chile national auction (1.332¢, Aug 2021); Saad, Saudi Arabia (1.483¢, Oct 2021); DEWA Phase 6, Dubai (1.6215¢, 2023); Al Sadawi, Saudi Arabia (1.29¢, 2024); Al Ajban (1.41¢) and Khazna (1.46¢), UAE (2024). Sources: pv magazine, PV Tech, MEED, Masdar/DEWA releases.

### Low cost: India (and IRENA country LCOEs)
SECI/state auction tariffs converted at award-date exchange rates: ₹2.36/kWh ≈ 3.1¢ (Jun 2020), ₹2.00/kWh ≈ 2.7¢ (Nov 2020 record, unbroken), ₹2.48/kWh ≈ 2.96¢ (2024), ₹2.15/kWh ≈ 2.57¢ (RUMSL, Dec 2024). Rupee depreciation (₹74→₹86/$) means INR-denominated comparisons over time overstate cost declines in USD terms. IRENA 2024 country-average LCOEs: China 3.3¢, India 3.8¢.

### Medium cost: benchmarks
- **IRENA** global weighted-average utility PV LCOE, *Renewable Power Generation Costs* editions: 5.7¢ (2020), 5.0¢ (2021), 4.9¢ (2022), 4.4¢ (2023), 4.3¢ (2024, +0.6% — first uptick).
- **BloombergNEF** global fixed-axis benchmark: $48/MWh (1H 2021), $45 (1H 2022), $41 (2H 2023), $36 (2024), $39 (2025 — an "anomalous" +6% attributed to cost of capital, curtailment, and price cannibalization). Sourced via BNEF releases and PV Tech / pv magazine coverage.
- **Lazard** US unsubsidized utility-scale midpoints: ~$40/MWh (v14, 2020), ~$36 (v15, 2021), ~$60 (v16, 2023), $61 (2024), $58 (June 2025; range $38–78, or $20–45/MWh with the PTC).

### High cost: Europe and Japan
- **Germany:** Bundesnetzagentur ground-mount tender averages, converted at annual-average EUR/USD: ~5.0–5.3 €c (5.7–6.0¢) in 2020, peak 7.03 €c (7.6¢) April 2023, easing to 4.66–4.84 €c (5.3–5.5¢) in 2025.
- **UK:** CfD strike prices AR4–AR7, expressed on a 2024-money basis and converted at ~$1.28/£: AR4 ≈8.2¢, AR5 ≈8.4¢, AR6 ≈9.3¢, AR7 ≈8.3¢. Note CfD strike prices are quoted in 2012 prices in official documents; the 2024-money conversion follows published analyses.
- **Japan:** METI FIP auction results, at ~¥150/$: ~¥9.5/kWh ≈ 6.3¢ (2023), 21st auction average ¥8.08/kWh ≈ 5.4¢ (2024).

### Model-input checks
- **Deployment:** ~760 GW cumulative (2020, IEA-PVPS) → ~2.2 TW (2024) → ~2.9–3 TW (2025, SolarPower Europe; ~664 GW added in 2025). Implied CAGR ~25–31%/yr depending on source family (IRENA's capacity series runs ~380 GW lower than IEA-PVPS at end-2024 due to methodology differences); either is far above Naam's 16% input. That is ~1.5–2 doublings over 2020–2025 versus ~1.07 doublings under 16% growth.
- **Learning rate:** ITRPV 16th/17th editions estimate 25.6–26% per doubling (module price basis, through 2024/2025) versus Naam's 30% assumption.
- **Hardware:** module spot prices ~$0.18–0.20/W (2020) → peak ~$0.27/W (2022) → ~$0.09–0.10/W (2024–25); IRENA global utility-scale installed cost $883/kW (2020) → $691/kW (2024).

## 3. Caveats

1. **These series are not like-for-like.** Auction awards are as-bid PPA tariffs (Gulf IPPs benefit from sovereign-backed financing, ~free land, and grid connections borne by the offtaker); IRENA/BNEF figures are modeled LCOEs; Lazard is unsubsidized US LCOE; LBNL PPA prices include the ITC. Each actual series is compared against the tier whose definition it best matches, but level offsets between series are partly definitional.
2. **Nominal, not real.** Neither Naam's chart nor most of the actual series are inflation-adjusted to a common dollar-year. 2020–2025 saw ~20% cumulative US CPI inflation, so a flat nominal price is a ~17% real decline — flattering to the prediction if adjusted (the artifact deliberately presents nominal values, matching how the sources report and how Naam's chart is usually read).
3. **Digitization error** on the predicted curves of roughly ±0.1¢/kWh, and the high-cost tier's 2020 starting value is off-chart (extrapolated ≈9¢).
4. **Exchange-rate choices** (annual averages for EUR, GBP, JPY, INR) move European/Asian values by a few percent.
5. **Record bids vs. delivered projects.** Some ultra-low awards were later renegotiated or delayed; record bids are the standard basis for this comparison (and were the basis for Naam's own low-end anchors), but they are not average realized prices.
6. **Chile's 2022–24 price spike** reflects grid congestion/curtailment risk premiums specific to its saturated solar zones, not global hardware costs.

## 4. Data collection

Data was compiled in July 2026 via parallel web research agents (Claude Sonnet, orchestrated by Claude Fable) covering: IRENA cost reports (2020–2024 editions), BNEF LCOE updates (1H2021–2026), Lazard LCOE v14–LCOE+ 2025, LBNL *Utility-Scale Solar* (2025 edition), Gulf/India/Chile/Brazil auction coverage (pv magazine, PV Tech, Mercom, MEED), Bundesnetzagentur and UK CfD results, METI auctions, IEA-PVPS Snapshots, SolarPower Europe *Global Market Outlook 2025*, ITRPV learning-curve editions, and InfoLink/Bernreuter module and polysilicon price series. Every plotted point is listed with its source note in the page's expandable data table.
