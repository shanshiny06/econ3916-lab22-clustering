# econ3916-lab22-clustering
# Clustering Economies with K-Means

## Objective
I grouped countries by their development indicators with K-Means and checked how well those groups match the World Bank's income classifications.

## Methodology
- I downloaded 10 World Bank development indicators and kept [YOUR VALUE] countries. [YOUR VALUE]% of the Gini values were missing, so I filled them with the median.
- I standardized all 10 indicators so that each one carried equal weight in the distance calculations.
- I fitted K-Means with K=4, which gave clusters of [YOUR VALUE] countries.
- I compared K from 2 to 10 using the silhouette score to see whether K=4 was a good choice.
- I reduced the data to two principal components and plotted the clusters on them.
- I compared my clusters with the World Bank's income groups.
- I wrote my own prompt asking an AI for a function that chooses K by silhouette score. I refined it over [YOUR VALUE] rounds and checked its output against my own numbers.

## Key Findings
- With K=4, the clusters contained [YOUR VALUE] countries.
- The silhouette score was highest at K=[YOUR VALUE] ([YOUR VALUE]), compared with [YOUR VALUE] at K=4.
- The first two principal components keep [YOUR VALUE]% of the variance, so the 2D plot shows [most / some / only part] of the structure in the data.
- Compared with the World Bank's income groups: [YOUR RESULT]
- When I checked the AI-generated function against my own numbers: [YOUR RESULT]
