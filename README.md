# Naam's "Insanely Cheap" Solar Forecast, Five Years On

A scorecard comparing [Ramez Naam's May 2020 solar cost projections](https://rameznaam.com/2020/05/14/solars-future-is-insanely-cheap-2020/) against actual solar cost data through 2025.

**Live page:** https://hausfath.github.io/naam-solar-scorecard/

In 2020, Naam projected unsubsidized solar electricity costs to 2050 using a 30% learning rate and 16% compound annual growth of the solar industry, split across four location tiers (ultra-low, low, medium, and high cost). This page digitizes those curves and overlays actual 2020–2025 prices: record auction awards in the Gulf and Chile, Indian tariffs, IRENA and BloombergNEF benchmark LCOEs, Lazard's US estimates, and European auction results.

## Headline findings

- **The big call held.** Global average utility solar LCOE fell from 5.7¢ to 4.3¢/kWh over 2020–2024 (IRENA) — almost exactly the slope Naam's curves implied — and solar now undercuts operating costs of existing fossil plants across the sunny world.
- **The smooth curves broke.** Costs troughed in 2021 (Saudi Arabia's 1.04¢/kWh record, still unbroken), spiked through 2022–23 on polysilicon, freight, and interest rates, and recovered by 2024–25 without revisiting the lows.
- **Both model inputs were wrong, in offsetting directions.** Deployment grew ~25–31%/yr (vs. his 16% assumption) while the measured learning rate came in ~26% (vs. his 30%). Faster scaling roughly compensated for slower learning.
- **The structural miss:** solar cost is no longer mostly hardware. Modules fell to ~$0.09/W, but financing, land, interconnection, tariffs, and curtailment now set the price — the same panels yield 1.3¢/kWh power under Gulf sovereign financing and ~7¢/kWh in the US.

## Repository contents

| File | Description |
|---|---|
| `index.html` | The interactive scorecard (self-contained; no external dependencies) |
| `METHODOLOGY.md` | Data sources, digitization approach, currency conversions, and caveats |

Compiled July 2026. Analysis and page assembled with Claude Code; data compiled from the primary and secondary sources listed in `METHODOLOGY.md`.
