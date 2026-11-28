# ⚽ FIFA 23 Interactive Visualization with Plotly

This portfolio uses Plotly to explore FIFA 23 player data. It covers basic comparisons, distributions, statistical charts, geospatial and 3D views, and a final dashboard.

## 1. Basic analysis

Radar charts compare player skills such as ball control and dribbling. Line and scatter charts show trends and relationships in player ratings.

| Example output |
| :---: |
| ![Radar plot](01-basic-analysis/Ekran%20görüntüsü%202026-02-20%20155714.png) |
| ![Line chart](01-basic-analysis/Ekran%20görüntüsü%202026-02-20%20155740.png) |
| ![Scatter plot](01-basic-analysis/Ekran%20görüntüsü%202026-02-20%20155805.png) |

## 2. Validation and distribution

A bubble chart shows how height, weight, and skill relate. A histogram displays the distribution of player ages.

| Example output |
| :---: |
| ![Bubble Chart](02-validation-and-distribution/Ekran%20görüntüsü%202026-02-20%20160053.png) |
| ![Histogram](02-validation-and-distribution/Ekran%20görüntüsü%202026-02-20%20160116.png) |

## 3. Statistical visualization

Box plots show quartiles, spread, and unusual skill ratings by age group. A word cloud shows the relative frequency of nationalities in the dataset.

| Example output |
| :---: |
| ![Box Plot](03-statistical-visualization/Ekran%20görüntüsü%202026-02-20%20160410.png) |
| ![Word Cloud](03-statistical-visualization/Ekran%20görüntüsü%202026-02-20%20160428.png) |

## 4. Advanced analysis

An interactive 3D scatter plot compares height, weight, and skill. A choropleth shows the distribution of players by country.

| Example output |
| :---: |
| ![3D analysis](04-advanced-analysis/Ekran%20görüntüsü%202026-02-20%20160753.png) |
| ![World map](04-advanced-analysis/Ekran%20görüntüsü%202026-02-20%20160919.png) |

## 5. Master dashboard

The final report combines bar, pie, map, and 3D charts in one Plotly subplot layout.

| Example output |
| :---: |
| ![Master Dashboard](05_Master_Dashboard/Ekran%20görüntüsü%202026-02-20%20161130.png) |

## Run an example

From the `04_plotly/` directory:

```bash
pip install pandas plotly wordcloud matplotlib
python 05_Master_Dashboard/final_football_dashboard.py
```

Interactive HTML output can be shared for viewing in a browser. Readers can zoom, inspect individual points, and rotate 3D plots.

*Prepared by Hilmi Kılavuz / KARAYERİN OLSUN.*
