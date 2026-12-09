# K-Means Clustering: Customer Market Segmentation

## Project Overview

This project uses **K-Means clustering** to identify distinct customer segments based on purchasing behavior, purchasing preferences, and demographic characteristics. Using household bath soap purchasing data, the analysis evaluates different segmentation approaches to determine which provides the most meaningful separation between customer groups.

The objective is to help a market research agency, CRISA, better understand its customers and develop more targeted marketing campaigns and promotional strategies.

## Business Questions

- Can customers be grouped into meaningful segments based on their purchasing behavior?
- Does purchasing behavior, purchasing preferences, or a combination of both produce the most effective customer segmentation?
- What is the optimal number of customer segments?
- How can customer segments be used to improve targeted marketing and promotional campaigns?

## Tools & Technologies

| Tool / Technology | Application |
|---|---|
| R | Data analysis and K-Means clustering |
| RStudio | Development environment |
| dplyr / tidyverse | Data preparation and manipulation |
| ggplot2 | Data visualization |
| GGally | Cluster centroid profile visualizations |
| recommenderlab | Supporting analytical package |

## Dataset

The analysis uses the `BathSoapHousehold` dataset from the `mlba` R package.

The dataset contains household-level information, including:

- **Demographics:** Gender, age, education, household size, and socioeconomic characteristics.
- **Purchasing Behavior:** Brand loyalty, transaction frequency, purchase volume, and total spending.
- **Purchasing Preferences:** Promotional purchasing patterns, price categories, and product preferences.

## Methodology

The project follows several steps to prepare the data, develop clustering models, and evaluate the resulting customer segments.

1. **Data Preparation:** Checked for missing values and addressed zero-coded demographic and purchasing fields using appropriate replacement values. Removed the member ID after assigning it as the row identifier.

2. **Data Standardization:** Normalized variables using scaling to ensure that differences in measurement units did not disproportionately influence the clustering results.

3. **Model Development:** Developed three separate K-Means models:
   - Purchase behavior only.
   - Basis of purchase only.
   - Combined purchase behavior and basis of purchase.

4. **Optimal Cluster Selection:** Evaluated cluster counts from 1 to 20 using within-cluster sum of squares and elbow plots. Selected five clusters based on the observed elbow and CRISA's preference for supporting two to five promotional campaigns.

5. **Cluster Evaluation:** Compared cluster sizes, within-cluster dispersion, centroid profiles, and distances between cluster centers to evaluate the separation and usefulness of each segmentation approach.

6. **Cluster Classification:** Developed a custom R function to assign observations to the nearest cluster centroid using squared Euclidean distance.

## Key Findings

- **Five clusters provided the most practical segmentation:** The elbow plots supported five clusters, aligning with CRISA's goal of managing no more than five promotional campaigns simultaneously.

- **Combined purchasing data produced the strongest segmentation:** Combining purchasing behavior and purchasing preferences resulted in more distinct separation between customer groups than either approach independently.

- **Customer groups demonstrated different purchasing patterns:** The five clusters varied in socioeconomic characteristics, brand loyalty, transaction frequency, spending behavior, and responsiveness to promotions.

- **Brand loyalty and promotional sensitivity differed across segments:** Some customer groups consistently purchased a limited number of brands, while others demonstrated greater brand variety and different promotional purchasing habits.

- **Targeted marketing opportunities emerged:** Identifying customer groups with different spending habits and promotional preferences provides opportunities to develop more focused marketing campaigns.

## Business Recommendations

The combined segmentation model provides CRISA with a more useful framework for understanding customer behavior and developing targeted promotional strategies.

For example, customers who demonstrate stronger responsiveness to promotions could be targeted with discounts and special offers, while customers who demonstrate stronger brand loyalty may respond better to brand-specific campaigns.

Using customer segmentation to guide marketing decisions can help businesses improve campaign targeting, reduce wasted promotional spending, and identify opportunities to increase customer engagement and sales.

## Repository Contents

| File | Description |
|---|---|
| `Code.Rmd` | R Markdown file containing data preparation, clustering models, visualizations, and analysis. |
| `HTML output.html` | Rendered HTML output containing the analysis and results. |

## Conclusion

This project demonstrates how unsupervised machine learning can be applied to a business problem to identify meaningful customer segments. By comparing three different K-Means approaches, the analysis identified combined purchasing behavior and purchasing preferences as the most useful segmentation strategy.

The findings demonstrate how data analytics can support more informed marketing decisions, improve customer targeting, and help businesses better understand purchasing behavior.
