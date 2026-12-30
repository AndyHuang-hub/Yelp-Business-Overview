# Yelp-Business-Overview
A data cleaning and visualization of Yelp Business Dataset by a data pipeline with Medallion Architecture

# Yelp Business Overview

[1–2 sentence executive summary stating the goal of the project, dataset scope, and headline takeaway.]

## Project Objectives
- [Objective 1 — e.g., Engineer a scalable analytics pipeline on Microsoft Fabric]
- [Objective 2 — e.g., Explore spatial, temporal, and category trends in Power BI]
- [Objective 3 — e.g., Model municipal-level engagement scaling with a GLM]

## Data Pipeline & Architecture
Briefly describe your **Medallion Lakehouse** workflow on Microsoft Fabric using PySpark and OneLake Delta tables:

| Layer | Input | Key Transformations & Outputs |
| --- | --- | --- |
| **Bronze** | [Raw Yelp JSON files] | [Initial ingestion details] |
| **Silver** | [Bronze tables] | [Cleaning, deduplication, flattening `hours` and `attributes`] |
| **Gold** | [Silver tables] | [Curated tables for spatial, temporal, and word cloud views] |

## Dashboard & Visual Highlights
Summarize the key views and insights from your Power BI dashboard and exploratory charts:
- **Spatial Distribution:** [Key geographic observations]
- **Temporal Trends:** [Key time-series / seasonality observations]
- **Categories & Word Clouds:** [Notable business categories or recurring text themes]

<!-- Uncomment once you place images in images/ and push them:
![Power BI Dashboard Overview](images/dashboard-overview.png)
-->

## Statistical Modeling (GLM Linear Regression)
- **Unit of Analysis:** [e.g., 1,416 North American municipalities]
- **Model & Variables:** [Response vs. predictor variables, link/family used]
- **Key Findings:** [Headline coefficients, R² / fit metrics, and interpretation]

<!-- Uncomment to embed a regression plot:
![GLM Regression Results](images/glm-results.png)
-->

## Repository Structure
- `README.md` — Final project report
- `images/` — Exported Power BI and Python visuals referenced in this report
- `.gitignore` — Excludes raw Yelp data files and local system artifacts

## Data Source & Compliance Note
This project uses the **Yelp Open Dataset** for academic and non-commercial analysis only. Raw dataset files and photos are intentionally excluded from this repository in accordance with the Yelp Dataset User Agreement.

## Limitations & Next Steps
- [Key data or modeling limitation]
- [Planned follow-up analysis or future work]

## Author & Acknowledgments
- **Author:** [Your Name]
- **Course / Program:** [Course or Institution]
- **Date:** [December 2026]
