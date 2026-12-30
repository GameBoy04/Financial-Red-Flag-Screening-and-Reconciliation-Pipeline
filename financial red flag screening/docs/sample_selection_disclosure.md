# Sample selection and data limitations

*Draft for the project documentation. The counts below were confirmed on the rerun with equity added: the same 50 companies pass and the same 12 are excluded.*

## How the sample was built
1. **Universe.** Domestic companies with SIC code 3674 (semiconductors and related devices) that filed a 10-K or 10-Q in the third quarter of 2024, taken from the SEC Financial Statement Data Sets (`sub.txt`): 83 companies. One blank-check shell was removed, leaving 82 candidates. The candidates were put in a fixed random order (seed 42), and the first 62 were used: 50 main companies and 12 backups.
2. **Data.** Annual (10-K) figures from the SEC's XBRL company-facts API, fiscal years 2021 to 2025. The fiscal year is the year of the period end date minus 45 days, because the API's own `fy` field describes the filing and not the period. Restated figures replace earlier ones (latest filing wins).
3. **Selection rule.** A company is kept if it has at least 4 fiscal years of each of: revenue, net income, operating cash flow, total assets and receivables. The first 50 companies, in the fixed order, that meet the rule form the final sample.
4. **Result.** 62 companies screened, **50 selected**, 12 excluded. Every company that met the rule was needed to reach 50, so the sample is all companies that passed and not a random draw from a larger pool.

## Companies excluded
| Ticker | Company | Years of data below the 4-year rule | Pattern |
|---|---|---|---|
| IPWR | Ideal Power Inc. | revenue 0 | No revenue found in the data (cause not investigated) |
| RMBS | Rambus Inc | revenue 0 | No revenue found in the data (cause not investigated) |
| OSIS | Osi Systems Inc | revenue 0 | No revenue found in the data (cause not investigated) |
| NLST | Netlist Inc | revenue 0 | No revenue found in the data (cause not investigated) |
| HYSR | Sunhydrogen, Inc. | revenue 0, receivables 0 | No revenue or receivables found (consistent with a pre-revenue company; not verified) |
| MOBX | Mobix Labs, Inc | revenue 3, receivables 3 | Only 3 years of revenue (possibly a recent listing or merger; not verified) |
| MPAD | Micropac Industries Inc | revenue 3, net income 3, operating cf 3, assets 3, receivables 3 | Only 3 years of every metric (cause not investigated) |
| GCTS | Gct Semiconductor Holding, Inc. | revenue 3, receivables 3 | Only 3 years of revenue (possibly a recent listing or merger; not verified) |
| ATOM | Atomera Inc | receivables 3 | A single metric short of 4 years (cause not investigated) |
| SPWR | Complete Solaria, Inc. | receivables 3 | A single metric short of 4 years (cause not investigated) |
| KLIC | Kulicke & Soffa Industries Inc | receivables 1 | A single metric short of 4 years (cause not investigated) |
| SLAB | Silicon Laboratories Inc. | operating cf 3 | A single metric short of 4 years (cause not investigated) |

## Known limitations
- **Tag coverage was not investigated.** The data for each metric is found by matching standard XBRL tags. For four companies (Ideal Power, Rambus, OSI Systems, Netlist) no revenue was found, and for three others a single metric fell just short. These may be genuine gaps, or the companies may use a tag the script does not list. I chose not to investigate and proceeded. Companies with unusual reporting are the ones a red-flag screen might most want to catch, so the sample may under-represent them. Up to 8 of the 12 exclusions could be affected.
- **Total liabilities are derived for some companies.** Seven selected companies (ADI, AMD, CRUS, INTC, MCHP, VIAV, WOLF) do not report a total liabilities line in all years; 32 of the 249 company-years in the sample are derived. Derived liabilities equal total assets minus equity, using the equity figure including noncontrolling interests where the company reports it (Intel, and Wolfspeed in four years); otherwise parent-company equity. Where both a reported and a derived value could be compared (Viavi 2024-2025, Wolfspeed 2025), they matched. A `liabilities_source` column marks each value as reported or derived.
- **Survivorship.** The universe is companies still filing in mid-2024. Companies that failed or were acquired earlier are not included, so the screen cannot be validated against them without adding them separately.
- **Industry mix.** SIC 3674 includes chip makers, chip-equipment makers, optical and solar companies. They were kept to avoid hand-picking.
- **Gaps within the window.** A company with 4 of 5 years may be missing a middle year, and year-over-year growth is only calculated across consecutive years.
- **Source limits.** The SEC does not guarantee the accuracy of these data sets, and they are not a substitute for the filings themselves.
- **Equity is not a clean number for every company.** In 10 company-years across 7 selected companies (Arteris, Ascent Solar, Credo, Datavault AI, FTC Solar, Shoals, Wolfspeed) equity is negative, so equity-based ratios are undefined or misleading there. In some other company-years (for example AXT and Pixelworks) assets minus liabilities does not equal the equity figure by more than 2% of assets, probably because the equity tag excludes noncontrolling interests or redeemable preferred stock; this was not investigated. Leverage is therefore measured as liabilities divided by assets, which does not depend on equity.
- **Inventory** is not available for Arteris, which reports none; its inventory flag is left empty.
