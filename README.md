# Moneyball — Oakland A's Sabermetric Analysis (R)

R Markdown analysis of the 2001–2002 Oakland Athletics, built around the sabermetric ideas popularised by *Moneyball*. Uses the [Lahman](https://cran.r-project.org/package=Lahman) baseball statistics package to evaluate team and player performance with formulas that go beyond traditional batting averages.

---

## What it does

The notebook works through four sabermetric techniques applied to real MLB data:

1. **Pythagorean Expectation** — predicting a team's expected win % from runs scored vs runs allowed (`R² / (R² + RA²)`), plus the revised exponent (`1.81`) version
2. **Win % vs Run Differential** — scatter plot with smoothed regression showing how strongly run differential predicts wins across all 2001–2002 MLB teams
3. **Player evaluation via Runs Created** — three increasingly nuanced formulas:
   - **Basic Runs Created** — `(H + BB - CS) × (TB + 0.7 × SB) / (AB + BB + CS)`
   - **Stolen-Base-weighted** — adjusted SB coefficient (0.55)
   - **Technical Runs Created** — full version including HBP, GIDP, IBB, SH, SF
4. **Top 10 player rankings** for the 2001 season under each formula, with stylised tables

Each table is rendered with `kableExtra` (custom branding colour `#257B98`), and the win % vs run differential chart uses `ggplot2` with a custom theme.

## Tech Stack

- **R Markdown** — analysis + report in one document
- **Lahman** — comprehensive MLB historical statistics package
- **tidyverse** (dplyr, ggplot2, readr) — data wrangling and visualisation
- **kableExtra / gt** — styled HTML tables
- **scales, viridis, RColorBrewer** — colour and formatting

## Repository Structure

```
.
├── R_moneyball.Rmd       # Source notebook (R Markdown)
├── R_moneyball.html      # Pre-rendered output (open in browser)
├── 1.png                 # Embedded figure
└── README.md
```

## Viewing the Analysis

The fastest way to see the finished analysis: **download `R_moneyball.html` and open it in any browser.** The HTML is self-contained — no server, no R installation required.

## Re-running the Analysis

If you want to re-knit the notebook locally:

1. Install R and RStudio
2. Install required packages:

```r
install.packages(c("Lahman", "tidyverse", "kableExtra", "ggplot2",
                   "lubridate", "RColorBrewer", "ggmap", "maps", "scales",
                   "viridis", "sf", "ggthemes", "ggrepel", "gt", "eurostat"))
```

3. Open `R_moneyball.Rmd` in RStudio and click **Knit**

## Background

The analysis follows the logic that made the 2002 Oakland A's famous: identifying undervalued players using statistical techniques (especially on-base percentage and runs created) rather than scout-based intuition. The notebook is part academic exercise, part reproduction of the kind of analysis Bill James and Paul DePodesta championed.

## Author

Arif Mohammad — Data Analyst & BI Developer, based in Dijon, France.

- **Portfolio:** [arifmohammad.netlify.app](https://arifmohammad.netlify.app)
- **GitHub:** [@web2arif](https://github.com/web2arif)
- **LinkedIn:** [arif-mohd-577776100](https://www.linkedin.com/in/arif-mohd-577776100/)

---

*Originally written in November 2023 as part of an R coursework module.*
