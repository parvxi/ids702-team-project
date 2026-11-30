# Cooling Demand, Housing Type, and Household Electricity Use in the United States

**IDS 702 Team Project · Duke University · Fall 2026**
**Team:** Shahad Hatim Baalkhashir, Sneha Malakar, and Luel Hagos Beyene

## Overview

This project uses the U.S. Energy Information Administration's 2020 Residential Energy Consumption Survey (RECS) to study whether cooling demand, measured by cooling degree days, is associated with annual household electricity use, and whether that association differs by housing type (detached houses, attached houses, apartments, and mobile homes). The analysis adjusts for home size, household size, household income, the age of the home, and the main space-heating fuel, and accounts for the survey design using EIA's final analysis weights and 60 jackknife replicate weights.

## Repository structure

```
ids702-team-project/
├── final_report.qmd        Final report: data science memo + technical appendix (renders to PDF)
├── references/
│   ├── references.bib      Sources cited in the report
│   └── apa.csl             APA 7th edition citation style
├── proposal/
│   └── 702_Project_Proposal.qmd   Project proposal (two dataset options)
├── data/
│   ├── recs2020/           RECS 2020 public use microdata (Version 7) and codebook
│   └── pew2025/            Pew Research Center Spring 2025 Global Attitudes Survey (proposal only)
└── README.md
```

## Data

| Folder | Source | Used in |
|---|---|---|
| `data/recs2020/` | U.S. Energy Information Administration, [2020 RECS public use microdata, Version 7](https://www.eia.gov/consumption/residential/data/2020/index.php?view=microdata) | Final report |
| `data/pew2025/` | Pew Research Center, [Spring 2025 Global Attitudes Survey](https://www.pewresearch.org/dataset/spring-2025-survey-data/) | Proposal (dataset option 2) |

## How to render

1. Install [R](https://cran.r-project.org/) and [Quarto](https://quarto.org/).
2. Install the R packages used by the final report:
   ```r
   install.packages(c("tidyverse", "survey", "car"))
   ```
   The proposal also uses `haven`, `gtsummary`, `gt`, `patchwork`, and `scales`.
3. Open `final_report.qmd` in RStudio and click **Render**.

## Working on the report

- Run `git pull` before you start and push when you finish, then let the team know in the group chat.
- Write only in your own sections of `final_report.qmd` to avoid merge conflicts.
- Use the prepared objects `recs` (cleaned data) and `recs_design` (survey design); do not re-read or re-clean the data.
- Cite sources with `[@key]`, using the keys in `references/references.bib`.
- Do not use raw variable names (for example, `TYPEHUQ` or `KWH`) in text, tables, or figures.
