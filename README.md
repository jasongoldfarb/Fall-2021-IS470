# IS-470: Business Intelligence and Big Data

This repository contains instructional labs prepared for the Fall 2021 offering
of IS-470, a 400-level course in the Tabor School of Business. The materials
introduce data exploration, relational data, text analysis, and predictive
analytics in R.

These are historical course materials, not a currently maintained R package.
The labs have not yet been certified against current R and package versions.

## Labs

| Lab | Topics | Data |
| --- | --- | --- |
| [Data Exploration and Visualization](Data-Exploration-And-Visualization-Lab-v2.Rmd) | Exploratory summaries and plots | `nycflights13` package |
| [Relational Data](Relational-Data-Lab.Rmd) | Keys, joins, and relational data | `Lahman` package |
| [Text Analysis](Text-Analysis-Lab.Rmd) | Airline sentiment and word clouds | External `Tweets.csv` file |
| [Predictive Analytics](Predictive-Analytics-Binary-Target-Model-Lab_v2.Rmd) | Binary classification and model evaluation | `OJ` data in `ISLR` |

## Requirements and setup

Use R and RStudio (or another environment that supports R Markdown). Each lab
can be opened and knitted on its own. The files advertise HTML, Word, and PDF
outputs; PDF rendering additionally requires a LaTeX installation. The
historical package versions may need adjustment to work with your R version.

Install the packages needed for a lab from the R console, for example:

```r
install.packages(c(
  "tidyr", "dplyr", "ggplot2", "nycflights13", "DataExplorer", "skimr"
))
```

Use the corresponding package list for the lab you plan to run:

- **Data exploration:** `tidyr`, `dplyr`, `ggplot2`, `nycflights13`,
  `DataExplorer`, `skimr`
- **Relational data:** `DiagrammeR`, `tidyverse`, `nycflights13`, `viridis`,
  `Lahman`, `ggplot2`, `datamodelr`
- **Text analysis:** `dplyr`, `ggplot2`, `wordcloud`, `reshape2`, `plyr`,
  `tm`, `skimr`, `RColorBrewer`
- **Predictive analytics:** `caret`, `tidyr`, `dplyr`, `ggplot2`, `RANN`,
  `ISLR`, `skimr`, `fastDummies`, `boot`, `elasticnet`, `gbm`, `class`

The relational lab's `datamodelr` package may need to be installed from its
GitHub repository:

```r
install.packages("remotes")
remotes::install_github("bergant/datamodelr")
```

The predictive lab uses `caret` methods that rely on additional modeling
packages; `gbm` and `class` are listed above for those methods.

## Text-analysis data

The text-analysis lab requires `Tweets.csv`, which is not included here. Obtain
the airline sentiment dataset from the source linked in the lab and make sure
you comply with that source's terms. Place the CSV at
`data/Tweets.csv` relative to the repository root before knitting the lab.
Do not commit the data unless its redistribution terms have been checked.

## Suggested workflow

1. Install the packages for the lab you want to use.
2. For text analysis, place the required CSV at `data/Tweets.csv`.
3. Open and knit the selected `.Rmd` file in RStudio.
4. Read the prompts and fill in the `Answer:` sections as you work.

No package lockfile is provided, so results may vary with package versions.
