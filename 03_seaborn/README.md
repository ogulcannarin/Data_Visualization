# ⚽ FIFA 23 Statistical Visualization with Seaborn

This project uses Seaborn to explore FIFA 23 player data. It progresses from correlation and distribution plots to regression, categorical comparisons, pivot heatmaps, and clustering.

## Correlation overview

The heatmap shows how player attributes such as age, ball control, and pace are related.

![Correlation heatmap](outputs/gallery/01_correlation_heatmap.png)

## Project layout

| Directory | Example | Purpose |
| --- | --- | --- |
| `data/` | `player_stats.csv` | Data for more than 19,000 players |
| `01-correlation-analysis/` | `korelasyon_haritasi.py` | Correlation heatmap |
| `02-basic-distributions/` | `dagilim_ve_frekans.py` | Scatter, joint, violin, and count plots |
| `03-statistical-analysis/` | `regresyon_ve_matris_izgara.py` | Linear regression plots and pairwise relationships |
| `04-categorical-analysis/` | `kategorik_kiyaslama_ve_trend.py` | Bar and point plots |
| `05-advanced-techniques/` | `pivot_matris_ve_isaretleme.py` | Pivot heatmaps and annotations |
| `outputs/gallery/` | — | Generated figures |

## Gallery

### Distribution and density

| Scatter plot by age group | Hexbin joint plot |
| :---: | :---: |
| ![Scatter](outputs/gallery/02_scatter_age_hue.png) | ![Joint](outputs/gallery/03_joint_plot_hex.png) |

| Violin plot of skills | Count plot of age |
| :---: | :---: |
| ![Violin](outputs/gallery/04_violin_distribution.png) | ![Count](outputs/gallery/05_count_plot_age.png) |

### Statistical relationships and regression

| Linear regression | Kernel density estimate |
| :---: | :---: |
| ![Regression](outputs/gallery/06_regression_analysis.png) | ![Density](outputs/gallery/12_density_kde.png) |

![Pair plot matrix](outputs/gallery/07_pair_plot_matrix.png)

### Categorical comparisons

| Average skills by country | Changes in skill ratings | Age group distributions |
| :---: | :---: | :---: |
| ![Bar plot](outputs/gallery/09_bar_plot.png) | ![Point plot](outputs/gallery/10_point_plot.png) | ![Facet grid](outputs/gallery/11_facet_grid.png) |

### Advanced analysis

| Country and age pivot heatmap | Annotated point | Cluster map |
| :---: | :---: | :---: |
| ![Pivot heatmap](outputs/gallery/13_pivot_heatmap.png) | ![Annotation](outputs/gallery/14_annotation.png) | ![Cluster map](outputs/gallery/15_cluster_map.png) |

## Run an example

From the `03_seaborn/` directory:

```bash
pip install pandas seaborn matplotlib numpy
python 01-correlation-analysis/korelasyon_haritasi.py
```

## Findings

- `ball_control` and `dribbling` had a correlation of 0.95.
- Age and `pace` had a correlation of −0.31.
- Height was weakly negatively associated with dribbling.
