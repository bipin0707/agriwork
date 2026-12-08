# AgriWork indicator dictionary

Generated from `web/src/data/indicators.json` by `tools/glossary/export_registry.py`. The glossary explains words; this dictionary explains the research measurements. Field-level technical definitions are in `metadata/data_dictionary/`.

## Historical index (2002 = 100) (Figure 1)

| Field | Value |
|---|---|
| Plain-language meaning | How large a national series is compared with its own 2002 value. |
| Origin | AgriWork-derived from source series |
| Formula | value(year) ÷ value(2002) × 100 |
| Numerator | Series value in the year |
| Denominator | Same series in 2002 |
| Unit | Index points |
| Reference year | 2002 |
| Observation period | ERS 1997–2023 annual (shown 2002–2022); Census 2002, 2007, 2012, 2017, 2022 |
| Geographic level | United States |
| Reporting population | ERS: U.S. farm sector. Census: all farms |
| Source | USDA ERS Table 1; USDA NASS Census |
| Inclusion threshold | None |
| Missing-data treatment | None missing nationally |
| Interpretation limits | Relative change only. ERS indices are themselves source-produced quantity indices (2015 = 1); AgriWork only rebases them. |

## Percentage change, 2002–2022 (Figure 1)

| Field | Value |
|---|---|
| Plain-language meaning | How much a national series rose or fell over the study period. |
| Origin | AgriWork-derived |
| Formula | (value(2022) ÷ value(2002) − 1) × 100 |
| Numerator | 2022 value |
| Denominator | 2002 value |
| Unit | Percent |
| Reference year | 2002 |
| Observation period | 2002–2022 |
| Geographic level | United States |
| Reporting population | As for the index |
| Source | USDA ERS; USDA NASS |
| Inclusion threshold | None |
| Missing-data treatment | None |
| Interpretation limits | Equals index(2022) − 100. Rounded to one decimal. |

## ERS hired labor input (Figure 1)

| Field | Value |
|---|---|
| Plain-language meaning | A quality-adjusted quantity index of hired labor used in farm production. |
| Origin | Source-provided (ERS) |
| Formula | ERS: hours by worker group aggregated with compensation weights (Törnqvist-type) |
| Numerator | — |
| Denominator | — |
| Unit | Index (2015 = 1; rebased to 2002 = 100) |
| Reference year | 2015 (source); 2002 (display) |
| Observation period | 1948–2023 |
| Geographic level | United States |
| Reporting population | Hired farm labor in the U.S. farm sector |
| Source | USDA ERS, Agricultural Productivity in the United States |
| Inclusion threshold | None |
| Missing-data treatment | None |
| Interpretation limits | Not unadjusted hours and not a worker count. Not comparable with Census hired-worker reports. |

## Longer-duration share (Figure 2)

| Field | Value |
|---|---|
| Plain-language meaning | Of the hired workers a county's farms reported, the percentage reported for 150 days or more. |
| Origin | AgriWork-derived |
| Formula | longer-duration reports ÷ (longer-duration + short-duration reports) × 100 |
| Numerator | Reports of workers employed 150+ days |
| Denominator | All hired-worker reports (sum of the two duration classes) |
| Unit | Percent |
| Reference year | — |
| Observation period | 2002 and 2022 |
| Geographic level | County (2017 boundaries) |
| Reporting population | Farms with hired workers |
| Source | USDA NASS Census of Agriculture |
| Inclusion threshold | At least 25 hired-worker reports in both 2002 and 2022 |
| Missing-data treatment | (D) withheld → hatched; fewer than 25 reports (insufficient denominator, counts may be published) → dotted; not reported separately → outlined blank |
| Interpretation limits | A share, not a count. It can rise while longer-duration reports fall. |

## Change in longer-duration share (Figure 2)

| Field | Value |
|---|---|
| Plain-language meaning | How many percentage points the longer-duration share moved between 2002 and 2022. |
| Origin | AgriWork-derived |
| Formula | share(2022) − share(2002) |
| Numerator | — |
| Denominator | — |
| Unit | Percentage points (pp) |
| Reference year | 2002 |
| Observation period | 2002–2022 |
| Geographic level | County |
| Reporting population | As above |
| Source | USDA NASS Census |
| Inclusion threshold | As above |
| Missing-data treatment | As above |
| Interpretation limits | A percentage-point change, not a percentage change. |

## H-2A certification intensity index (Figure 2)

| Field | Value |
|---|---|
| Plain-language meaning | The size of FY2026 H-2A certification activity relative to a county's 2022 reported hired workforce. |
| Origin | AgriWork-derived |
| Formula | FY2026 certified positions allocated to the county ÷ 2022 hired-worker reports × 100 |
| Numerator | Certified positions (DOL), allocated to places of employment |
| Denominator | 2022 Census hired-worker reports |
| Unit | Certified positions per 100 hired-worker reports |
| Reference year | — |
| Observation period | FY2026 ÷ 2022 |
| Geographic level | County |
| Reporting population | Certified H-2A job orders; farms with hired workers |
| Source | DOL OFLC H-2A Disclosure FY2026; USDA NASS 2022 Census |
| Inclusion threshold | At least 25 hired-worker reports in 2022 |
| Missing-data treatment | Zero allocated positions shown as its own class (an allocation estimate, not proof of no H-2A activity); 2022 reports withheld (D) → hatched; fewer than 25 reports → dotted; not reported separately → outlined blank |
| Interpretation limits | Cross-period scale index. Not a foreign-worker share, replacement rate or dependency rate; can exceed 100. |

## Labor-expenditure share (Figure 3)

| Field | Value |
|---|---|
| Plain-language meaning | The portion of a county's farm operating spending that goes to hired and contract labor. |
| Origin | AgriWork-derived |
| Formula | (hired labor expense + contract labor expense) ÷ operating expenses × 100 |
| Numerator | Hired + contract labor expense (a withheld component counts as 0) |
| Denominator | Total operating expenses |
| Unit | Percent |
| Reference year | — |
| Observation period | 2022 |
| Geographic level | County |
| Reporting population | All farms in the county |
| Source | USDA NASS 2022 Census |
| Inclusion threshold | At least 50 farms |
| Missing-data treatment | Counties with withheld totals excluded |
| Interpretation limits | A share of spending, not absolute spending; not a farm-level measure. |

## Precision-agriculture adoption rate (county) (Figure 3)

| Field | Value |
|---|---|
| Plain-language meaning | The percentage of a county's farms that report using precision-agriculture practices. |
| Origin | AgriWork-derived |
| Formula | farms reporting precision agriculture ÷ all farms × 100 |
| Numerator | Farms reporting the practice |
| Denominator | All farms |
| Unit | Percent of farms |
| Reference year | — |
| Observation period | 2022 (first year collected) |
| Geographic level | County |
| Reporting population | All farms |
| Source | USDA NASS 2022 Census |
| Inclusion threshold | At least 50 farms |
| Missing-data treatment | Withheld counts excluded |
| Interpretation limits | Figure 3 summaries are medians of county rates, not pooled rates; pooled rates are reported separately in the text and data. |

## Production-system median and interquartile interval (Figure 3)

| Field | Value |
|---|---|
| Plain-language meaning | The median of the county values in each production system, and the first-to-third-quartile interval around it, calculated separately for each measurement. |
| Origin | AgriWork-derived |
| Formula | median (Q2), first quartile (Q1) and third quartile (Q3) of county values; IQR = Q3 − Q1 |
| Numerator | — |
| Denominator | — |
| Unit | Percent |
| Reference year | — |
| Observation period | 2022 |
| Geographic level | Counties within a system |
| Reporting population | Classified counties with ≥ 50 farms |
| Source | AgriWork |
| Inclusion threshold | As above |
| Missing-data treatment | As above |
| Interpretation limits | Descriptive, not a confidence interval or fitted model. The two medians are calculated separately, so their intersection need not be an actual county. |

## Spearman's rank correlation (ρ) (Figure 3)

| Field | Value |
|---|---|
| Plain-language meaning | How consistently counties that rank higher on labor share rank lower or higher on precision adoption. |
| Origin | AgriWork-derived |
| Formula | Pearson correlation of ranks |
| Numerator | — |
| Denominator | — |
| Unit | −1 to +1 |
| Reference year | — |
| Observation period | 2022 |
| Geographic level | County |
| Reporting population | Counties in the figure (all, or within one system) |
| Source | AgriWork (scipy.stats.spearmanr) |
| Inclusion threshold | ≥ 20 counties for a within-system value |
| Missing-data treatment | — |
| Interpretation limits | Association only; county-level. |

## Economic-class contribution share (Figure 4)

| Field | Value |
|---|---|
| Plain-language meaning | An economic class's portion of the national total of farms, sales, net cash farm income or hired-worker reports. |
| Origin | AgriWork-derived |
| Formula | class total ÷ national total × 100 |
| Numerator | Class total |
| Denominator | National total (all classes) |
| Unit | Percent |
| Reference year | — |
| Observation period | 2022 |
| Geographic level | United States |
| Reporting population | All farms, grouped by agricultural sales + Federal farm program payments |
| Source | USDA NASS 2022 Census (Quick Stats domain ECONOMIC CLASS) |
| Inclusion threshold | None |
| Missing-data treatment | None |
| Interpretation limits | The income denominator is net of the losses of five classes, so the top class's income share exceeds its share of positive income totals. Shown in the Chapter 4 supporting table (economic class), not as a chart. |

## Within-class precision-agriculture rate (Figure 4)

| Field | Value |
|---|---|
| Plain-language meaning | The percentage of farms inside one economic class that use precision agriculture. |
| Origin | AgriWork-derived |
| Formula | precision farms in the class ÷ farms in the class × 100 |
| Numerator | Precision farms in the class |
| Denominator | Farms in the class |
| Unit | Percent of farms in the class |
| Reference year | — |
| Observation period | 2022 |
| Geographic level | United States |
| Reporting population | As above |
| Source | USDA NASS 2022 Census |
| Inclusion threshold | None |
| Missing-data treatment | None |
| Interpretation limits | Rates do not add to 100% across classes. The class with the highest rate ($500,000 to $999,999) is not the class with the most adopting farms ($1,000,000 or more). Shown in the Chapter 4 supporting table (economic class), not as a chart. |

## Real machinery and equipment value per farm (Figure 3)

| Field | Value |
|---|---|
| Plain-language meaning | The average market value of machinery and equipment per farm, in 2022 dollars. |
| Origin | AgriWork-derived |
| Formula | machinery asset value ÷ farms × GDP price index(2022) ÷ GDP price index(year) |
| Numerator | Machinery and equipment value |
| Denominator | Farms |
| Unit | 2022 dollars per farm |
| Reference year | 2022 price level |
| Observation period | 2002 and 2022 |
| Geographic level | United States |
| Reporting population | All farms |
| Source | USDA NASS Census; BEA GDP price index via ERS |
| Inclusion threshold | None |
| Missing-data treatment | None |
| Interpretation limits | Asset value, not spending or machine counts. |

## Workforce density (Figure 2)

| Field | Value |
|---|---|
| Plain-language meaning | Hired-worker reports per 1,000 acres of land in farms. |
| Origin | AgriWork-derived |
| Formula | 1,000 × reports ÷ acres of land in farms |
| Numerator | Hired-worker reports, 2022 |
| Denominator | Acres of land in farms, 2022 |
| Unit | Reports per 1,000 acres |
| Reference year | — |
| Observation period | 2022 |
| Geographic level | County |
| Reporting population | Counties with published reports and acres |
| Source | USDA NASS Census |
| Inclusion threshold | ≥ 20,000 acres and ≥ 50 farms (2,871 counties mapped) |
| Missing-data treatment | Withheld or below threshold: patterned, not zero |
| Interpretation limits | Favors small, intensive counties; reports are not unique workers. |

## H-2A certification density (Figure 2)

| Field | Value |
|---|---|
| Plain-language meaning | FY2026 H-2A certified positions per 1,000 acres of land in farms. |
| Origin | AgriWork-derived |
| Formula | 1,000 × positions ÷ acres of land in farms |
| Numerator | FY2026 certified positions allocated to the county |
| Denominator | Acres of land in farms, 2022 |
| Unit | Positions per 1,000 acres |
| Reference year | — |
| Observation period | FY2026 ÷ 2022 |
| Geographic level | County |
| Reporting population | Counties with published acres |
| Source | U.S. DOL OFLC; USDA NASS Census |
| Inclusion threshold | ≥ 20,000 acres and ≥ 50 farms |
| Missing-data treatment | Withheld or below threshold: patterned, not zero |
| Interpretation limits | Positions are approved jobs, not workers; numerator and denominator differ in year. |

## Change in longer-duration reports (Figure 2)

| Field | Value |
|---|---|
| Plain-language meaning | Percent change in the number of hired-worker reports for workers employed 150 days or more. |
| Origin | AgriWork-derived |
| Formula | count(2022) ÷ count(2002) − 1 |
| Numerator | Longer-duration reports, 2022 |
| Denominator | Longer-duration reports, 2002 |
| Unit | Percent |
| Reference year | 2002 |
| Observation period | 2002–2022 |
| Geographic level | County |
| Reporting population | Comparable counties |
| Source | USDA NASS Census |
| Inclusion threshold | ≥ 25 longer-duration reports in 2002 (2,738 of 2,918 comparable counties) |
| Missing-data treatment | Withheld or below threshold: patterned, not zero |
| Interpretation limits | A count change, not a share change; the population is smaller than for the share change. |

## County cash income margin (and before labor) (Figure 3)

| Field | Value |
|---|---|
| Plain-language meaning | Net cash farm income as a share of gross cash farm income; the variant adds back hired and contract labor expense. |
| Origin | AgriWork-derived |
| Formula | NCFI ÷ gross cash income; (NCFI + labor expense) ÷ gross cash income |
| Numerator | Net cash farm income (plus labor expense for the variant) |
| Denominator | Sales + government payments + farm-related income |
| Unit | Percent |
| Reference year | — |
| Observation period | 2022 |
| Geographic level | County |
| Reporting population | 2,883 counties with every component published |
| Source | USDA NASS Census |
| Inclusion threshold | ≥ 50 farms |
| Missing-data treatment | Withheld components or a non-positive denominator: not plotted (92 of 2,975 counties) and never set to zero |
| Interpretation limits | Labor expense is inside the margin, so its association with the labor share has a mechanical component; county-level (ecological) values that do not describe individual farms. |

## Farm-sector income, expenses, margin and value added (Figure 4)

| Field | Value |
|---|---|
| Plain-language meaning | Annual U.S. farm-sector accounts in constant 2022 dollars; headline compares 3-year averages. |
| Origin | Source-provided (deflated by AgriWork) |
| Formula | Nominal × GDP index(2022) ÷ index(year); change (%) = 100 × (mean(2020–22) ÷ mean(2002–04) − 1); margin change (pp) = 100 × (mean 2020–22 − mean 2002–04); margin average = mean of annual margins |
| Numerator | — |
| Denominator | — |
| Unit | Billions of 2022 dollars; percent; percentage points |
| Reference year | 2002–04 average |
| Observation period | 2002–2022 |
| Geographic level | United States |
| Reporting population | Farm sector |
| Source | USDA ERS Farm Income and Wealth Statistics |
| Inclusion threshold | — |
| Missing-data treatment | None |
| Interpretation limits | Accounting contributions to annual changes are not causes; 2020–22 includes pandemic assistance and record 2022 receipts. |
