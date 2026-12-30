# Red-flag definitions, thresholds and ranking

*Plain-language guide for the project documentation. A flag means "worth a closer look", not "something is wrong".*

The unit of analysis is a **company-year**: 50 semiconductor-related companies (SIC 3674), fiscal 2021 to 2025, 249 company-years. Every flag is calculated from annual (10-K) figures taken from the SEC's XBRL data.

The screen asks two different kinds of question. The first three flags ask **whether the reported numbers look reliable**. The fourth asks **whether the company looks financially stretched**.

## The four scored flags

| Flag | The question it asks | Rule | Flagged |
|---|---|---|---|
| **Earnings quality** | Does reported profit show up as cash? | If the company made a profit: operating cash flow ÷ net income below **0.5**. If it made a loss: (net income − operating cash flow) ÷ total assets above **0.05**, meaning cash flow was worse than the accounting loss | 21 of 249 company-years |
| **Receivables** | Are customers paying, or is the company booking sales it has not collected? | Receivables growth minus revenue growth above **0.3** (30 percentage points) | 26 of 174 |
| **Inventory** | Is unsold stock piling up faster than sales? | Inventory growth minus revenue growth above **0.3** | 38 of 176 |
| **Distress** | Is the company heavily indebted and burning cash? | Total liabilities above **70% of total assets** *and* operating cash flow **negative** | 21 of 249 (9 companies) |

Each company-year gets a **score from 0 to 4**: the number of flags it triggers. Result: 162 company-years score 0, 70 score 1, 16 score 2, none score 3, and 1 scores 4 (SkyWater, fiscal 2025). 9 of the 50 companies are never flagged.

**Why some company-years cannot be tested.** Growth needs a prior year, so fiscal 2021 has no receivables or inventory test. A growth test is also skipped when the prior-year base is too small to be meaningful (prior-year revenue under $10 million, or the prior-year receivables or inventory balance under $1 million), because tiny denominators produce absurd percentages. Arteris reports no inventory at all. Each company's number of tests is shown in the `tests` column.

## Why the distress flag exists, and a disclosure about how it was chosen
The first version of the screen had only the three reliability flags, with liabilities ÷ assets shown as context but not scored. Wolfspeed, which filed for Chapter 11 protection on 30 June 2025, scored 0 in its last fiscal year because its books passed all three reliability tests, even though its liabilities were larger than its assets and it was burning about $712 million of cash a year. The distress flag was added to cover the "can the company survive its debt?" question the screen was meant to address.

**The rule was designed after seeing this one case**, so it is unsurprising that it catches Wolfspeed (flagged in fiscal 2023, 2024 and 2025; liabilities for 2023 and 2024 are derived as assets minus equity, 2025 is reported). The 0.7 threshold is the same one used for the "High" leverage label. Requiring negative cash flow as well stops the flag from firing on companies that carry a lot of debt but generate cash. The rule has not been tested on other cases.

Liabilities ÷ assets is still shown for every company-year with a "High (above 0.7)" label as context.

## Ranking
Companies are ranked by **flag rate** = flags triggered ÷ tests that could be run, so companies with fewer testable years are not penalised. Ties share a rank, and many companies tie because the sample is small. Within a tie, the list is ordered by total flags and then by the fiscal 2025 score.

**Read the top of the ranking with the `tests` column beside it.** Three companies (Ascent Solar, SemiLEDs, Datavault AI) have only 10 tests each, because their revenue is too small for the growth tests to run. Their flag rates rest on few tests and are driven mostly by the distress flag, which tends to repeat year after year (SemiLEDs in four of five years). The distress flag also selects small companies: the nine companies with a distress flag had a median fiscal 2025 revenue of about $71 million, against about $967 million for the rest. The ranking is therefore tilted toward small, thinly capitalised companies.

## How the thresholds were chosen
The cut-offs were set by looking at the distribution of each ratio across the sample, so that each rule flags roughly 8-22% of testable company-years. They were **not** fitted to known failures, apart from the distress rule described above.

**Sensitivity check.** The ranking was recalculated with a tighter set (cash conversion below 0.3, accruals above 0.10, growth gaps above 0.5, liabilities above 80% of assets) and a looser set (0.7, 0.04, 0.2, 60%). The rank order is similar in both (rank correlation 0.86 and 0.87), and 7 and 9 of the top ten are shared with the tighter and looser sets. Seven companies stay in the top ten under all three sets: **Arteris, Ascent Solar, Credo, Datavault AI, FTC Solar, Shoals and SkyWater**. Treat positions inside the top 10-15 as approximate.

## What the flags are not
- A flag is not evidence of manipulation or of imminent failure. Profit can differ from cash for legitimate one-off reasons (tax items, fair-value changes, customer prepayments), inventory can build ahead of expected demand, and a heavily indebted company can be funded for years. For example, SkyWater's fiscal 2025 scores all four flags (net income about $119 million, operating cash flow about −$29 million); the reasons were not investigated.
- Nearly half of the company-years are loss-making, so the earnings-quality flag often relies on the accruals rule.
- The sample is small (50 companies), so a single unusual year can move a company a long way.
- The sample consists of companies still filing in mid-2024, so it cannot show whether the screen would have caught companies that failed earlier.
- The screen has not been validated against known failures or enforcement cases. Wolfspeed shaped the distress rule, so it cannot also serve as a test of it.
