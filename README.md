# Delaware Tree Records

**Author:** Michael Arbour  
**Date:** December 2, 2026

## Overview
This report incorporates USFS Records of Trees across Delawares three counties using R  and R Markdown. This report joins plot data, creates a more uniform datum of trees, and summarizes tree records displaying them in readable figures. 

## Files
* `FinalProject.Rmd` — Files containing the cleaning, joining, and visualizing.
* `FinalProject.html` — HTML knitted report from 'FinalProject.Rmd'
* `DE_TREE.csv` — Delaware state tree records
* `DE_PLOT.csv` — Delaware state records by plot

## R Packages
* `tidyverse`
* `scales`
* `knitr`

## How to Run

1. Open `FinalProject.Rmd` in RStudio
2. Make sure `DE_TREE.csv` and `DE_PLOT.csv` are in the correct file paths specified in `FinalProject.Rmd`.
3. **Knit** to create `FinalProject.html`.