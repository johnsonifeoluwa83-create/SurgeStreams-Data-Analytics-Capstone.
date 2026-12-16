# SurgeStreams Contact Segmentation

## Project Overview

This project was completed as part of a Riipen capstone in collaboration with SurgeStreams, a technology advisory firm.

The goal was to analyse companies in the U.S. space industry, identify meaningful business segments, and help SurgeStreams better understand the companies represented in its contact network.

Our team analysed 11,948 companies and used K-Means clustering to identify seven distinct business segments. The findings were presented through an interactive Power BI dashboard and a set of business recommendations.

## Project Objectives

- Understand what companies in the U.S. space industry sell and who they sell to.
- Identify meaningful company segments using clustering.
- Examine how SurgeStreams' existing contact network is distributed across the segments.
- Identify potential opportunities for matching SurgeStreams' services to these segments.

## Tools and Technologies

- Python
- Pandas and NumPy
- Scikit-learn
- K-Means Clustering
- Matplotlib
- Power BI
- DAX
- Jupyter Notebook

## Methodology

1. Data preparation and cleaning.
2. Grouping 21 sales categories into six broader interest groups.
3. Feature engineering and standardisation.
4. K-Means clustering and evaluation using the elbow method and silhouette score.
5. Development of an interactive Power BI dashboard.
6. Interpretation of results and business recommendations.

## Key Findings

- 11,948 companies were successfully segmented.
- Seven distinct business segments were identified.
- The seven-cluster solution achieved a silhouette score of 0.352.
- Materials & Parts was the most common main interest.
- Prime Supply Chain Hardware Suppliers represented the largest segment.

## My Contributions

I contributed to the different stages of the project, including:

- Data cleaning and preparation.
- Python analysis and K-Means clustering.
- Power BI dashboard development.
- Report writing and documentation.
- Presentation of findings and business recommendations.

## Project Limitations

The analysis used company-level information as a proxy for individual contact interests. Some records were unclassified, and not all companies had sufficient information for clustering. Service recommendations should therefore be validated with SurgeStreams before implementation.

## Repository Structure

- `dashboard/` – Power BI dashboard documentation.
- `docs/` – Project methodology and findings.
- `notebooks/` – Python notebook documentation.
- `reports/` – Project report documentation.
- `sql/` – SQL documentation.
- `visuals/` – Approved project visuals.

## Acknowledgement

This project was completed by Team 4 in collaboration with SurgeStreams through Riipen.

*Please note: Client data and restricted information are not included in this public repository.*
