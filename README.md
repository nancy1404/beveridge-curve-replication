# Has the Beveridge Curve Shifted Back?

A replication of Figure 1 in Barlevy, Faberman, Hobijn and Şahin (2024), "The Shifting Reasons for Beveridge Curve Shifts," *Journal of Economic Perspectives* 38(2): 83–106, rebuilt from public data and extended through October 2026.

Capstone for the Youth Economy Lab Winter Cohort 2026/27, Track C: Research (Replication Sprint).

![Replicated Beveridge curve, January 1959–December 2023](figure1_replication.png)

## Result

**The published result holds.** My rebuilt series matches the authors' data month for month from December 2000 to December 2018. Differences appear only after 2019 and grow toward the present, the pattern left by data revisions since the authors' download (11 February 2024). The extension shows the curve has moved most of the way back from its pandemic shift: it now sits close to its 2015–2019 position, but still to the right of its 2001–2007 position.

![Zoom on 2024–2026](figure1_extension_zoom.png)

## How to run

```bash
pip install -r requirements.txt
```

Then open `beveridge_replication.ipynb` and run all cells. Each step has a Markdown cell explaining the choice it makes and where it comes from (paper page, README page or line of the authors' code).

## Files

| File | What it is |
|---|---|
| `beveridge_replication.ipynb` | Full replication, comparison and extension |
| `Beveridge_replication.xlsx` | First rebuild of the post-2000 part in Excel, made before opening the authors' data |
| `data/fredgraph.xlsx` | FRED download of UNEMPLOY, CLF16OV, PAYEMS, JTSJOL (monthly, seasonally adjusted), retrieved 25 December 2026, unedited |
| `data/JEP-BFHS-Data-Figure1.xlsx` | Authors' processed Figure 1 data from the replication package, used for January 1959–November 2000 and for comparison |
| `figure1_plotted_data.csv` | Spliced series behind the figures, with source and period columns |
| `comparison_mine_vs_authors.csv` | My values, the authors' values and the differences, December 2000–December 2023 |
| `paper_claims_check.csv` | Numbers quoted in the pape| `paper_claims_check.csv` | Numbers quoted in the pape| `paper_claims_check.csv` | Numbers quoted in the pape| `paper_claims_check.csv` | Numbers quoted in the pape| `paper_claims_check.csv` | Numbijn and A. Ş| `paper_claimThe Shif| `g Reasons for Beveridge Curve Shifts." *Journal of Economic Perspectives* 38(2): 83–| `paper_claims_check.csv` | Numbers quoted in the pape| `paper_claims_check.csv` | Numbers quoted in the pape| `pape for: "The Shifting Reasons for Beveridge-Curve Shifts." openICPSR project 198261, https://doi.org/10.3886/E198261V1. Licensed under CC BY 4.0; `data/JEP-BFHS-Data-Figure1.xlsx` is redistributed from this package unchanged.
- Petrosky-Nadeau, N., and L. Zhang (2021). "Unemployment Crises." *Journal of Monetary Economics* 117: 335–353.
- U.S. Bureau of Labor Statistics, via FRED, Federal Reserve Bank of St. Louis.
