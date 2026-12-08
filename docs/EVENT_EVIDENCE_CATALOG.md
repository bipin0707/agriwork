# Event and Evidence Catalog (v1.1.6)

Generated from `data/gold/event_catalog.json` by `src/analysis/build_v116.py`; the website, article and documentation use these entries. Each entry separates the status of the observation from the status of its explanation (Verified, Plausible, Unresolved). Access date for every source: 2026-12-02.

## E1-01 · Figure 1 · ERS hired labor input: the largest annual swings since 1948

- **Series / period:** ers_hired_labor · 2018–2022 · anchored at 2021
- **Magnitude:** Index 105.6 (2018) → 125.4 (2019, +18.8%) → 90.7 (2021, −27.5%) → 104.0 (2022); 2002 = 100.
- **Observation:** Verified · **Explanation:** Unresolved
- **Explanation:** Real hired-labor spending in the ERS farm accounts barely moved (−0.4% in 2019, −4.7% in 2021), so the swing is in the quality-adjusted quantity index, not in spending. ERS builds the index from hours and compensation by worker group (BEA national accounts and Current Population Survey data), and the June 2026 release revised some factor-input measures. The available data do not show which component moved.
- **Economic relevance:** The index feeds the ERS total input index (which fell 5.8% in 2021), so measured productivity rises and falls with it.
- **Remaining uncertainty:** Cause not established. Needs the ERS components or earlier releases, which are not part of this study.
- **Sources:** USDA Economic Research Service, [Agricultural Productivity in the United States, Table 1](https://www.ers.usda.gov/data-products/agricultural-productivity-in-the-united-states) (updated 2026-06-02; accessed 2026-12-02); USDA Economic Research Service, [Agricultural Productivity in the United States: Methods](https://www.ers.usda.gov/data-products/agricultural-productivity-in-the-united-states/methods) (updated 2026-07-20; accessed 2026-12-02); USDA Economic Research Service, [Agricultural Productivity in the United States: Update and Revision History](https://www.ers.usda.gov/data-products/agricultural-productivity-in-the-united-states/update-and-revision-history) (June 30, 2026 release; accessed 2026-12-02); USDA Economic Research Service, [Farm Income and Wealth Statistics (data as of September 3, 2026)](https://www.ers.usda.gov/data-products/farm-income-and-wealth-statistics) (2026-09-03; accessed 2026-12-02)

## E1-02 · Figure 1 · Durable equipment input peaked in 2015

- **Series / period:** ers_equipment · 2002–2022 · anchored at 2015
- **Magnitude:** Index 100 (2002) → 146.9 (2015) → 139.8 (2022).
- **Observation:** Verified · **Explanation:** Plausible
- **Explanation:** Real farm investment in vehicles and machinery averaged $36.5B a year in 2011–2014 (peak $40.5B in 2014) against $24.0B in 2002–2010 and $27.6B in 2016–2022. ERS measures equipment services from capital stocks with multi-year service lives (9 years for tractors, 17 for other machinery), so services build up after investment and decline as it slows.
- **Economic relevance:** Equipment services grew faster than output while total inputs stayed flat, so the input mix shifted toward capital services; these aggregate indices do not identify substitution between specific inputs.
- **Remaining uncertainty:** A timing comparison with few annual points; the lag between investment and services is not fixed. ERS capital-stock detail was not used.
- **Sources:** USDA Economic Research Service, [Agricultural Productivity in the United States, Table 1](https://www.ers.usda.gov/data-products/agricultural-productivity-in-the-united-states) (updated 2026-06-02; accessed 2026-12-02); USDA Economic Research Service, [Agricultural Productivity in the United States: Methods](https://www.ers.usda.gov/data-products/agricultural-productivity-in-the-united-states/methods) (updated 2026-07-20; accessed 2026-12-02); USDA Economic Research Service, [Farm Income and Wealth Statistics (data as of September 3, 2026)](https://www.ers.usda.gov/data-products/farm-income-and-wealth-statistics) (2026-09-03; accessed 2026-12-02)

## E1-03 · Figure 1 · The mix of hired-worker reports moved toward longer-duration reports

- **Series / period:** census_short · 2002–2022 · anchored at 2017
- **Magnitude:** Short-duration reports −45.8%, longer-duration +12.3%, all reports −28.1%; longer-duration share 30.6% → 47.7%.
- **Observation:** Verified · **Explanation:** Unresolved
- **Explanation:** Farms reported far fewer workers employed under 150 days. The Census does not record why: crop mix, mechanization, contract labor and H-2A use can all change short engagements, and these data do not separate them. Reports count workers per farm, not unique people.
- **Economic relevance:** Real hired-labor spending per report doubled ($9,560 → $19,139) as reports fell.
- **Remaining uncertainty:** Drivers not separated. These are counts of reports, not tracked individuals, so they do not show workers moving from short to longer engagements. ERS hired labor input moved differently (+4.0%) because it measures quality-adjusted labor, not reports.
- **Sources:** USDA National Agricultural Statistics Service, [Census of Agriculture, 2002 and 2022 (Quick Stats bulk economics file)](https://www.nass.usda.gov/AgCensus/) (Quick Stats release 2026-10-31; accessed 2026-12-02); USDA National Agricultural Statistics Service, [2022 Census of Agriculture, Volume 1, Appendix B (General Explanation)](https://www.nass.usda.gov/Publications/AgCensus/2022/Full_Report/Volume_1,_Chapter_1_US/) (2024; accessed 2026-12-02)

## E1-04 · Figure 1 · Real hired-labor expenditure per Census report doubled

- **Series / period:** None · 2002–2022
- **Magnitude:** $9,560 (2002) → $19,139 (2022), +100.2%; real hired-labor expense +44.0% while reports fell 28.1%; real contract-labor expense +87.7%.
- **Observation:** Verified · **Explanation:** Plausible
- **Explanation:** Longer engagements per report and higher real compensation are both consistent with the rise. The Census records neither hours nor wage rates, so the two cannot be separated.
- **Economic relevance:** Farms spent more on hired labor in real terms while reporting fewer workers.
- **Remaining uncertainty:** Expenditure per report is not an average wage or the cost of one person; one worker reported by several farms is counted more than once.
- **Sources:** USDA National Agricultural Statistics Service, [Census of Agriculture, 2002 and 2022 (Quick Stats bulk economics file)](https://www.nass.usda.gov/AgCensus/) (Quick Stats release 2026-10-31; accessed 2026-12-02); USDA National Agricultural Statistics Service, [2022 Census of Agriculture, Volume 1, Appendix B (General Explanation)](https://www.nass.usda.gov/Publications/AgCensus/2022/Full_Report/Volume_1,_Chapter_1_US/) (2024; accessed 2026-12-02)

## E2-01 · Figure 2 · H-2A certifications concentrate in specialty-crop counties and the South

- **Series / period:** h2a · FY2026 (numerator) / 2022 (denominator)
- **Magnitude:** Specialty-crop counties hold 38.1% of positions in 256 of 3,014 counties (pooled index 24.9 vs 19.9 overall); the South holds 51.5% of positions.
- **Observation:** Verified · **Explanation:** Plausible
- **Explanation:** ERS reports that fruit, tree nut, vegetable and melon jobs made up about two-thirds of H-2A certifications in 2019 and that Florida-based labor contractors sponsor many out-of-state H-2A jobs. Labor-intensive, seasonal harvests in these systems are consistent with the concentration.
- **Economic relevance:** Where specialty crops are grown, hired and H-2A labor form a large part of operating costs (median labor share 29.9% in specialty-crop counties).
- **Remaining uncertainty:** About 44% of positions are filed by labor contractors, so the crop they serve is not observed; FY2026 positions are not workers or visas.
- **Sources:** U.S. Department of Labor, Office of Foreign Labor Certification, [H-2A Disclosure Data, FY2026 Q4](https://www.dol.gov/agencies/eta/foreign-labor/performance) (FY2026 Q4; accessed 2026-12-02); USDA Economic Research Service, [Examining the Growth in Seasonal Agricultural H-2A Labor (EIB-226)](https://www.ers.usda.gov/publications/pub-details?pubid=102014) (August 2021; accessed 2026-12-02); USDA Economic Research Service, [Florida, California, and Georgia accounted for one-third of H-2A jobs in FY 2022 (Charts of Note)](https://www.ers.usda.gov/data-products/charts-of-note/chart-detail?chartId=106604) (2023; accessed 2026-12-02)

## E2-02 · Figure 2 · Kentucky counties lost most of their short-duration hired-worker reports

- **Series / period:** reports · 2002–2022
- **Magnitude:** Median Kentucky county: all reports −66%, short-duration reports −75.5% (U.S. county median −41.7%). Kentucky's real tobacco cash receipts fell 65% ($0.69B → $0.24B).
- **Observation:** Verified · **Explanation:** Plausible
- **Explanation:** The 2004 tobacco buyout ended quotas and price supports. ERS reports that tobacco farm numbers fell by more than half after it. Tobacco harvesting is labor-intensive, so the coincidence is consistent with the decline.
- **Economic relevance:** A policy-driven change in what farms grow can reshape local hired-labor demand.
- **Remaining uncertainty:** County tobacco data are not part of this study, so the link is an association, not a demonstrated cause.
- **Sources:** USDA National Agricultural Statistics Service, [Census of Agriculture, 2002 and 2022 (Quick Stats bulk economics file)](https://www.nass.usda.gov/AgCensus/) (Quick Stats release 2026-10-31; accessed 2026-12-02); USDA Economic Research Service, [Farm Income and Wealth Statistics (data as of September 3, 2026)](https://www.ers.usda.gov/data-products/farm-income-and-wealth-statistics) (2026-09-03; accessed 2026-12-02); USDA Economic Research Service, [Economic Information Bulletin 60 (tobacco policy reform and the 2004 buyout)](https://ers.usda.gov/sites/default/files/_laserfiche/publications/44440/10973_eib60_1_.pdf?v=47115) (2009; accessed 2026-12-02)

## E2-03 · Figure 2 · The highest H-2A densities are in southeast Georgia and central Florida

- **Series / period:** h2a_density · FY2026 / 2022
- **Magnitude:** Clinch, GA 99.1; Hillsborough, FL 81.8; Echols, GA 69.8 certified positions per 1,000 acres operated (counties meeting the 20,000-acre, 50-farm rule).
- **Observation:** Verified · **Explanation:** Unresolved
- **Explanation:** County sales composition is available only by commodity group, and positions follow places of employment listed on certifications. These data cannot say which crops the workers serve.
- **Economic relevance:** Very high densities mark places where seasonal foreign labor is concentrated relative to farmland.
- **Remaining uncertainty:** Commodity detail and the role of labor contractors remain unknown.
- **Sources:** U.S. Department of Labor, Office of Foreign Labor Certification, [H-2A Disclosure Data, FY2026 Q4](https://www.dol.gov/agencies/eta/foreign-labor/performance) (FY2026 Q4; accessed 2026-12-02); USDA National Agricultural Statistics Service, [Census of Agriculture, 2002 and 2022 (Quick Stats bulk economics file)](https://www.nass.usda.gov/AgCensus/) (Quick Stats release 2026-10-31; accessed 2026-12-02)

## E3-01 · Figure 3 · Labor share and margins: a mechanical component

- **Series / period:** margin · 2022
- **Magnitude:** Rank correlation of margin with labor share −0.43; with margin measured before labor expense +0.07.
- **Observation:** Verified · **Explanation:** Verified
- **Explanation:** Labor expenses enter the cash income margin directly, which creates a mechanical component in the observed association. When labor expenses are added back, the rank correlation weakens from −0.43 to +0.07. This shows sensitivity to the accounting definition, not the causal effect of labor spending. With other quantities held fixed, a higher labor expense lowers the margin; across counties those quantities also differ. Adding back labor is an accounting comparison, not an estimate for farms operating without labor costs.
- **Economic relevance:** The negative association does not show that labor-intensive systems are less profitable.
- **Remaining uncertainty:** County-level (ecological) data, 2022 only.
- **Sources:** USDA National Agricultural Statistics Service, [Census of Agriculture, 2002 and 2022 (Quick Stats bulk economics file)](https://www.nass.usda.gov/AgCensus/) (Quick Stats release 2026-10-31; accessed 2026-12-02)

## E3-02 · Figure 3 · Precision adoption is highest in grain and oilseed counties

- **Series / period:** precision · 2022
- **Magnitude:** Median adoption 23.4% in grain and oilseed counties against 4.4% in specialty-crop counties.
- **Observation:** Verified · **Explanation:** Plausible
- **Explanation:** ERS reports that guidance systems are used on more than half of the acreage of major row crops (corn, soybeans, cotton, rice, sorghum, winter wheat) and that adoption is higher on larger row-crop farms. National adoption data for livestock are not available in that report.
- **Economic relevance:** Technology adoption follows what a county produces as well as its economic scale.
- **Remaining uncertainty:** Ecological association; adoption by farm type within each county is not observed.
- **Sources:** USDA National Agricultural Statistics Service, [Census of Agriculture, 2002 and 2022 (Quick Stats bulk economics file)](https://www.nass.usda.gov/AgCensus/) (Quick Stats release 2026-10-31; accessed 2026-12-02); USDA Economic Research Service, [Precision Agriculture in the Digital Era: Recent Adoption on U.S. Farms (EIB-248)](https://www.ers.usda.gov/publications/pub-details?pubid=105893) (February 2023; accessed 2026-12-02)

## E4-01 · Figure 4 · Income rose with crop and livestock receipts

- **Series / period:** nci · 2009–2011 · anchored at 2011
- **Magnitude:** Real net cash income $99.1B (2009) → $158.9B (2011); 2010–2011 change $32.1B: feed crops $19.9B (corn $18.4B), meat animals $17.3B, dairy $9.7B; higher cash expenses −$27.4B.
- **Observation:** Verified · **Explanation:** Unresolved
- **Explanation:** The accounting contributors are exact. The market reasons behind higher receipts are not established from the data used here.
- **Economic relevance:** Higher incomes in 2011–2014 coincided with record machinery investment (Figure 1).
- **Remaining uncertainty:** Prices and quantities are not separated in cash receipts.
- **Sources:** USDA Economic Research Service, [Farm Income and Wealth Statistics (data as of September 3, 2026)](https://www.ers.usda.gov/data-products/farm-income-and-wealth-statistics) (2026-09-03; accessed 2026-12-02)

## E4-02 · Figure 4 · Income fell as crop and livestock receipts declined

- **Series / period:** nci · 2012–2016 · anchored at 2016
- **Magnitude:** Real net cash income $171.3B (2012) → $114.9B (2016); crop receipts −$58.1B, of which corn −$35.2B; livestock receipts −$19.5B; farm-related income −$16.2B; lower expenses offset $35.3B.
- **Observation:** Verified · **Explanation:** Plausible
- **Explanation:** ERS attributed the decline to slowing global demand, a strengthening dollar and large inventories that depressed crop and livestock prices.
- **Economic relevance:** The margin fell to 23.9% in 2016, close to its 2002 level.
- **Remaining uncertainty:** ERS's attribution describes market conditions; it is not estimated here.
- **Sources:** USDA Economic Research Service, [Farm Income and Wealth Statistics (data as of September 3, 2026)](https://www.ers.usda.gov/data-products/farm-income-and-wealth-statistics) (2026-09-03; accessed 2026-12-02); USDA Economic Research Service, [Examining Farm Sector and Farm Household Income (Amber Waves)](https://www.ers.usda.gov/amber-waves/2017/august/examining-farm-sector-and-farm-household-income) (August 2017; accessed 2026-12-02)

## E4-03 · Figure 4 · Market Facilitation Program payments

- **Series / period:** gov_payments · 2019 · anchored at 2019
- **Magnitude:** Government payments $25.5B (real), of which Market Facilitation Program $16.1B; 2015–2018 average $14.5B.
- **Observation:** Verified · **Explanation:** Verified
- **Explanation:** ERS reports that the 2019 increase came largely from Market Facilitation Program payments made in response to trade disruptions. The program line is published in the ERS farm accounts.
- **Economic relevance:** Payments kept net cash income from falling while receipts declined.
- **Remaining uncertainty:** None for the accounting; program effects on farm decisions are outside this study.
- **Sources:** USDA Economic Research Service, [Farm Income and Wealth Statistics (data as of September 3, 2026)](https://www.ers.usda.gov/data-products/farm-income-and-wealth-statistics) (2026-09-03; accessed 2026-12-02); USDA Economic Research Service, [Agricultural Income and Finance Situation and Outlook: 2021 Edition (EIB-228)](https://www.ers.usda.gov/media/8983/eib-228.pdf?v=21184) (2021; accessed 2026-12-02)

## E4-04 · Figure 4 · Pandemic assistance

- **Series / period:** gov_payments · 2020 · anchored at 2020
- **Magnitude:** Government payments $51.1B (real): USDA pandemic assistance $26.3B, non-USDA pandemic assistance $6.6B, Market Facilitation Program $4.2B; 10.2% of gross cash income.
- **Observation:** Verified · **Explanation:** Verified
- **Explanation:** ERS identifies the Coronavirus Food Assistance Program (CFAP) and the Paycheck Protection Program as the main sources of 2020 assistance; the FIWS program lines separate USDA and non-USDA pandemic payments.
- **Economic relevance:** Net cash income rose $11.5B in 2020 although livestock receipts fell $14.5B. The 2020–2022 average therefore includes these payments.
- **Remaining uncertainty:** None for the accounting.
- **Sources:** USDA Economic Research Service, [Farm Income and Wealth Statistics (data as of September 3, 2026)](https://www.ers.usda.gov/data-products/farm-income-and-wealth-statistics) (2026-09-03; accessed 2026-12-02); USDA Economic Research Service, [Agricultural Income and Finance Situation and Outlook: 2021 Edition (EIB-228)](https://www.ers.usda.gov/media/8983/eib-228.pdf?v=21184) (2021; accessed 2026-12-02)

## E4-05 · Figure 4 · A 2022 high for the period

- **Series / period:** nci · 2021–2022 · anchored at 2022
- **Magnitude:** Real net cash income $210.0B; 2021–2022 change $43.8B: poultry and eggs $27.7B, dairy $12.5B, feed crops $10.4B, oil crops $9.0B; government payments −$12.2B; higher expenses −$29.9B.
- **Observation:** Verified · **Explanation:** Verified
- **Explanation:** ERS reports record cash receipts in 2022 that resulted primarily from strong commodity prices, with production also strong.
- **Economic relevance:** The ending period of any comparison includes this unusually favorable year, which is why the headline uses 3-year averages.
- **Remaining uncertainty:** A single year; ERS revises recent years.
- **Sources:** USDA Economic Research Service, [Farm Income and Wealth Statistics (data as of September 3, 2026)](https://www.ers.usda.gov/data-products/farm-income-and-wealth-statistics) (2026-09-03; accessed 2026-12-02); USDA Economic Research Service, [U.S. farm operations report record cash receipts from commodity sales in 2022 (Charts of Note)](https://www.ers.usda.gov/data-products/charts-of-note/107581) (2023; accessed 2026-12-02)

## E4-06 · Figure 4 · Lower precision adoption in the $1 million-or-more class

- **Series / period:** precision · 2022
- **Magnitude:** 46.8% ($500,000–$999,999) vs 39.3% ($1,000,000 or more), a 7.5-point gap; the hypothetical farm-type adjustment matches 4.3 points (58%).
- **Observation:** Verified · **Explanation:** Plausible
- **Explanation:** The top class has fewer grain and oilseed farms and more poultry, hog and dairy farms, whose farm types report lower adoption. If adoption depended only on farm type, that mix would produce most of the gap.
- **Economic relevance:** Economic size alone does not predict technology adoption.
- **Remaining uncertainty:** Adoption by farm type within economic class is not published; the remaining gap is unresolved.
- **Sources:** USDA National Agricultural Statistics Service, [Census of Agriculture, 2002 and 2022 (Quick Stats bulk economics file)](https://www.nass.usda.gov/AgCensus/) (Quick Stats release 2026-10-31; accessed 2026-12-02); USDA Economic Research Service, [Precision Agriculture in the Digital Era: Recent Adoption on U.S. Farms (EIB-248)](https://www.ers.usda.gov/publications/pub-details?pubid=105893) (February 2023; accessed 2026-12-02)
