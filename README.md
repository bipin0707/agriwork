# AgriWork — The Changing Landscape of American Agriculture

**An interactive narrative data visualization of U.S. agricultural transformation, workforce geography, production systems and farm-sector economics.**

[**Explore the live website →**](https://bipin0707.github.io/agriwork/)

**Author:** Bipin Thapa · **Release:** v1.1.6 · **Academic project:** DSA 5200 Data Visualization, University of Central Missouri · December 2026

## Overview

How has American agriculture changed, and why do national trends conceal substantial geographic and economic differences?

AgriWork examines structural changes in U.S. agriculture from 2002 to 2022, alongside county-level comparisons for 2022 and a fiscal-year 2026 snapshot of H-2A labor certifications. It combines national time series, interactive county maps, production-system comparisons and farm-sector income measures into a four-part visual narrative.

## Key findings

- **Transformation:** U.S. agricultural output increased about 27% between 2002 and 2022, with nearly unchanged aggregate inputs.
- **Workforce:** The share of longer-duration hired-worker reports increased, but changes in that share do not necessarily imply growth in worker counts.
- **Production systems:** Labor dependence, precision-technology adoption and cash margins differ across county production systems. These descriptive relationships do not establish causation.
- **Economics:** Inflation-adjusted net cash farm income increased about 62% between the 2002–04 and 2020–22 three-year averages.

## Explore the four figures

| Figure | Analytical question | Visualization |
| --- | --- | --- |
| 1. Agricultural transformation | How did output, inputs, farms and hired-worker reports change? | Indexed national time-series line charts |
| 2. Workforce and geography | Where did workforce composition and labor measures change? | Coordinated interactive county choropleth maps |
| 3. Production systems | How do labor dependence, technology adoption and economic outcomes vary? | Small-multiple county scatterplots |
| 4. Farm economics | How did real income, expenses and economic performance change? | Coordinated national time-series panels |

The site includes interactive tooltips, county selection and search, metric controls, data downloads, reading guides, a glossary and an indicator dictionary.

## Data and methodology

The analysis draws on official U.S. government statistical sources:

| Source | Role |
| --- | --- |
| [USDA National Agricultural Statistics Service](https://www.nass.usda.gov/) | Census of Agriculture, Quick Stats, Census Web Maps and technology-use measures |
| [USDA Economic Research Service](https://www.ers.usda.gov/) | Agricultural productivity and farm income and wealth statistics |
| [U.S. Department of Labor — OFLC](https://www.dol.gov/agencies/eta/foreign-labor/performance) | H-2A certified positions |
| [National Agricultural Workers Survey](https://www.dol.gov/agencies/eta/national-agricultural-workers-survey) | Agricultural workforce context |
| [U.S. Census Bureau](https://www.census.gov/) | Geographic boundaries and geographic relationship files |

The research workflow separates source acquisition, cleaning, integration, analytical extracts and visualization. The website's References section provides detailed source citations and the figure reading guides explain measurement and interpretation.

### Access the analytical data

The current public release embeds the analytical data directly in `index.html`. Open the [interactive website](https://bipin0707.github.io/agriwork/) and use its analytical-data download controls or figure-specific CSV links. The analytical datasets and accompanying research
documentation are also available directly in this repository.

- [Analytical datasets](data/)
- [Dataset guide](data/README.md)
- [Data dictionary](data/DATA_DICTIONARY.md)
- [Research article](docs/ARTICLE.md)
- [Rendered research article](docs/ARTICLE.html)
- [Data sources and citations](docs/DATA_SOURCES.md)
- [Glossary](docs/GLOSSARY.md)
- [Indicator dictionary](docs/INDICATOR_DICTIONARY.md)
- [Event evidence catalog](docs/EVENT_EVIDENCE_CATALOG.md)

The complete academic submission and AI prompt archive
are maintained separately.

### Interpretation and limitations

- Census hired-worker reports are not necessarily unique individuals, hours worked or jobs.
- H-2A certified positions are not counts of workers actually employed.
- County statistics and production-system summaries describe geographic aggregates, not individual farms.
- Monetary comparisons distinguish nominal and inflation-adjusted measures; the national farm-income analysis uses constant 2022 dollars.
- Observational associations should not be interpreted as causal effects.

## Technology

The underlying research and development workflow uses Python, Pandas, DuckDB, CSV/Parquet, D3.js, TypeScript and Vite. This repository contains the deployed single-file static website, not the full research pipeline or raw data archive.

## Use the website

**Online:** Visit [AgriWork](https://bipin0707.github.io/agriwork/).

**Offline:** Download or clone this repository, then open `index.html` in a modern browser. No local server, package installation or internet connection is needed to render the charts and generate embedded-data downloads. External source links require internet access.

```bash
git clone https://github.com/bipin0707/agriwork.git
cd agriwork
```

## Repository guide

```text
agriwork/
├── index.html               # Self-contained interactive visualization
├── README.md                # Project overview and usage
├── THIRD_PARTY_NOTICES.md   # Bundled code licenses and data notices
├── data/                    # Analytical datasets and dictionary
├── docs/                    # Research article and documentation
└── .nojekyll                # Serve static files on GitHub Pages
```

The full research repository is private and maintained separately from this public deployment.

## Release verification

The published v1.1.6 HTML matched the original academic release's SHA-256 checksum at deployment verification. The original release passed 125 browser regression checks.

```text
0dfac56901386103eccf4c5317e2082b03f4ba843b36db93855cdbbcde3162c2
```

## Attribution and reuse

See the website's References and acknowledgments for data sources and attribution. Generative AI assisted the research and development workflow; detailed academic disclosure is maintained with the project article and submission materials.

[Third-party notices and licenses](THIRD_PARTY_NOTICES.md) cover the bundled libraries and government data. No separate open-source license has been granted for the author's original project work in this repository.

## Citation

Thapa, B. (2026). *AgriWork — The changing landscape of American agriculture* (v1.1.6) [Interactive data visualization]. https://bipin0707.github.io/agriwork/
