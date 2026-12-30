# Financial Red-Flag Screening and Reconciliation Pipeline

**Which semiconductor companies' financial statements deserve a closer look?**

A Python pipeline that downloads annual financial data for 50 semiconductor-related US companies from the SEC's free XBRL API, reconciles it into a clean company-year table, screens it with four red-flag tests, and ranks the companies in a Tableau dashboard.

> **Educational project, not investment advice.** A flag means "worth a closer look", not "something is wrong". The screen has **not been validated** against known failures, and its output should not be treated as ground truth. See [Limitations](#limitations).

## Dashboard
<img width="1709" height="942" alt="Dashboard Filtered" src="https://github.com/user-attachments/assets/3cb65a4f-7a1c-4cbf-81ec-0af9b6062be8" />
<img width="1709" height="946" alt="Dashboard Unfiltered" src="https://github.com/user-attachments/assets/25790cd6-6520-4f70-af42-9eaca9019409" />


## Headline results
- **50 companies**, fiscal 2021-2025, **249 company-years**.
- **87 of 249** company-years trigger at least one flag; **41 of 50** companies are flagged at least once (9 never).
- The ranking is **tilted toward small, thinly capitalised companies**, so rank should be read next to the number of tests run (for example "4 of 10").
- Seven companies stay in the top ten under tighter and looser thresholds: Arteris, Ascent Solar, Credo, Datavault AI, FTC Solar, Shoals and SkyWater.

## How it works
1. **Universe.** Domestic companies with SIC code 3674 (semiconductors and related devices) that filed a 10-K or 10-Q in the third quarter of 2024, taken from the SEC Financial Statement Data Sets (downloadable bulk files, used only for this one step): 83 companies, minus one blank-check shell, leaves 82 candidates. They were put in a fixed random order (seed 42) and the first 62 were used: 50 main companies and 12 backups. The lists are in [`data/`](data/); the universe step was done as a one-off analysis and is not scripted in this repository.
2. **Download.** Annual (10-K) figures from the SEC company-facts API (`data.sec.gov`). XBRL is the tagged format companies use when they file their financial statements, and the API serves that data as JSON, so each line item is requested by its XBRL tag. Seven line items are used: revenue, net income, operating cash flow, total assets, total liabilities, receivables and inventory (plus equity, used only to fill missing liabilities).
3. **Reconcile.** SEC data contains several conflicting versions of the same number, so the pipeline resolves them:
   - **Restatements:** for each company, item and fiscal year, the most recently filed value wins.
   - **Alternative tags:** companies label the same item with different XBRL tags, so each item has a priority list of tags.
   - **Fiscal years** are assigned from the period end date (year of end date minus 45 days), because the API's own `fy` field describes the filing and not the period.
   - **Missing liabilities** (7 companies, 32 company-years) are derived as total assets minus equity and labelled as derived.

   "Reconciliation" is used here in this data-engineering sense. It does **not** mean matching two independent records, and the pipeline does not verify the numbers against another source.
4. **Select.** The first 50 companies (in the fixed order) with at least 4 fiscal years of each of revenue, net income, operating cash flow, assets and receivables. 62 screened, 50 selected, 12 excluded; every exclusion and its reason is logged ([`results/sample_exclusions.csv`](results/sample_exclusions.csv)).
5. **Flag, score and rank.** Four flags per company-year (below), a score from 0 to 4, and a company **flag rate** = flags triggered ÷ tests that could be run.
6. **Dashboard.** The watchlist files feed a Tableau workbook.

## The four flags
| Flag | The question | Rule | Flagged |
|---|---|---|---|
| **Earnings quality** | Does reported profit show up as cash? | Profitable: operating cash flow ÷ net income < 0.5. Loss-making: (net income − operating cash flow) ÷ assets > 0.05 | 21 of 249 |
| **Receivables** | Are customers paying? | Receivables growth minus revenue growth > 0.3 | 26 of 174 |
| **Inventory** | Is stock piling up faster than sales? | Inventory growth minus revenue growth > 0.3 | 38 of 176 |
| **Distress** | Heavily indebted and burning cash? | Liabilities > 70% of assets **and** operating cash flow negative | 21 of 249 |

Growth is only measured across consecutive fiscal years and only when the prior-year base is meaningful (prior revenue at least $10 million, prior balance at least $1 million). Full definitions, thresholds and the sensitivity check are in [`docs/flag_definitions.md`](docs/flag_definitions.md).

## Results
Top of the ranking (rank by flag rate; ties share a rank):

| Rank | Company | Flags / tests |
|---|---|---|
| 1 (tie) | Ascent Solar, SemiLEDs | 4 / 10 each |
| 3 (tie) | SkyWater, Shoals | 7 / 18 each |
| 5 | Datavault AI | 3 / 10 |
| 6 | Arteris | 4 / 14 |
| 7 (tie) | Credo, FTC Solar, Wolfspeed | 5 / 18 each |

The full ranking is in [`results/watchlist_companies.csv`](results/watchlist_companies.csv), and each flagged year comes with a plain-English reason in [`results/watchlist_company_year.csv`](results/watchlist_company_year.csv).

**Sensitivity.** Re-running the ranking with tighter and looser thresholds gives similar orderings (rank correlation 0.86 and 0.87), but the exact top ten changes: 7 and 9 of 10 names are shared with the original. Positions within the top 10-15 should be treated as approximate.

## Dashboard
A Tableau workbook with three linked views: a ranked bar chart (flag rate, labelled "flags of tests"), a company-by-year heatmap of scores, and a detail table that fills in when you click a company. A "Minimum tests" slider hides thinly tested companies.

- Workbook: [`dashboard/Financial_Red_Flag_Screening.twbx`](dashboard/Financial_Red_Flag_Screening.twbx) (open with Tableau Desktop or Tableau Public)
- Screenshots: [unfiltered](dashboard/Dashboard_Unfiltered.png), [filtered to one company](dashboard/Dashboard_Filtered.png)

## Limitations
- **Not validated.** The screen has not been tested against companies with known accounting problems or failures, so there is no evidence yet of how accurately it flags real problems. Flags are prompts for review, not findings.
- **The distress rule was designed after seeing one case.** Wolfspeed (Chapter 11 filed 30 June 2025) scored zero on the first three flags, which led to the fourth. Wolfspeed therefore cannot also serve as a test of that rule.
- **Survivors only.** The universe is companies still filing in mid-2024. Companies that failed earlier are absent.
- **Tag coverage was not investigated.** For four exclusions (Ideal Power, Rambus, OSI Systems, Netlist) no revenue was found, and three more fell just short on a single metric. These may be genuine gaps, or tags the pipeline does not list. Companies with unusual reporting are those a screen might most want to catch. Details: [`docs/sample_selection_disclosure.md`](docs/sample_selection_disclosure.md).
- **Small sample and ties.** 50 companies, and several groups of up to nine companies share the same rank. The distress flag selects small companies (median fiscal 2025 revenue about $71 million for the nine flagged, against about $967 million for the rest), and three companies have only 10 tests each.
- **Equity is not clean.** Ten company-years across seven companies have negative equity, so no equity-based ratios are used. Leverage is liabilities ÷ assets.
- **Mixed industries.** SIC 3674 includes chip makers, chip-equipment makers, optical and solar companies.
- **Techpoint** has only four years (no fiscal 2025). Some companies have a missing year, so growth cannot always be calculated.
- **Data changes.** The SEC data can change as companies restate or file new reports, so a later run may differ from the results in this repository. Data pulled: *(22/12/2026)*.

## Repository structure
```
financial-red-flag-screening/
├── README.md
├── requirements.txt
├── src/
│   └── Financial Red Flag Screening V2.ipynb             # download, reconcile, select, flag, rank
├── data/
│   ├── sic3674_candidates_ordered.csv # 82 candidates in the fixed random order
│   └── sic3674_50_with_tickers.csv    # the 62-company working list (50 main + 12 backups)
├── results/
│   ├── watchlist_companies.csv        # one row per company: rank, flags, tests
│   ├── watchlist_company_year.csv     # one row per company-year: score, reasons, ratios
│   ├── sic3674_company_year.csv       # the reconciled company-year table (the sample)
│   ├── sample_exclusions.csv          # every excluded company and why
│   └── coverage_by_company.csv        # years of data per metric for all 62
├── docs/
│   ├── flag_definitions.md
│   └── sample_selection_disclosure.md
└── dashboard/
    ├── Financial_Red_Flag_Screening.twbx
    ├── Dashboard_Unfiltered.png
    └── Dashboard_Filtered.png
```

## Data 
- **Source:** U.S. Securities and Exchange Commission. All financial figures come from the company-facts API (`data.sec.gov`), which serves XBRL data. The Financial Statement Data Sets (bulk files) were used only to build the list of companies. The SEC does not guarantee the accuracy of these data, and they are not a substitute for the filings themselves. Check the SEC's terms before reusing the data.

## Author
*Aymaan Khuraishi* · *aymaan.khuraishi@gmail.com*
