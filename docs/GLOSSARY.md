# AgriWork glossary

Generated from `web/src/data/glossary.json` (registry version 1.1.5) by `tools/glossary/export_registry.py`. Do not edit by hand: edit the registry and re-run the exporter. The same registry drives the website glossary, the figure key-term lists and the contextual definitions.

88 terms in 7 categories; 15 abbreviations.

## Abbreviations

| Abbreviation | Meaning |
|---|---|
| BEA | Bureau of Economic Analysis |
| DOL | U.S. Department of Labor |
| ERS | Economic Research Service |
| FIPS | Federal Information Processing Standards |
| FY | Fiscal year |
| GDP | Gross domestic product |
| H-2A | H-2A temporary agricultural worker program |
| IQR | Interquartile range |
| NASS | National Agricultural Statistics Service |
| NAWS | National Agricultural Workers Survey |
| OFLC | Office of Foreign Labor Certification |
| TFP | Total factor productivity |
| USDA | U.S. Department of Agriculture |
| ZCTA | ZIP Code Tabulation Area |
| pp | Percentage point |

## Agriculture and production

### Aggregate production inputs

All land, labor, capital and materials used in farm production, combined by USDA ERS into one quantity index.

ERS weights each input by its share of total production cost. Labor, capital (equipment, buildings, land, inventories) and intermediate inputs (feed, seed, fertilizer, pesticides, energy, purchased services) are all included.

**Unit:** Index

**Keep in mind:** "Nearly unchanged" aggregate inputs can hide offsetting changes: some inputs rose while others fell.

**Source:** USDA ERS, Agricultural Productivity in the United States (methods) (<https://www.ers.usda.gov/data-products/agricultural-productivity-in-the-united-states/methods>)

**Figures:** 1

### Agricultural output

The total quantity of crops, livestock and farm-related goods and services produced by U.S. farms, measured by USDA ERS as an index.

ERS output is gross output leaving the farm (not value added). Individual products are combined into one quantity index using revenue shares as weights, so the index measures volume, not dollars.

**Unit:** Index (ERS publishes 2015 = 1; AgriWork rebases to 2002 = 100)

**Keep in mind:** An index of quantity, not sales or income.

**Source:** USDA ERS, Agricultural Productivity in the United States (methods) (<https://www.ers.usda.gov/data-products/agricultural-productivity-in-the-united-states/methods>)

**Figures:** 1

### Capital input

The services of durable assets used in farming: equipment, buildings, land and inventories.

**Unit:** Index

**Keep in mind:** AgriWork shows only the durable equipment component.

**Source:** USDA ERS, Agricultural Productivity in the United States (methods) (<https://www.ers.usda.gov/data-products/agricultural-productivity-in-the-united-states/methods>)

**Figures:** 1

### Durable equipment input

ERS's measure of the services provided by tractors, combines and other farm machinery, as an index.

ERS treats capital input as a flow of services from the stock of each asset. Stocks are estimated by perpetual inventory and weighted by implicit rental prices.

**Unit:** Index

**Keep in mind:** A service-flow index: not a count of machines, not machinery value and not machinery spending.

**Source:** USDA ERS, Agricultural Productivity in the United States (methods) (<https://www.ers.usda.gov/data-products/agricultural-productivity-in-the-united-states/methods>)

**Figures:** 1

### Farm (Census definition)

Any place from which $1,000 or more of agricultural products were produced and sold, or normally would have been sold, during the Census year.

**Unit:** Count of operations

**Keep in mind:** The low threshold means many very small operations count as farms.

**Source:** USDA NASS, 2022 Census of Agriculture, Vol. 1 Introduction (Farm definition) (<https://www.nass.usda.gov/Publications/AgCensus/2022/Full_Report/Volume_1,_Chapter_1_US/>)

**Figures:** 1, 4

### Mixed (no dominant group)

A county where no single commodity group reached half of 2022 agricultural sales.

**Source:** AgriWork classification

**Figures:** 3

### Production system (county)

A county's agricultural specialization: the commodity group that made up at least half of its 2022 agricultural sales, or "mixed" if none did.

Groups: grain and oilseed; specialty crops (fruit, tree nuts, berries, vegetables, nursery, greenhouse); cotton, tobacco and hay; cattle; dairy, poultry and hogs. Where withheld (D) sales make the outcome uncertain, the county is "undetermined".

**Formula:** Group sales ÷ county sales ≥ 50% (lower and upper bounds computed around withheld values)

**Unit:** Category

**Keep in mind:** Describes the county, not individual farms. Results were checked at 40% and 60% thresholds.

**Source:** AgriWork classification of USDA NASS 2022 Census Web Maps sales-composition data (<https://www.nass.usda.gov/publications/agcensus/2022/online-resources/ag-census-web-maps/overview>)

**Figures:** 2, 3

### Specialty crops

Fruit, tree nuts, berries, vegetables, melons, potatoes, and nursery and greenhouse products.

**Source:** USDA NASS 2022 Census Web Maps commodity groups (<https://www.nass.usda.gov/publications/agcensus/2022/online-resources/ag-census-web-maps/overview>)

**Figures:** 3

### Total factor productivity (TFP)

How much output is produced per unit of all inputs combined. When output grows faster than aggregate inputs, TFP rises.

ERS defines TFP growth as the growth of aggregate output minus the growth of all inputs taken together, using Törnqvist index methods.

**Formula:** TFP index = output index ÷ aggregate input index

**Unit:** Index

**Keep in mind:** Not labor productivity. It does not say which input or technology caused the growth.

**Source:** USDA ERS, Agricultural Productivity in the United States (methods) (<https://www.ers.usda.gov/data-products/agricultural-productivity-in-the-united-states/methods>)

**Figures:** 1

## Workforce

### Contract labor

Workers supplied to a farm by a labor contractor or crew leader, paid through the contractor rather than as the farm's own employees.

**Keep in mind:** Contract-labor spending is in the Figure 3 labor share, but contract workers are not in Census hired-worker counts.

**Source:** USDA NASS, 2022 Census of Agriculture, Appendix B (<https://www.nass.usda.gov/Publications/AgCensus/2022/Full_Report/Volume_1,_Chapter_1_US/>)

**Figures:** 3

### H-2A certification density

FY2026 H-2A certified positions per 1,000 acres of land in farms (2022 Census) in a county.

**Formula:** 1,000 × FY2026 certified positions ÷ acres of land in farms

**Unit:** Positions per 1,000 acres

**Keep in mind:** Positions are approved jobs, not workers, and the numerator (FY2026) and denominator (2022) come from different years. Mapped only for counties with at least 20,000 acres and 50 farms.

**Source:** AgriWork, from DOL OFLC H-2A disclosure data and the 2022 Census (<https://www.dol.gov/agencies/eta/foreign-labor/performance>)

**Figures:** 2

### H-2A certification intensity index

FY2026 H-2A certified positions per 100 hired-worker reports in the 2022 Census of Agriculture.

A scale measure that compares the size of recent H-2A certification activity with the size of a county's reported hired workforce. It can exceed 100 because the two counts come from different years and populations: certified positions are not workers, and the Census count excludes contract labor.

**Formula:** FY2026 certified positions ÷ 2022 hired-worker reports × 100

**Unit:** Positions per 100 reports

**Keep in mind:** Not a foreign-worker share, a replacement rate, a dependency rate, a visa count or a count of unique workers.

**Source:** AgriWork, from DOL OFLC and USDA NASS

**Figures:** 2

### H-2A certified positions

The number of jobs approved on H-2A labor certifications (TOTAL_WORKERS_H2A_CERTIFIED) in a fiscal year.

**Unit:** Positions

**Keep in mind:** Not visas issued, not workers who arrived and not unique people. One worker can fill several certified jobs, and some jobs are never filled.

**Source:** U.S. DOL OFLC, H-2A Disclosure Data FY2026 (<https://www.dol.gov/agencies/eta/foreign-labor/performance>)

**Figures:** 2

### H-2A temporary agricultural program (H-2A)

A U.S. program that lets employers hire foreign workers for temporary or seasonal farm jobs after the Department of Labor certifies that qualified U.S. workers are not available and wages will not be undercut.

**Source:** U.S. Department of Labor, Office of Foreign Labor Certification (<https://www.dol.gov/agencies/eta/foreign-labor/programs/h-2a>)

**Figures:** 2

### Hired labor input (ERS)

USDA ERS's quality-adjusted index of the quantity of hired farm labor used in production.

ERS builds it from hours worked and hourly compensation for hired workers, cross-classified by sex, age, education and employment class, so that higher-paid (higher marginal product) hours receive more weight. It is therefore not a simple count of hours.

**Unit:** Index

**Keep in mind:** Not unadjusted hours and not a worker count. It cannot be divided into Census worker reports.

**Source:** USDA ERS, Agricultural Productivity in the United States (methods) (<https://www.ers.usda.gov/data-products/agricultural-productivity-in-the-united-states/methods>)

**Figures:** 1

### Hired-worker reports

The number of hired farm workers reported by each farm in the Census of Agriculture, including paid family members and excluding contract laborers.

Each farm reports its own workers, so a person hired by two farms is reported twice. Counts are farm reports, not unique people and not jobs.

**Unit:** Count of reports

**Keep in mind:** Not people, jobs or hours. Workers supplied by labor contractors are not included.

**Source:** USDA NASS, 2022 Census of Agriculture, Appendix B (Hired farm labor) (<https://www.nass.usda.gov/Publications/AgCensus/2022/Full_Report/Volume_1,_Chapter_1_US/>)

**Figures:** 1, 2, 4

### Longer-duration hired-worker reports

Hired workers whom a farm reported as working 150 days or more on that farm during the year.

**Unit:** Count of reports

**Keep in mind:** 150 days is the Census reporting cut-off. It does not mean the person worked all year, held a permanent job or was a single individual.

**Source:** USDA NASS, Census of Agriculture (LABOR, HIRED, GE 150 DAYS) (<https://www.nass.usda.gov/AgCensus/>)

**Figures:** 1, 2

### Longer-duration share

The percentage of a county's hired-worker reports that are longer-duration (150 days or more).

**Formula:** Longer-duration reports ÷ (longer-duration + short-duration reports) × 100

**Unit:** Percent

**Keep in mind:** A share can rise even when the number of longer-duration reports falls, if short-duration reports fall faster.

**Source:** AgriWork, from USDA NASS Census of Agriculture

**Figures:** 2

### Migrant farmworker (NAWS)

In the NAWS, a crop worker classified as migrant: one who held farm jobs more than 75 miles apart ("follow the crop") or travelled more than 75 miles between a home base and farm work ("shuttle").

**Keep in mind:** Covers hired crop workers only; excludes livestock workers and H-2A visa holders.

**Source:** U.S. DOL, NAWS Public Access Data codebook (MIGRANT, MIGTYPE) (<https://www.dol.gov/agencies/eta/national-agricultural-workers-survey>)

**Figures:** 1

### Short-duration hired-worker reports

Hired workers whom a farm reported as working fewer than 150 days on that farm during the year.

**Unit:** Count of reports

**Keep in mind:** Describes time on one reporting farm, not a type of worker; a person may work short spells on several farms.

**Source:** USDA NASS, Census of Agriculture (LABOR, HIRED, LT 150 DAYS) (<https://www.nass.usda.gov/AgCensus/>)

**Figures:** 1, 2

### Workforce density

Census hired-worker reports per 1,000 acres of land in farms in a county.

**Formula:** 1,000 × hired-worker reports ÷ acres of land in farms

**Unit:** Reports per 1,000 acres

**Keep in mind:** Favors counties with intensive crops on little land; mapped only for counties with at least 20,000 acres and 50 farms.

**Source:** AgriWork, from USDA NASS, 2022 Census of Agriculture, Appendix B (<https://www.nass.usda.gov/Publications/AgCensus/2022/Full_Report/Volume_1,_Chapter_1_US/>)

**Figures:** 2

## Technology

### Farm internet access

The percentage of farms reporting internet access in the NASS Technology Use survey.

**Unit:** Percent of farms

**Keep in mind:** Connectivity, not precision-agriculture adoption.

**Source:** USDA NASS, Technology Use (Farm Computer Usage and Ownership) (<https://esmis.nal.usda.gov/concern/publications/h128nd689>)

**Figures:** 3

### Machinery and equipment value

The Census estimate of the market value of all machinery and equipment on the farm.

**Unit:** Dollars

**Keep in mind:** An asset value, not spending on machinery and not a count of machines.

**Source:** USDA NASS, Census of Agriculture (MACHINERY TOTALS - ASSET VALUE) (<https://www.nass.usda.gov/AgCensus/>)

**Figures:** 3

### Precision agriculture

Farming practices that use technology to improve productivity or efficiency by connecting the practice to a digital environment.

Examples listed by NASS include GPS guidance, GPS yield monitoring and soil mapping, variable-rate input application, drones, electronic tagging, precision feeding and robotic milking. First collected in the 2022 Census.

**Keep in mind:** Covers both crop and livestock practices (for example GPS guidance, electronic tagging, precision feeding, robotic milking). One indicator of technology use, not a comprehensive measure of all agricultural automation, mechanization or modernization. Available only for 2022.

**Source:** USDA NASS, 2022 Census of Agriculture, Appendix B (Use of precision agriculture practices) (<https://www.nass.usda.gov/Publications/AgCensus/2022/Full_Report/Volume_1,_Chapter_1_US/>)

**Figures:** 3, 4

### Precision-agriculture adoption rate

The percentage of farms that reported using precision-agriculture practices.

**Formula:** Farms reporting precision agriculture ÷ all farms × 100

**Unit:** Percent of farms

**Keep in mind:** A county's rate counts farms, not acres or output. A median of county rates is not the share of all farms in a group.

**Source:** AgriWork, from USDA NASS 2022 Census

**Figures:** 3, 4

### Tractors of 100 horsepower or more

Tractors rated at 100 or more power-take-off (PTO) horsepower, counted in the Census machinery inventory. PTO horsepower is the power a tractor delivers to implements through its power-take-off shaft.

**Unit:** Count

**Keep in mind:** Shows the composition of the tractor inventory, not how tractors are used, and is not a measure of precision agriculture.

**Source:** USDA NASS, Census of Agriculture (TRACTORS, GE 100 PTO HP) (<https://www.nass.usda.gov/AgCensus/>)

**Figures:** 3

## Agricultural economics

### Aggregate net loss

A negative total net cash farm income for a group of farms: their combined expenses exceeded their combined receipts.

**Keep in mind:** Does not mean every farm in the group lost money.

**Figures:** 4

### Agricultural sales (market value of products sold)

The gross market value, before taxes and expenses, of all agricultural products sold or removed from the farm in the year.

**Keep in mind:** Excludes Federal farm program payments and farm-related income. Not profit.

**Source:** USDA NASS, 2022 Census of Agriculture, Appendix B (<https://www.nass.usda.gov/Publications/AgCensus/2022/Full_Report/Volume_1,_Chapter_1_US/>)

**Figures:** 4

### Agricultural value added (gross and net)

The farm sector's own contribution to the economy: the value of what farms produce minus the goods and services they buy from other sectors. Net value added also subtracts capital consumption.

**Formula:** GVA = value of production − intermediate expenses − contract labor + net government transactions; NVA = GVA − capital consumption

**Unit:** Billions of 2022 dollars

**Keep in mind:** Measures the farm sector's direct contribution only; not sales, not the food and agriculture supply chain, and not a share of GDP.

**Source:** USDA ERS, Farm Income and Wealth Statistics (<https://www.ers.usda.gov/data-products/farm-income-and-wealth-statistics>)

**Figures:** 4

### Cash income margin

Net cash income divided by gross cash income: how much of each dollar of cash income remains after cash expenses. For the farm sector (Figure 4) and for counties (Figure 3). Three-year averages are the mean of the three annual margins.

**Formula:** Net cash income ÷ gross cash income

**Unit:** Percent

**Keep in mind:** Labor expense enters the margin directly, so with other quantities held fixed a higher labor expense lowers it; the county association with the labor share therefore has a mechanical component and is not, by itself, evidence about the effect of labor spending. A ratio of cash flows, not economic profit.

**Source:** AgriWork, from USDA ERS, Farm Income and Wealth Statistics (sector) and the 2022 Census of Agriculture (counties) (<https://www.ers.usda.gov/data-products/farm-income-and-wealth-statistics>)

**Figures:** 3, 4

### Cash income margin before labor expense

The cash income margin with hired and contract labor expense added back to net cash income. It shows whether the labor–margin association depends on labor expense being subtracted inside the margin.

**Formula:** (Net cash farm income + hired and contract labor expense) ÷ gross cash farm income

**Unit:** Percent

**Keep in mind:** An accounting comparison, not an estimate for farms operating without labor costs.

**Source:** AgriWork, from the 2022 Census of Agriculture (<https://www.nass.usda.gov/AgCensus/>)

**Figures:** 3

### Cash production expenses

Cash spent on farm production in a year: feed, livestock purchases, seed, fertilizer, fuel, labor, rent, interest and other items.

**Unit:** Billions of 2022 dollars

**Keep in mind:** Excludes depreciation and the value of inventory changes.

**Source:** USDA ERS, Farm Income and Wealth Statistics (<https://www.ers.usda.gov/data-products/farm-income-and-wealth-statistics>)

**Figures:** 4

### Economic class

A grouping of farms by the sum of the market value of agricultural products sold and Federal farm program payments, in the Census year.

This is the formal Census definition. "$1 million or more" therefore means farms whose agricultural sales plus Federal farm program payments reached $1,000,000. Classes are mutually exclusive ranges in current (nominal) dollars, for example $500,000 to $999,999 and $1,000,000 or more; compact chart labels such as "$500k–1M" stand for these exact ranges.

**Formula:** Market value of products sold + Federal farm program payments

**Unit:** Dollar class

**Keep in mind:** Economic size, not acreage. Nominal thresholds mean classes are not comparable across Census years.

**Source:** USDA NASS, 2022 Census of Agriculture, Appendix B (Economic class of farms) (<https://www.nass.usda.gov/Publications/AgCensus/2022/Full_Report/Volume_1,_Chapter_1_US/>)

**Figures:** 4

### Economic concentration

The degree to which a large part of a total, such as sales or income, is held by a small part of the population.

**Keep in mind:** AgriWork measures concentration in 2022 only, not how it changed.

**Figures:** 4

### Federal farm program payments

Payments received by farms from federal agricultural programs.

**Source:** USDA NASS, 2022 Census of Agriculture, Appendix B (<https://www.nass.usda.gov/Publications/AgCensus/2022/Full_Report/Volume_1,_Chapter_1_US/>)

**Figures:** 4

### GDP price index (GDP)

The Bureau of Economic Analysis chain-type price index for gross domestic product, published by ERS with its farm income data. AgriWork rebases it to 2022 = 100 to express dollar values in 2022 terms.

**Keep in mind:** An economy-wide index, not a farm-specific price index.

**Source:** BEA, via USDA ERS Farm Income and Wealth Statistics (<https://www.ers.usda.gov/data-products/farm-income-and-wealth-statistics>)

**Figures:** 3, 4

### Gross cash farm income

The farm sector's cash receipts from crops and livestock, plus direct government payments and other farm-related income, in a year.

**Formula:** Crop receipts + livestock receipts + government payments + farm-related income

**Unit:** Billions of 2022 dollars

**Keep in mind:** Revenue before expenses. It is not net income (net cash farm income subtracts cash expenses) and not economic profit.

**Source:** USDA ERS, Farm Income and Wealth Statistics (<https://www.ers.usda.gov/data-products/farm-income-and-wealth-statistics>)

**Figures:** 4

### Labor-expenditure share

Hired plus contract labor expenses as a percentage of total operating expenses, for all farms in a county.

**Formula:** (Hired labor expense + contract labor expense) ÷ operating expenses × 100

**Unit:** Percent

**Keep in mind:** A share of spending, not the amount spent. A county with a low share can still spend a lot on labor.

**Source:** AgriWork, from USDA NASS 2022 Census

**Figures:** 3

### National contribution share

One economic class's portion of a national total, such as its share of all farms or all sales.

**Formula:** Class total ÷ national total × 100

**Unit:** Percent

**Keep in mind:** When some classes are negative, positive shares can sum to more than 100% of net income.

**Source:** AgriWork

**Figures:** 4

### Net cash farm income (of the operation)

Total sales plus government payments and other farm-related income, minus total farm expenses. Depreciation is not subtracted.

**Formula:** Sales + government payments + farm-related income − farm expenses

**Unit:** Dollars (nominal)

**Keep in mind:** Not gross revenue and not a full measure of economic profit (no depreciation or unpaid family labor cost).

**Source:** USDA NASS, 2022 Census of Agriculture, Appendix B (<https://www.nass.usda.gov/Publications/AgCensus/2022/Full_Report/Volume_1,_Chapter_1_US/>)

**Figures:** 4

### Net farm income

The farm sector's income after all production expenses, including depreciation, and after counting the value of inventory changes and noncash income.

**Formula:** Gross farm income − total production expenses

**Unit:** Billions of 2022 dollars

**Keep in mind:** A sector total; it says nothing about how income is spread across farms.

**Source:** USDA ERS, Farm Income and Wealth Statistics (<https://www.ers.usda.gov/data-products/farm-income-and-wealth-statistics>)

**Figures:** 4

### Nominal dollars

Dollar amounts as recorded in the year they occurred, without adjusting for inflation.

**Figures:** 4

### Operating expenses

Farm production expenses reported in the Census, such as feed, fertilizer, chemicals, fuel, labor and rent.

**Unit:** Dollars (nominal)

**Source:** USDA NASS, Census of Agriculture (Quick Stats: EXPENSE TOTALS, OPERATING) (<https://www.nass.usda.gov/AgCensus/>)

**Figures:** 3

### Real (inflation-adjusted) dollars

Dollar amounts adjusted for general price changes so that different years can be compared. AgriWork expresses real values in constant 2022 dollars using the GDP price index.

**Formula:** Real value(year) = nominal value(year) × index(2022) ÷ index(year)

**Source:** AgriWork, using the BEA GDP price index published by ERS

**Figures:** 1, 3, 4

### Receipts per unit of output

Real cash receipts divided by the ERS output quantity index for the same commodity group: roughly how much revenue each unit of output brought in.

**Formula:** (Receipts_t ÷ Receipts_2002) ÷ (Output_t ÷ Output_2002) × 100

**Unit:** Index

**Keep in mind:** An implicit unit value, not a price index; it also moves when the commodity mix changes.

**Source:** AgriWork, from USDA ERS farm income and productivity accounts (<https://www.ers.usda.gov/data-products/farm-income-and-wealth-statistics>)

**Figures:** 4

### Within-class rate

A percentage calculated inside one economic class, such as the share of that class's farms using precision agriculture.

**Formula:** Farms in the class with the practice ÷ all farms in the class × 100

**Unit:** Percent

**Keep in mind:** Rates do not add up to 100% across classes.

**Source:** AgriWork

**Figures:** 4

## Statistics and measurement

### Below-precision value (Z)

A Census value that is less than half of the unit shown. It is small but not necessarily zero, so AgriWork does not use it as a zero or as a denominator.

**Source:** USDA NASS, 2022 Census of Agriculture, Introduction (symbols) (<https://www.nass.usda.gov/Publications/AgCensus/2022/Full_Report/Volume_1,_Chapter_1_US/>)

**Figures:** 2

### Bootstrap interval

A range for a statistic found by recomputing it on many resamples of the data drawn with replacement; the middle 95% of the resampled values forms a 95% percentile interval.

**Unit:** Same as the statistic

**Keep in mind:** Describes sampling variability among these counties, not error in the Census figures or a causal effect.

**Source:** AgriWork (1,000 resamples, seed 20261202)

**Figures:** 3

### Census (complete count)

An attempt to collect data from every member of a population. The Census of Agriculture covers every U.S. farm every five years.

**Keep in mind:** Even a census has non-response; NASS adjusts for it.

**Figures:** 1, 2, 3, 4

### Correlation and causation

Two measures can move together without one causing the other; both may reflect a third factor such as crop mix, farm size or region.

**Keep in mind:** This analysis describes associations. It does not establish causal relationships, and the absence of causal evidence is not evidence that no effect exists.

**Figures:** 2, 3, 4

### Ecological interpretation

Interpreting patterns among aggregates (counties, production systems or economic classes) as descriptions of those aggregates. This is valid; the ecological fallacy is the error of assuming that a group-level pattern holds for the individual farms or workers within the groups.

**Keep in mind:** A county association between, say, labor share and margin does not show that farms with higher labor shares have lower margins.

**Figures:** 2, 3

### Index (2002 = 100)

A way to compare series with different units by expressing each year's value relative to the same series in a reference year.

100 means no change from 2002. 127 means about 27% above the 2002 value; 54 means about 46% below it. An index value is not dollars, farms, machines or workers.

**Formula:** Index = observation value ÷ reference-year value × 100

**Unit:** Index points

**Keep in mind:** Shows relative change only. Two series at the same index value can have very different absolute sizes.

**Source:** AgriWork

**Figures:** 1

### Insufficient denominator

A county ratio that AgriWork does not map or plot because its denominator is below the rule for that measure: 25 hired-worker reports in 2002 and 2022 (share change), 25 in 2022 (certification intensity), 25 longer-duration reports in 2002 (count change), 20,000 acres and 50 farms (density), 50 farms (Figure 3).

The thresholds flag ratios that can swing widely when a few reports or farms change. The underlying counts may still be published by NASS, so an insufficient denominator is not missing data.

**Keep in mind:** A ratio below the threshold is not necessarily wrong or statistically invalid; it is excluded to avoid emphasizing unstable values.

**Figures:** 2, 3

### Interquartile range (IQR)

The spread of the middle half of a distribution. The interquartile interval runs from the first quartile (Q1, 25th percentile) to the third quartile (Q3, 75th percentile); the interquartile range is its width, Q3 − Q1.

In Figure 3, the horizontal arm of each cross spans the interquartile interval of the labor share, and the vertical arm spans the interquartile interval of the currently selected vertical measure (precision adoption, cash income margin or margin before labor expense) for the counties in that production system.

**Formula:** IQR = Q3 − Q1

**Keep in mind:** Describes the spread of observed values. It is not a confidence interval or a prediction band.

**Figures:** 3

### Median

The middle value of a set of ordered observations, or the average of the two middle values when the number of observations is even.

It is the 50th percentile. At least half of the observations are at or below it and at least half are at or above it; with tied values, the numbers strictly above and below need not be equal. AgriWork reports medians of county values, and each median is calculated separately, so two medians (for example labor share and precision rate) need not belong to the same county.

**Keep in mind:** A median of county percentages is not the same as the percentage of all farms in those counties (see pooled rate), and it does not describe a particular county or farm.

**Figures:** 2, 3

### Minimum denominator threshold

A rule that leaves a county's ratio unmapped when its denominator is too small to be stable. Each measure has its own rule: 25 hired-worker reports in both 2002 and 2022 for the share change; 25 longer-duration reports in 2002 for the count change; 25 hired-worker reports in 2022 for the certification intensity index; 20,000 acres of land in farms and 50 farms for both densities; 50 farms in Figure 3.

**Unit:** Count

**Keep in mind:** Measures do not share the same eligible counties: for example, 2,918 counties are comparable for the share change but 2,738 meet the count-change rule.

**Source:** AgriWork

**Figures:** 2, 3

### Monotonic association

A relationship where one measure tends to keep rising (or keep falling) as the other rises, not necessarily in a straight line.

**Figures:** 3

### Numerator and denominator

The top and bottom of a ratio. In "longer-duration reports ÷ all reports", the numerator is longer-duration reports and the denominator is all reports.

**Keep in mind:** A ratio can rise because its numerator rose or because its denominator fell.

**Figures:** 2, 3, 4

### Percentage change

The relative change in a value between two dates.

Example: a share that moves from 30% to 45% has risen by 50% in relative terms (15 ÷ 30), but by 15 percentage points.

**Formula:** (new value − old value) ÷ old value × 100

**Unit:** Percent

**Figures:** 1, 2

### Percentage point (pp)

The simple difference between two percentages, written pp. From 30% to 45% is +15 percentage points, which is a 50% relative increase. Figure 2 uses it for share change, and Figure 4 for changes in the cash income margin (for example 27.9% to 30.8% is +2.9 pp).

**Formula:** new percentage − old percentage

**Unit:** pp

**Figures:** 2, 4

### Pooled (farm-weighted) rate

A rate calculated from farm totals across all units in a group, for example all precision-using farms in grain and oilseed counties ÷ all farms in those counties.

**Keep in mind:** Differs from the median of county-level rates because counties with more farms carry more weight.

**Figures:** 3

### Quartile

The cut points at the 25th, 50th and 75th percentiles of a set of ordered observations: the first quartile (Q1), the median (Q2) and the third quartile (Q3).

Roughly a quarter of observations lie below Q1 and roughly three quarters below Q3. With tied or discrete values the four groups need not be exactly equal in size. AgriWork uses the standard linear-interpolation definition (pandas default).

**Keep in mind:** Quartiles describe observed values; they are not estimates of uncertainty.

**Figures:** 3

### Reference year

The year whose value is set to 100 in an index. AgriWork uses 2002, the first Census year in the study period.

**Figures:** 1

### Sample survey and survey weights

A survey interviews a sample; weights scale each respondent so that estimates represent the whole population.

AgriWork's NAWS estimates use the composite weight PWTYCRD, as DOL instructs, pooled over two fiscal years.

**Keep in mind:** Design-based standard errors (balanced repeated replication) were not computed because the replicate weights are not in the public files used.

**Figures:** 1

### Small multiples

A set of small charts of the same kind, one per group or measure, arranged for side-by-side comparison. Panels share scales where the measures match; when units differ (as in Figure 4) each panel has its own stated vertical scale.

**Keep in mind:** Compare positions across panels only where the scales are the same; where scales differ, compare shapes and timing.

**Figures:** 1, 3, 4

### Spearman's rank correlation (ρ)

A number from −1 to +1 describing how consistently two measures move together in rank order.

Negative values mean that counties ranking higher on one measure tend to rank lower on the other; positive values mean they tend to rank higher on both; values near 0 mean little consistent (monotonic) association.

**Formula:** Pearson correlation of the ranks of the two variables

**Unit:** −1 to +1

**Keep in mind:** An association, not a cause, and a county-level association, not a farm-level one. A value near zero does not rule out a non-monotonic relationship.

**Figures:** 2, 3

### Three-year average comparison

Comparing the average of 2002–2004 with the average of 2020–2022, instead of the single years 2002 and 2022, so that one unusual year has less influence. Levels change in percent; the margin changes in percentage points.

**Formula:** Change (%) = 100 × (mean(2020–22) ÷ mean(2002–04) − 1); for the margin, change (pp) = 100 × (mean margin 2020–22 − mean margin 2002–04)

**Unit:** Percent or percentage points

**Keep in mind:** Reduces but does not remove sensitivity to the chosen years; 2020–22 includes pandemic assistance and record 2022 receipts.

**Source:** AgriWork

**Figures:** 4

### Withheld value (D)

A Census value NASS withholds to avoid disclosing data for individual farms. AgriWork treats it as missing, never as zero.

**Source:** USDA NASS, 2022 Census of Agriculture, Introduction (symbols) (<https://www.nass.usda.gov/Publications/AgCensus/2022/Full_Report/Volume_1,_Chapter_1_US/>)

**Figures:** 2, 3

## Geography and maps

### Albers equal-area projection

A map projection that keeps areas in correct proportion. Alaska and Hawaii are moved and rescaled as insets.

**Figures:** 2

### Census region

One of four U.S. Census Bureau regions: Northeast, Midwest, South and West.

**Figures:** 2, 3

### Choropleth map

A map that colors each area by a value class.

**Keep in mind:** Large counties draw the eye regardless of how much farming they have. AgriWork maps ratios, not totals, to reduce this effect.

**Figures:** 2

### County (and county equivalent)

The local government unit used for most county-level statistics, including parishes in Louisiana and boroughs in Alaska.

**Keep in mind:** Some independent cities and Alaska areas are not reported separately by NASS.

**Figures:** 2, 3

### Diverging color scale

Two ordered color ramps that extend in opposite directions from a neutral middle class around zero: one hue family for decreases (brown), another for increases (teal). Used in Figure 2 for signed change, both percentage-point change (the longer-duration share) and relative percent change (the number of longer-duration reports).

For percentage-point change in the share, the neutral grey class covers −5 to less than +5 points; brown classes are larger decreases and teal classes are increases of 5 points or more. For percent change in the number of longer-duration reports, the neutral class covers −10% to under +11% (breaks are symmetric as ratios), and the extreme classes are 'more than halved' (below −50%) and 'at least doubled' (+100% or more). Within each family, stronger colors (darker in light mode, lighter in dark mode) mean larger changes.

**Figures:** 2

### FIPS county code (FIPS)

A five-digit identifier for each county: two digits for the state and three for the county (Federal Information Processing Standards).

**Figures:** 2

### Not reported separately

A map area for which NASS publishes no separate county value, for example some Virginia independent cities and Alaska boroughs. It is shown as an outlined blank area, not as zero.

**Figures:** 2

### Sequential color scale

An ordered single-hue color scale in which stronger colors represent larger values (darker in light mode, lighter in dark mode). Used in Figure 2 for densities and the intensity index, on whichever map shows one of those measures.

In Figure 2 the ordered blues run from pale to dark in light mode and from dark to pale in dark mode, so higher values always have the strongest contrast with the map background. Either map a or map b can show a sequential measure, depending on the measures chosen. The legend shows the order in both themes.

**Figures:** 2

### Worksite allocation (H-2A)

The method used to place certified positions on the map: each certification's positions are split across its listed places of employment, and each place is located to a county from its ZIP code.

Positions are divided in proportion to the workers listed at each place of employment (Addendum B). A ZIP code is assigned to the county holding the largest share of its land area in the Census 2020 ZCTA–county relationship file. Certifications without an addendum use the primary worksite county.

**Keep in mind:** County values are estimates and can be fractional.

**Source:** AgriWork method (decision RD-007)

**Figures:** 2

### ZIP code and ZCTA (ZCTA)

ZIP codes are postal delivery areas. ZIP Code Tabulation Areas (ZCTAs) are Census Bureau areas that approximate them and can be matched to counties.

**Keep in mind:** A ZCTA can cross county lines; AgriWork assigns it to the county with the largest share of its land area.

**Figures:** 2

## Organizations and data sources

### Bureau of Economic Analysis (BEA)

The U.S. agency that produces GDP statistics and the GDP price index used to adjust for inflation, including the constant-2022-dollar values in Figure 4 (as published by ERS).

**Source:** U.S. Bureau of Economic Analysis (<https://www.bea.gov/>)

**Figures:** 1, 3, 4

### Census of Agriculture

NASS's census of U.S. farms and ranches, taken every five years (2002, 2007, 2012, 2017 and 2022 in this study), which attempts to cover every farm in the country.

NASS mails report forms to all known and potential farm operations, follows up with nonrespondents, and adjusts the results for nonresponse, undercoverage and misclassification. Published values are therefore estimates of complete coverage, not a perfect enumeration.

**Keep in mind:** Values for small areas can be withheld (D) to protect individual farms.

**Source:** USDA NASS, 2022 Census of Agriculture, Volume 1, Appendix A (statistical methodology) (<https://www.nass.usda.gov/AgCensus/>)

**Figures:** 1, 2, 3, 4

### Economic Research Service (ERS)

The USDA agency that publishes the agricultural productivity accounts (Figure 1) and the farm income and value-added statistics (Figure 4).

**Source:** USDA Economic Research Service (<https://www.ers.usda.gov/>)

**Figures:** 1, 4

### Fiscal year (FY)

The federal budget year. FY2026 runs from 1 October 2025 to 30 September 2026.

**Figures:** 2

### National Agricultural Statistics Service (NASS)

The USDA agency that conducts the Census of Agriculture and agricultural surveys.

**Source:** USDA National Agricultural Statistics Service (<https://www.nass.usda.gov/>)

**Figures:** 1, 2, 3, 4

### National Agricultural Workers Survey (NAWS)

A DOL survey of hired crop farmworkers that collects demographic, employment and migration information.

**Keep in mind:** Excludes livestock workers and H-2A visa holders.

**Source:** DOL National Agricultural Workers Survey (<https://www.dol.gov/agencies/eta/national-agricultural-workers-survey>)

**Figures:** 1

### Office of Foreign Labor Certification (OFLC)

The DOL office that processes H-2A applications and publishes the disclosure data used here.

**Source:** DOL Office of Foreign Labor Certification (<https://www.dol.gov/agencies/eta/foreign-labor>)

**Figures:** 2

### Quick Stats

NASS's public database of Census and survey statistics. AgriWork uses its bulk economics file released 31 October 2026.

**Source:** USDA NASS Quick Stats (<https://quickstats.nass.usda.gov/>)

**Figures:** 1, 2, 3, 4

### U.S. Department of Agriculture (USDA)

The federal department responsible for agriculture, which includes NASS and ERS.

**Source:** U.S. Department of Agriculture (<https://www.usda.gov/>)

**Figures:** 1, 2, 3, 4

### U.S. Department of Labor (DOL)

The federal department that certifies H-2A job orders and conducts the NAWS.

**Source:** U.S. Department of Labor (<https://www.dol.gov/>)

**Figures:** 2
