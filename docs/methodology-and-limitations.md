# Methodology and analytical notes

## Data and preparation
The project workbook contained three linked sheets: Companies (14,855 rows), Sells (36,981 rows), and Buys (19,930 rows). The sheets were linked using the company identifier (UEI).

The Sells sheet contained 21 detailed categories. These were grouped into six broader interest groups. The 5,971 records labelled Unclassified were excluded from the interest-profile calculations. For each company, the team calculated the share of sales records in each interest group and the share sold to the U.S. government.

Company details were joined to the profiles. The final clustering population contained 11,948 companies with at least one classified sales record. Blank contract, subcontract, and research-funding values were treated as zero based on the data notes. A small number of negative subcontract values considered data errors were also set to zero. Dollar values were log-transformed and all variables standardized.

## Clustering features
Eleven variables were used:
- Six sales-interest shares
- Share of sales to the U.S. government
- Government contract value
- Subcontract value from prime contractors
- SBIR research funding
- Number of prime contractors supplied

Personal contact details were not used as clustering variables. Contact-list company indicators were used after clustering to understand the distribution of represented companies.

## Selecting seven clusters
The team compared two to ten clusters using inertia (elbow method) and silhouette score. Neither metric alone gave a definitive optimum. The seven-cluster solution was selected because it was the smallest compared solution in which each major interest had a clear segment and the prime-supply-chain hardware group remained distinct. The silhouette score at seven clusters was 0.352, indicating moderate separation rather than perfect separation.

## Interpretation and limitations
Segments summarize patterns in company-level features; they should not be treated as definitive identities. A contact's interests were proxied by the company they work for. Some sales records were unclassified, some companies could not be clustered, subcontract values had known reliability concerns, and repeated company records could cause overlap between segments. Service-to-segment matches are recommendations that require client validation.

## Source
Summarized from the Team 4 SurgeStreams Contact Segmentation Final Report and Final Presentation.
