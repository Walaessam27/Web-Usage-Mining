# Web Usage Mining: Discovering User Behavior and Navigation Patterns

Data Mining course project, Master of Artificial Intelligence, An-Najah National University.

## Overview
This project mines the **MSWeb (Anonymous Microsoft Web Data)** logs: one week of visits to www.microsoft.com in February 1998. It finds navigation patterns, groups users by behavior and visualizes the relationships between pages.

## Pipeline
1. **Preprocessing:** parse the DST file, clean records, build one transaction per user, assign pages to categories with keyword rules.
2. **Association rules:** Apriori and FP-Growth (min support 0.01, min confidence 0.2), evaluated with support, confidence, lift, leverage and conviction.
3. **Clustering:** K-Means (K = 4) and DBSCAN on behavioral features.
4. **Knowledge discovery:** per-cluster rules, outlier users and navigation graphs.

## Key Results
- 32,711 users and 294 pages.
- 197 frequent itemsets and 358 rules with both algorithms.
- Strongest page rules reach a lift of about 18.4.
- DBSCAN marked 243 users as outliers (it formed 51 clusters).

| Cluster | Share of users | Avg. pages | Profile |
|---|---|---|---|
| 0 | 20.1% | 2.28 | Technical seekers |
| 1 | 50.1% | 1.61 | Casual visitors |
| 2 | 23.4% | 4.86 | Explorers |
| 3 | 6.3% | 9.69 | Heavy users |

![Global navigation graph](Results/global_navigation_graph.png)

## How to Run
1. Install the dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn mlxtend networkx
   ```
2. Get `anonymous-msweb.data` (available from the UCI Machine Learning Repository).
3. Open the notebook in Google Colab or Jupyter and set `file_path` to the data file. Outside Colab, remove the Google Drive mount lines.
4. Run all cells.

## Limitations
- The data has no timestamps, so graph arrows show association, not click order.
- Keyword-based categories may misclassify some pages.
- K = 4 was chosen for interpretability; it does not have the highest silhouette score.

## Author
Walaa Issam Ashqar
