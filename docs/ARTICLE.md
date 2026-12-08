---
title: "The Changing Landscape of American Agriculture: Historical Transformation and Contemporary Differences in Agricultural Labor, Technology, Productivity and Farm Economics"
author: Bipin Thapa
course: DSA 5200 Data Visualization (CRN 11956), University of Central Missouri
date: December 2026
---

# The Changing Landscape of American Agriculture: Historical Transformation and Contemporary Differences in Agricultural Labor, Technology, Productivity and Farm Economics

*Bipin Thapa · DSA 5200 Data Visualization (CRN 11956), University of Central Missouri · December 2026*

*Companion to the AgriWork website v1.1.6 (December 2026). Data: the source releases listed in §4, including USDA ERS Farm Income and Wealth Statistics as of 3 September 2026.*

## 1. Research questions

**Primary question.** How did U.S. agriculture's structure (output, inputs, farms and hired workforce) and its farm-sector economic performance change between 2002 and 2022, and how do labor use, technology adoption and economic outcomes differ across counties, production systems and farm economic classes?

The historical analysis covers 2002–2022. Production-system and economic-class comparisons are 2022 cross-sections, and the H-2A map is a fiscal year 2026 (FY2026: October 2025 to September 2026) snapshot whose denominator is 2022 Census hired-worker reports. Four supporting questions define the exact scope:

| Question | Evidence | Scope |
|---|---|---|
| **RQ1.** How did output, inputs, farm numbers and hired-worker reports change, and when did major turning points occur? | Figure 1 | National, 2002–2022 |
| **RQ2.** How did hired workforce composition change across counties, and where was FY2026 H-2A certification concentrated relative to hired-worker reports and to farmland? | Figure 2 | County, 2002–2022 and FY2026 |
| **RQ3.** How did labor shares, precision adoption and 2022 cash income margins differ across county production systems? | Figure 3 | County, 2022 |
| **RQ4.** How did real farm-sector income, expenses, margins and value added change from 2002 to 2022, and which receipts, payments and expenses accounted for the largest changes? | Figure 4 | National, 2002–2022 |

The questions state what the evidence answers. Historical economic concentration, the geography of farm income and historical technology adoption by production system were not measured; they remain future research (§10). The 2022 distribution across economic classes appears as a supporting table in Chapter 4.

## 2. Main message

Between 2002 and 2022, U.S. agricultural output rose 27% with nearly unchanged aggregate inputs, fewer farms and far fewer short-duration hired-worker reports, and real net cash farm income rose 62% between the 2002–04 and 2020–22 averages. Beneath these national totals, workforce composition, technology adoption and economic outcomes differed considerably across counties, production systems and farm economic classes.

## 3. Background and significance

Popular accounts of agricultural change often reduce it to one mechanism, such as automation displacing labor, immigration substituting for domestic workers, or consolidation favoring large farms. Each claim implies a measurable pattern. This study examines those patterns descriptively and keeps apart three things that public debate often merges: aggregate productivity, the composition of the hired workforce, and the distribution of economic outcomes. Geography is central throughout. Production systems are spatially concentrated, so national averages can conceal different tendencies in different places. The analysis uses the county as its primary unit wherever official data permit.

## 4. Data

| Dataset (publisher) | Role | Coverage | Source |
|---|---|---|---|
| Census of Agriculture via Quick Stats bulk economics file, release 2026-10-31 (USDA NASS, 2026) | Farms; hired-worker reports by duration; labor and operating expenses; precision-agriculture operations; machinery value; net cash farm income; economic classes | Counties, states, U.S.; Census years 2002–2022 | <https://www.nass.usda.gov/datasets>; <https://www.nass.usda.gov/AgCensus/> |
| 2022 Census of Agriculture, Vol. 1, Introduction and Appendixes A and B (USDA NASS, 2024a) | Definitions: farm, economic class, net cash farm income, hired farm labor, precision agriculture, data symbols | 2022 | <https://www.nass.usda.gov/Publications/AgCensus/2022/Full_Report/Volume_1,_Chapter_1_US/> |
| 2022 Census of Agriculture Web Maps data (USDA NASS, 2024b) | County sales composition used to classify production systems | Counties; 2022 | <https://www.nass.usda.gov/publications/agcensus/2022/online-resources/ag-census-web-maps/overview> |
| Agricultural Productivity in the United States, Table 1 and methods (USDA ERS, 2026a) | Output, input and total factor productivity indices | U.S.; 1948–2023 | <https://www.ers.usda.gov/data-products/agricultural-productivity-in-the-united-states> |
| Farm Income and Wealth Statistics, data as of 3 Sep 2026 (USDA ERS, 2026b) | Farm-sector cash receipts by commodity, government payments, cash and total expenses, net cash and net farm income, value added; BEA chain-type GDP price index used as deflator | U.S.; 1910–2026F | <https://www.ers.usda.gov/data-products/farm-income-and-wealth-statistics> |
| H-2A Disclosure Data and Addendum B, FY2026 Q4 (U.S. DOL, OFLC; U.S. Department of Labor, 2026) | Certified H-2A positions by place of employment | 23,710 certified cases | <https://www.dol.gov/agencies/eta/foreign-labor/performance> |
| National Agricultural Workers Survey public data, FY1989–2022 (U.S. Department of Labor, 2024) | Survey-weighted age and migration of crop workers | 73,909 interviews | <https://www.dol.gov/agencies/eta/national-agricultural-workers-survey/data> |
| Technology Use (Farm Computer Usage and Ownership), 2013–2025 (USDA NASS, 2025) | Farm internet access (context) | U.S.; biennial | <https://esmis.nal.usda.gov/concern/publications/h128nd689> |
| Cartographic boundary files, 2017 vintage, redistributed as us-atlas 3.0.1 (U.S. Census Bureau, 2017; Bostock, n.d.) | County and state geometry | Counties | <https://www.census.gov/geographies/mapping-files/time-series/geo/carto-boundary-file.html>; <https://github.com/topojson/us-atlas> |
| 2020 ZCTA to county relationship file, `tab20_zcta520_county20_natl.txt` (U.S. Census Bureau, n.d.) | ZIP-to-county matching for H-2A places of employment | ZCTAs, counties | <https://www2.census.gov/geo/docs/maps-data/data/rel2020/zcta520/> |

## 5. Measurement definitions verified against source documentation

Two definitions were traced to their official documentation because they change how the results must be described.

- **ERS hired labor input is a quality-adjusted index, not hours.** ERS constructs labor input from hours worked and hourly compensation, cross-classified by sex, age, education and employment class, and aggregates hours with compensation weights. This explicitly adjusts labor input for changes in labor "quality" (USDA ERS, 2026a, methods). The series is therefore a composition-adjusted quantity index of hired labor. It cannot be divided into Census worker counts.
- **Census economic class includes government payments.** The 2022 Census defines economic class as the classification of farms "by the sum of market value of agricultural products sold and Federal farm program payments" (USDA NASS, 2024a, Appendix B). Figure 4 uses this Quick Stats domain (`ECONOMIC CLASS`), not the separate `FARM SALES` domain. The $1 million-or-more class is therefore defined by agricultural sales plus Federal farm program payments. Classes are mutually exclusive ranges in nominal dollars (for example $500,000 to $999,999 and $1,000,000 or more).

Other definitions taken from Appendix B:

- *Market value of agricultural products sold* excludes government payments and farm-related income.
- *Net cash farm income of the operation* is total sales, government payments and other farm-related income minus total farm expenses, without depreciation.
- *Hired farm labor* includes paid family members and excludes contract laborers.
- In the symbols, (D) means withheld to avoid disclosing individual farms and (Z) means less than half of the unit shown.
- The Census attempts to cover every farm; NASS follows up nonrespondents and adjusts for nonresponse, undercoverage and misclassification (Appendix A), so published values are estimates rather than a perfect enumeration.

## 6. Data preparation

**Pipeline.** Source files were treated as immutable and registered with SHA-256 checksums. Source-specific Python and DuckDB pipelines produced typed Parquet tables. Research-specific Gold tables were derived only from these, and every run was logged together with its validation results.

**Source-to-result reconciliation.** Every principal finding was recomputed directly from the original files (the ERS workbook, the 585 MB Quick Stats bulk file, the DOL H-2A workbook, the NAWS CSVs and the NASS Technology Use tables) by a separate project verification script that does not use the Gold code path. All 52 principal numerical checks agreed at their published rounding. This is an internal check with the project's own tooling, not an external review.

**Quick Stats.** The pipeline retained 10,366,194 national, state, county and regional observations. Withheld (D) and below-precision (Z) values were kept as missing and never set to zero. NASS "other (combined) counties" (code 998) were excluded from county analysis because they are not FIPS units.

**Geography.** All 3,078 county units in the 2022 Census of Agriculture matched a 2017 Census Bureau boundary by FIPS code (that vintage keeps Connecticut's legacy counties, which the Census of Agriculture still uses). Jurisdictions that NASS does not report separately, such as some Virginia independent cities, are displayed as "not reported separately".

**H-2A.** Certified positions were allocated to the places of employment listed in Addendum B, in proportion to the workers listed at each place. Places were located by ZIP code using the Census ZCTA–county file (largest land-area share). The primary-worksite allocation gives a similar county ranking (Spearman ρ = 0.89). Of the 435,980 national positions, 435,064.6 are allocated to mapped counties, 887.0 to Puerto Rico municipios and 27.4 to jurisdictions NASS does not report separately; 1.0 could not be located.

**Production systems.** Each county was assigned the commodity group accounting for at least 50% of its 2022 sales: grain and oilseed; specialty crops (vegetables, fruit and nuts, nursery); cotton, tobacco and hay; cattle; or dairy, poultry and hogs. Counties in which no group reached 50% were classified as mixed. Counties in which withheld components could have changed the assignment were classified as undetermined (260 of the analytical sample). Sensitivity analyses at 40% and 60% thresholds leave the system contrasts unchanged.

**Normalization.** Monetary values were expressed in 2022 dollars using the BEA GDP price index. County ratios require at least 25 hired-worker reports (Figure 2: in both 2002 and 2022 for the share change, in 2022 for the H-2A index) or at least 50 farms (Figure 3). Below a threshold a ratio is not mapped, although its counts may be published. A zero H-2A allocation is a genuine zero, not proof that no H-2A activity occurred.

## 7. Analytical methods

The analysis is descriptive and comparative:

- national index series, computed as value ÷ 2002 value × 100;
- county percentage-point changes, distinguished from relative changes in counts;
- medians and first-to-third-quartile intervals of county values by production system, each measurement summarized separately and reported alongside pooled rates calculated from farm totals;
- shares of national totals by economic class;
- Spearman's rank correlation (ρ), a measure of monotonic association that suits skewed and bounded county ratios, with 95% bootstrap percentile intervals (1,000 resamples, seed 20261202) where reported;
- county density: hired-worker reports or FY2026 certified positions per 1,000 acres of land in farms, for counties with at least 20,000 acres and 50 farms; density change is decomposed as (1 + change in reports) ÷ (1 + change in acres) − 1;
- county cash income margin: net cash farm income ÷ gross cash farm income (sales, government payments and farm-related income), with a variant that adds back hired and contract labor expense;
- farm-sector performance in 2022 dollars (BEA chain-type GDP price index), compared on 3-year averages (2002–04 and 2020–22) with single years as context; year-on-year changes in net cash income are split into receipts by commodity group, government payments, farm-related income and expense lines, with other expenses as an explicit residual so the parts sum exactly;
- a hypothetical composition adjustment for precision adoption by economic class, which applies each farm type's national adoption rate to each class's farm-type mix.

Survey estimates from the NAWS use the PWTYCRD weights prescribed by the Department of Labor. Design-based standard errors (balanced repeated replication) were not computed because the replicate weights are not in the public files used. No causal or predictive model was fitted. Descriptive statistics and rank correlations were chosen because the study's aim is exploratory comparison, not causal estimation or prediction. County relationships may be influenced by crop mix, farm size, region and other factors, and they are ecological: they describe counties, not individual farms.

## 8. Visualization design

The publication contains four major figure blocks, each answering one supporting research question. The course allows at most four charts, where a set of small multiples counts as one.

- Figures 1 and 2 are coordinated views: two linked panels (Figure 1) or two linked maps (Figure 2) that share scales, interaction and one question, presented as one figure block each.
- Figures 3 and 4 are small-multiple blocks: six production-system panels (Figure 3) and five coordinated annual panels with stated scales and a shared year selection (Figure 4).

Whether the instructor counts coordinated views as single blocks has not been confirmed; this is the study's reading of the rule. The numerical summaries at the top of the page and in the conclusion are text and tables, not charts. Every figure has an expandable "How to read" guide and expandable evidence questions beneath it; supporting tables are collapsed by default. The interaction rule is the same everywhere: hover to understand, click to explore, expand for evidence.

**Color semantics across figures.** Publication colors (forest-green header, ivory page, charcoal text) are kept separate from analytical colors, which have the same role in every figure: blue for primary evidence, slate for the principal comparison, grey for context, teal for positive and brown for negative change or losses. Figure 2 keeps the specialized scales its tasks require: a diverging brown–teal scale for signed change and a sequential blue scale for ordered intensity. Hue is never the only cue. Line pattern, marker shape, direct labels, textures, outlines, position and data tables carry the same distinctions.

### Figure 1. Historical transformation (coordinated line charts)

- **Question and task:** what changed nationally, 2002–2022; compare relative change across measures with different units.
- **Data and idiom:** each series indexed to its own 2002 value (index, 2002 = 100), in two coordinated panels sharing the time and index scales: (A) annual ERS output, aggregate inputs, durable equipment and quality-adjusted hired labor input; (B) five-yearly Census farms, all hired-worker reports, and longer- and short-duration reports.
- **Marks and channels:** lines for annual ERS series, points for Census years joined by thin connectors that are not data; position for year and index. Identity is redundant: color role, line pattern, marker shape and a direct end label giving the 2002–2022 change. The ERS labor index and the Census report count share no color, pattern or marker; the labor index is drawn heavier than other context series. Axis titles: Year; Index (2002 = 100). A labeled reference line marks 100.
- **Annotation:** hollow rings on three plotted values (hired labor input 2021, equipment 2015, short-duration reports 2017) open short event notes that separate the observation's status from the explanation's (Verified, Plausible, Unresolved) and link to expandable evidence.
- **Interaction:** hover previews a year (dashed guide and tooltip); a click, tap or the arrow keys pin it (solid guide and a persistent readout with a Clear control); selecting an event ring pins its anchor year, so the note and readout always agree. No Census values are interpolated between Census years.

### Figure 2. Workforce and geography (linked choropleth maps)

- **Question and task:** where the workforce changed and where hired labor and H-2A certifications concentrate; compare two county measures.
- **Idiom:** two large linked choropleth maps (Albers equal-area, Alaska and Hawaii insets). Comparison presets set both maps: *Workforce transformation* (the default: longer-duration share change and count change), *Labor concentration* (hired-worker reports and FY2026 H-2A certified positions per 1,000 acres of land in farms, sharing one denominator) and *H-2A and workforce change* (count change and the certification intensity index). Any measure can be chosen for either map; other pairs are labeled Custom, and the headline follows the preset.
- **Channels:** position and color. Signed changes use a diverging brown–teal scale around a neutral class; densities and the index use a single-hue sequential blue scale. Genuine zeros, withheld values (diagonal hatch), small denominators (dots), below-density-threshold counties (horizontal lines) and areas not reported separately each have a distinct texture, so none is mistaken for zero. Legends state that each class includes its lower bound.
- **Eligibility:** each map states its own rule: 25 hired-worker reports in 2002 and 2022 (share change; 2,918 counties), 25 longer-duration reports in 2002 (count change; 2,738), 25 reports in 2022 (intensity index), 20,000 acres and 50 farms (densities).
- **Interaction and integrity:** independent zoom and pan with an optional synchronization beside the maps; a visible "Find a county" search, state focus and example counties in a collapsed list. Hover is a thin dashed outline and selection a thick solid outline on a halo; the selection persists across measure changes, scrolling and resizing, and the details panel explains when the county is not eligible for a measure. The details show numerators, denominators, the density-change identity (in MathML) and within-system percentiles. Large, sparsely farmed counties still draw the eye, which the text notes.

### Figure 3. Production systems (scatterplot small multiples)

- **Question and task:** how labor spending, precision adoption and cash margins differ by what counties produce; compare location, spread and association across six systems.
- **Idiom:** six scatterplot panels, one per production system, each with an x-axis title (labor expenditure as a percentage of operating expenses, 0–60%) and the selected vertical measure: precision adoption, the cash income margin or the margin before labor expense. The headline, subtitle and panel headings (median, quartiles, Spearman's ρ, n) follow the selected measure.
- **Marks and channels:** points in the primary blue; optional grey context of all other counties; a dark median cross whose arms span the first to third quartile (descriptive, not a confidence interval); a + for the all-county medians. Region emphasis uses filled versus hollow points.
- **Integrity:** no observation exceeds the horizontal or precision limits; margins below −60% (36 counties; 14 before labor) are drawn as triangles on the lower edge and counted in each panel, and the 92 counties without a published margin are stated as not plotted.
- **Interaction:** hover shows a county's values; a click or tap keeps it selected (solid ring) across measure and region changes, with a Clear control.

### Figure 4. Integrated economic performance (line-chart small multiples)

- **Question and task:** how the farm sector's real income, expenses, margin and value added changed, 2002–2022, and which accounting lines moved; compare trends and two periods.
- **Idiom:** one coordinated figure of five panels on a shared time axis: a full-width primary panel (net cash farm income and net farm income) above a 2 × 2 grid (gross cash income and cash expenses; cash income margin; gross and net value added; government payments). Each panel has its own stated vertical scale (billions of 2022 dollars, or margin in percent); dollar scales start at zero; there are no dual axes.
- **Marks and channels:** solid blue main series with annual points, dashed slate comparison series, two-line end labels with 2022 values, grey columns for 2002–04 and 2020–22 and black bars for the main series' 3-year averages (margin averages are the mean of the three annual margins). Each panel carries a one-line, data-derived insight.
- **Interaction:** hover shows an immediate tooltip (values, change from the prior year, the margin per $100); a click, tap, arrow keys, an event ring or the year navigator pins a year across all panels. The pinned analysis lists eight values in a fixed grid, a generated sentence naming the largest accounting additions and subtractions, and an expandable table of the ten contributions (including the residual; the corn memo is not added). Hover never replaces the pinned year.
- **Supporting tables:** the averages-versus-single-years comparison and the 2022 economic-class distribution are collapsible tables, not charts.

**Accessibility.** Every palette was checked with a palette validator in light and dark modes (lightness, chroma, color-vision-deficiency separation, contrast), and the rendered figures were inspected under Chrome's emulation of deuteranopia, protanopia, tritanopia and achromatopsia and an image-based simulation of the anomalous trichromacies (Machado et al., 2009, severity 0.6). Automated WCAG 2.1 A/AA checks (axe-core) found no violations in either theme.

## 9. Results and interpretation

**Transformation (Figure 1).** Between 2002 and 2022 agricultural output rose 27.1% while aggregate inputs changed by only 0.1%, so total factor productivity rose by about 27%. Inputs were reshuffled rather than unchanged: durable equipment input rose 39.8%, land input fell 6.4% and total labor input fell 4.2%. Farms fell 10.7% and hired-worker reports 28.1%. Short-duration reports fell 45.8% while longer-duration reports rose 12.3%, so the longer-duration share went from 30.6% to 47.7%. Reports are not tracked individuals, so this describes the mix of reports, not workers moving from short to longer engagements. The quality-adjusted ERS hired labor input rose 4.0% and fluctuated between 2017 and 2022 (125.4 in 2019, 90.7 in 2021) for reasons this analysis does not establish. The two labor measures diverge because they measure different things (§5); they cannot be combined into labor productivity.

**Geography (Figure 2).** The longer-duration share rose in 2,590 of 2,918 comparable counties (88.8%; median county share 29.0% in 2002 and 45.4% in 2022, each median calculated separately). The number of longer-duration reports rose in 1,916 of them (65.7%, about two-thirds); in 768 counties the share rose although longer-duration reports fell, because short-duration reports fell faster (Johnson County, Missouri: longer-duration reports 363 to 301, all reports 963 to 672, share 37.7% to 44.8%). Under the stricter count-change rule the count rose in 1,757 of 2,738 counties (64.2%); the difference comes only from the populations.

H-2A certification is regionally concentrated: the South accounted for 51.5% of FY2026 certified positions, at 37.6 per 100 hired-worker reports in the 2022 Census, against 11.4 in the Midwest and 20.0 nationally (ERS reports about 48,000 positions in FY2005 and 385,000 in FY2024; USDA ERS, 2026c). The median county index is 6.2; it is a cross-period index, not a percentage of workers. Its rank association with the change in short-duration reports is weak (ρ = −0.10, n = 2,728), which neither establishes nor rules out substitution.

Per 1,000 acres of land in farms, hired-worker reports have a median of 2.29 across 2,871 counties that meet the threshold: 11.0 in specialty-crop counties, 1.77 in grain and oilseed counties and 0.71 in cattle counties. FY2026 H-2A positions per 1,000 acres follow the same order (1.65, 0.11 and 0.02), and the two densities are associated across counties (ρ = 0.55). Specialty-crop counties hold 38.1% of positions; about 44% of positions are filed by labor contractors, whose crops are not observed directly.

**Production systems (Figure 3).** Grain and oilseed counties (n = 769) had the lowest median labor-expenditure share (6.0%) and the highest median precision adoption (23.4%; pooled rate from farm totals 23.7%). Specialty-crop counties (n = 246) had the highest labor share (29.9%) and 4.4% adoption (pooled 5.9%). Cattle counties and dairy, poultry and hog counties also had low labor shares (7.9% and 6.2%) but low adoption (5.4% and 5.3%). Each median is a separate summary, so a pair of medians need not describe an actual county, and a low labor share is not equivalent to high technology use. The Census definition of precision agriculture includes livestock practices such as electronic tagging, precision feeding and robotic milking; these data do not show why livestock counties report less.

Across all 2,975 classified and undetermined counties, the rank correlation between labor-expenditure share and precision adoption is ρ = −0.39; within systems it ranges from −0.46 (cattle) to +0.24 (dairy, poultry and hogs), and centering each county on its system's medians weakens it from −0.38 to −0.24, so part of the association reflects differences between systems. Adoption is more strongly associated with machinery value per farm (ρ = 0.85) and sales per farm (ρ = 0.69). Precision agriculture was first collected in 2022; historical modernization measures are not interchangeable with it: machinery and equipment asset value per farm, in real 2022 dollars, rose 64%, from $100,328 in 2002 to $164,202 in 2022; between 2002 and 2022, the share of tractors rated at 100 power-take-off (PTO) horsepower or more increased from 24.2% to 33.1% of the tractor inventory; and farm internet access (a separate NASS survey) rose from 67% in 2013 to 85% in 2025.

Median county cash income margins were 31.6% in dairy, poultry and hog counties, 30.0% in grain and oilseed, 14.8% in specialty-crop and 11.5% in cattle counties; median net cash farm income per farm ranged from $10,444 (cattle) to $103,941 (grain and oilseed). Across 2,883 counties with a margin, a higher labor share goes with a lower margin (ρ = −0.43). Labor expenses enter the margin directly, which creates a mechanical component; with labor expenses added back the rank correlation is +0.07. This shows sensitivity to the accounting definition, not the causal effect of labor spending. Precision adoption is associated with higher margins across all counties (ρ = 0.46), but within thirds of counties by sales per farm the association is 0.24 (95% interval 0.17 to 0.31), 0.08 (0.01 to 0.15) and 0.00 (−0.06 to 0.07); part of it may reflect farm scale, and none of it shows that the technology raises margins.

**Economic performance (Figure 4).** In 2022 dollars, net cash farm income averaged $105.0 billion in 2002–04 and $170.6 billion in 2020–22, a rise of 62%. The single years 2002 ($79.5 billion, the period's low) and 2022 ($210.0 billion, its high) give +164%, about 2.6 times the change between the averages; both are valid calculations, and the single-year one is more sensitive to the years chosen. Between the averages, gross cash income rose 47%, cash expenses 41%, net farm income 58%, gross value added 35% and net value added 44%; the cash income margin moved from 27.9% to 30.8% (+2.9 percentage points). Real gross cash income rose $175.6 billion and cash expenses $110.0 billion, so about 63% of the increase in gross cash income was offset by higher cash expenses (62.7%, from unrounded values). The $65.6 billion rise in net cash income came from crop receipts (+$92.0 billion), livestock receipts (+$54.0 billion), farm-related income (+$19.6 billion) and government payments (+$10.1 billion), offset by feed (−$30.6 billion), fertilizer (−$16.1 billion), livestock purchases (−$8.3 billion), labor (−$6.9 billion), fuel (−$4.6 billion) and other expenses (−$43.6 billion, residual). These are accounting contributions, not causes. Real receipts per unit of output rose 37% for crops and 7% for livestock, so higher production came with higher unit values; these data do not isolate their contributions, and the implicit unit value is not a price index.

The main fluctuations are documented as event notes: the 2011 rise led by feed crops; the 2012–2016 decline, which ERS attributes to weaker global demand, a stronger dollar and large inventories (USDA ERS, 2017); government payments of $25.5 billion in 2019 (including $16.1 billion from the Market Facilitation Program) and $51.1 billion in 2020 (including $26.3 billion of USDA pandemic assistance; USDA ERS, 2021b); and the 2022 high, led by poultry, eggs and dairy, which ERS links mainly to prices (USDA ERS, 2023c). Gross value added is the value of production minus purchases from other sectors, not sales, the wider food system's output or a share of GDP.

**Economic classes (supporting table).** In 2022, farms in the $1 million-or-more economic class were 5.7% of farms and accounted for 78.8% of agricultural sales, 52.6% of hired-worker reports and 85.9% of aggregate Census net cash farm income, a national total reduced by the $9.8 billion combined net loss of the five classes below $25,000 (80.7% of the classes with positive totals). Precision adoption peaked in the $500,000–$999,999 class (46.8%) before declining in the highest class (39.3%); applying each farm type's national adoption rate to each class's farm mix gives a hypothetical gap of 4.3 points, about 58% of the observed 7.5-point gap, and the remainder is unexplained. Because class thresholds are nominal, these data cannot show how the distribution of income gains changed over time.

## 10. Conclusion

**What we discovered.**

**01 · National transformation (2002–2022).** Output rose 27.1% with aggregate inputs nearly unchanged (+0.1%); durable equipment input rose 39.8% and short-duration hired-worker reports fell 45.8%, while the quality-adjusted ERS hired labor input rose 4.0%.

**02 · Workforce and geography.** The longer-duration share rose in 88.8% and the longer-duration count in 65.7% of 2,918 comparable counties. Per 1,000 acres of land in farms, hired-worker reports (2022) and H-2A certified positions (FY2026) concentrate in specialty-crop counties (medians 11.0 and 1.65, against 1.77 and 0.11 in grain and oilseed counties).

**03 · Production systems (2022 county medians).**

| Production system | Labor share | Precision adoption | Cash income margin |
|---|---:|---:|---:|
| Grain and oilseed | 6.0% | 23.4% | 30.0% |
| Specialty crops | 29.9% | 4.4% | 14.8% |
| Dairy, poultry and hogs | 6.2% | 5.3% | 31.6% |

Technology adoption alone does not account for the differences in financial performance: dairy, poultry and hog counties combine low precision adoption with the highest median margin of the six systems (a descriptive comparison, not a causal one).

**04 · Economic performance (2002–04 vs 2020–22 averages, 2022 dollars).** Net cash farm income rose 62% and the margin 2.9 percentage points; about 63% of the $175.6 billion increase in gross cash income was offset by $110.0 billion of higher cash expenses (net +$65.6 billion). In the 2022 Census, farms with at least $1 million in sales plus Federal farm program payments were 5.7% of farms and accounted for 85.9% of aggregate net cash farm income, a one-year snapshot rather than evidence of rising concentration.

**The answer.** Between 2002 and 2022 American agriculture became more productive and generated greater inflation-adjusted farm income, but its structure and economics cannot be read from a single national average. Workforce composition, geography, specialization, technology adoption, operating expenses and market conditions all differ beneath the national totals. These are descriptive findings at different levels and years; they do not show that modernization, productivity or H-2A use caused any outcome, that every farm benefited equally, or agriculture's full economic impact.

**Open questions.** A county-level H-2A history; domestic and foreign-born workforce composition; historical technology adoption; the components behind the 2019–2021 movement of the ERS labor index; inflation-consistent economic classes and the geography of income; and commodity-specific productivity.

**The lesson.** Reading American agriculture well means asking what is measured, where change happens, what farms produce and which years are compared.

## 11. Limitations

1. Census hired-worker reports count workers reported by each farm, not unique people, jobs or hours. Contract laborers are excluded, and the 150-day split refers to time on the reporting farm.
2. The ERS hired labor input is a quality-adjusted index and is not comparable with Census counts.
3. H-2A certified positions are not visas or employed workers. The FY2026 numerator and 2022 denominator differ in period and population, and county allocations are estimates (5.6% of positions fell back to the primary worksite).
4. The NAWS covers hired crop workers and excludes H-2A visa holders and livestock workers. Its weighted estimates are reported without design-based standard errors.
5. Withheld values and small denominators remove some counties. Thresholds were tested for sensitivity, but small-area instability remains.
6. County-level relationships are ecological and may be influenced by crop mix, farm size, region and other factors.
7. Precision agriculture is observed only in 2022, and the survey measures of digital technology are not a continuous series.
8. Economic-class thresholds are defined in nominal dollars and include Federal farm program payments, and income shares depend on negative aggregate income in small classes. Net cash farm income excludes depreciation.
9. The GDP deflator is economy-wide, not farm-specific.
10. Density measures favor counties with intensive crops on little land; counties below 20,000 acres or 50 farms are patterned rather than mapped, and FY2026 positions are divided by 2022 land in farms.
11. Farm-sector accounts are national. The accounting decomposition identifies contributors, not causes, and the 2020–22 average includes pandemic assistance and record 2022 receipts.
12. The economic-class composition adjustment is hypothetical: adoption by farm type within each class is not published.

## 12. Generative AI attribution

As required by the course policy, generative-AI assistance is acknowledged. ChatGPT (OpenAI, 2026a, 2026b) assisted with project planning, research design and data-source evaluation; independent reviews of the website, screenshots, browser-test results and the submission package; visualization, interaction and narrative recommendations; and drafting the research briefs and correction instructions given to Claude. Claude Code (Anthropic, 2026) assisted with data-pipeline code, source verification, statistical checks, website code, documentation, draft text and testing, working from those briefs between 26 November and 6 December 2026; a humanizing checklist was applied to its draft text by hand. Before the final corrections, ChatGPT and a separate Claude conversation each reviewed the build independently for the student. An earlier exploratory implementation was assisted by Codex (OpenAI, n.d.); its outputs are not used in the submitted website, data or article. The student set the research direction, made the research decisions and is responsible for the work. The website lists these references in its References and acknowledgments section. The scope of assistance, the prompts used (verbatim where records survive) and the verification steps are documented in `AI_USAGE_AND_CITATIONS.md`, which accompanies this article.

## References

Anthropic. (2026, November 26). *Claude Code* (Claude Opus 5.5, claude-opus-5-5) [Large language model]. https://claude.com/claude-code

Bostock, M. (n.d.). *us-atlas* (Version 3.0.1) [Software and data set; redistribution of U.S. Census Bureau cartographic boundary files]. https://github.com/topojson/us-atlas

Machado, G. M., Oliveira, M. M., & Fernandes, L. A. F. (2009). A physiologically-based model for simulation of color vision deficiency. *IEEE Transactions on Visualization and Computer Graphics, 15*(6), 1291–1298.

OpenAI. (2026a, November 26). *ChatGPT* (GPT-6.2) [Large language model]. https://chatgpt.com

OpenAI. (2026b, December 2). *ChatGPT* (version not stated) [Large language model]. https://chatgpt.com

OpenAI. (n.d.). *Codex* (model version not recorded) [Large language model]. https://openai.com/codex/

U.S. Census Bureau. (2017). *Cartographic boundary files* [Data set]. https://www.census.gov/geographies/mapping-files/time-series/geo/carto-boundary-file.html

U.S. Census Bureau. (n.d.). *2020 ZCTA to county relationship file* (tab20_zcta520_county20_natl.txt) [Data set]. https://www2.census.gov/geo/docs/maps-data/data/rel2020/zcta520/

U.S. Department of Labor, Employment and Training Administration. (2024). *National Agricultural Workers Survey public access data, 1989–2022* [Data set]. https://www.dol.gov/agencies/eta/national-agricultural-workers-survey/data

U.S. Department of Labor, Employment and Training Administration. (2026). *H-2A disclosure data, FY2026 Q4* [Data set]. https://www.dol.gov/agencies/eta/foreign-labor/performance

USDA Economic Research Service. (2009). *Economic Information Bulletin 60: Tobacco policy reform and the 2004 buyout*. https://ers.usda.gov/sites/default/files/_laserfiche/publications/44440/10973_eib60_1_.pdf?v=47115

USDA Economic Research Service. (2017, August). *Examining farm sector and farm household income* (Amber Waves). https://www.ers.usda.gov/amber-waves/2017/august/examining-farm-sector-and-farm-household-income

USDA Economic Research Service. (2021a, August). *Examining the growth in seasonal agricultural H-2A labor* (EIB-226). https://www.ers.usda.gov/publications/pub-details?pubid=102014

USDA Economic Research Service. (2021b). *Agricultural income and finance situation and outlook: 2021 edition* (EIB-228). https://www.ers.usda.gov/media/8983/eib-228.pdf?v=21184

USDA Economic Research Service. (2023a, February). *Precision agriculture in the digital era: Recent adoption on U.S. farms* (EIB-248). https://www.ers.usda.gov/publications/pub-details?pubid=105893

USDA Economic Research Service. (2023b). *Florida, California, and Georgia accounted for one-third of H-2A jobs in FY 2022* (Charts of Note). https://www.ers.usda.gov/data-products/charts-of-note/chart-detail?chartId=106604

USDA Economic Research Service. (2023c). *U.S. farm operations report record cash receipts from commodity sales in 2022* (Charts of Note). https://www.ers.usda.gov/data-products/charts-of-note/107581

USDA Economic Research Service. (2026a). *Agricultural productivity in the United States* [Data set and methods]. https://www.ers.usda.gov/data-products/agricultural-productivity-in-the-united-states

USDA Economic Research Service. (2026b). *Farm income and wealth statistics* (data as of September 3, 2026) [Data set]. https://www.ers.usda.gov/data-products/farm-income-and-wealth-statistics

USDA Economic Research Service. (2026c). *Farm labor* [Topic page]. https://www.ers.usda.gov/topics/farm-economy/farm-labor

USDA National Agricultural Statistics Service. (2024a). *2022 Census of Agriculture* (Vol. 1, including Introduction and Appendixes A and B) [Data set and report]. https://www.nass.usda.gov/AgCensus/

USDA National Agricultural Statistics Service. (2024b). *2022 Census of Agriculture web maps* [Data set]. https://www.nass.usda.gov/publications/agcensus/2022/online-resources/ag-census-web-maps/overview

USDA National Agricultural Statistics Service. (2025). *Technology use (farm computer usage and ownership)* [Report]. https://esmis.nal.usda.gov/concern/publications/h128nd689

USDA National Agricultural Statistics Service. (2026). *Quick Stats bulk economics file (qs.economics_20261031)* [Data set]. https://www.nass.usda.gov/datasets
