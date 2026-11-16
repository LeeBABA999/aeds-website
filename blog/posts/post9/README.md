# Blog 9 replication
The Quarto file contains all code. The rendered HTML contains the figures and table.
Open the .qmd in RStudio and click Render, or run quarto render index.qmd here.
Tested with R 4.4.2 and xgboost 3.2.1.1. Other packages: data.table, ggplot2, readxl, TTR.
Missing packages and inputs are fetched on render. Local inputs are also supported.
Data archive: https://github.com/Changlin-DU/Stock_Returns/tree/ff987ed36c83bf17f9644aa0e65304515e37c788/data/raw
Inputs: Full_Results.xlsx and the stock and SPY price snapshots ending 2026-11-12.
Training uses outcomes ending before 2024. Both models stay fixed over the test.
For the website, publish the rendered HTML together with its generated figure assets.
