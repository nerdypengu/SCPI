# ASEAN Supply Chain Performance Index (SCPI)

Monthly supply chain pressure and resilience dashboard for ASEAN (`Indonesia`, `Malaysia`, `Singapore`, and `Thailand`) covering `2020–2026`.

## Overview

- **Live Dashboard:** Deployed via GitHub Pages (`index.html`) embedding the published Microsoft Power BI report.
- **Indicators:** 14 selected L.0 macro, maritime, logistics, and operational resilience indicators (including SCFI freight rates, port shipping delays, port throughput, political stability, trade facilitation LPI, logistics emissions, MEI, UCLE, and DCLE).
- **Index Construction (PCA):**
  - **ASEAN view:** Shared 4-country Global PCA (`>= 80%` cumulative variance, 4 PCs) with pooled cross-country z-scores for latest risk/resilience ranking and country-normalized regional trend.
  - **Single-country view:** Country-specific Local PCA trained on each country's own series for its historical trend and indicator driver contributions.

## Repository Structure

- `index.html` — Static GitHub Pages wrapper hosting the live Power BI dashboard and brief methodology notes.
- `README.md` — Project overview and documentation.
