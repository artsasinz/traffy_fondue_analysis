# Bangkok's Traffy Fondue Analysis
```Dataset date range: July, 1 2026 to December, 8 2026```

A data analysis of **217,266 issue reports** submitted by Bangkok residents through the **Traffy Fondue** platform over 6-month period

This repository is organized into parts: a city-wide overall view of general urban issues (`overall_analysis/`), and focused cases study examining how Bangkok's civic reporting system behaved.
___

## Dataset & PDPA Compliance Privacy
* **Source:** Public report records from Bangkok's **Traffy Fondue** open data portal.
* **Privacy Filtering:** Comment texts, and user-uploaded photo URLs (`comment`, `address`, `photo`, `photo_after`) were dropped.
* 6-month reports were merged together in `gzip` (`bangkok_traffy_6months.csv.gz`). Google Colab or other notbooks can using this dataset directly from the code without locally file uploads.

___

## Tech Stack
* Python, `pandas`, `numpy`
* Visualization by `plotly.express`
* DEI: Google Colab

___

Credit to
* **Thaland Bangkok District Boundaries (GeoJSON):** Sourced from [`pcrete/gsvloader-demo`](https://github.com/pcrete/gsvloader-demo) (Used under the MIT License).
* **Bangkok's Traffy Fondue Records:** via [`Traffy x Bangkok - Traffy Fondue
`](https://bangkok.traffy.in.th/).
