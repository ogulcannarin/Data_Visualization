# 📊 Data Visualization Guide

Four approaches to presenting data for decision-making: visual storytelling, interactive dashboards, live charts, and large-scale visualization.

## Contents

- [Storytelling with Data](#1-storytelling-with-data)
- [Interactive Dashboards](#2-interactive-dashboards)
- [Real-Time Visualization](#3-real-time-visualization)
- [Large-Scale Data Visualization](#4-large-scale-data-visualization)

## 1. Storytelling with Data

A visual should help the reader answer a question and act on the answer. Give each chart a clear message and use the visual evidence to support it.

| Element | Generic treatment | More informative treatment |
| --- | --- | --- |
| Title | Age distribution | Players under 25 score 67% of the goals |
| Annotation | Pass completion rates | Pass completion drops from 78% to 61% after the 60th minute |
| Color | Every bar has the same color | Highlight the relevant bar and use gray for the others |

### Four principles

1. **Data-to-ink ratio** — Remove unnecessary gridlines, decoration, and colors that do not encode information.
2. **One focal point** — Use one accent color for the result that needs attention.
3. **Lead with the finding** — State the takeaway in the title and show the evidence in the chart.
4. **Question, finding, action** — Ask why the team is losing, show the drop in pass completion after 60 minutes, then explain how that evidence informs conditioning decisions.

### Chart selection

| Chart | Use | Practical consideration |
| --- | --- | --- |
| Pie chart | Part-to-whole relationships | Switch to a bar chart for six or more slices |
| Line chart | Trends and time series | Preserve the meaning of the x-axis order |
| Scatter plot | Relationships between two variables | Use transparency when points overlap |
| Heatmap | Matrix relationships and correlations | Use a color-accessible palette |
| 3D chart | Data with a meaningful third spatial dimension | Prefer 2D for accurate comparisons of ordinary chart values |

## 2. Interactive Dashboards

An interactive dashboard lets users investigate the data by changing filters. Start with the main question to avoid crowding a screen with charts.

| Layer | Purpose | Example |
| --- | --- | --- |
| Overview | Key values at a glance | Player count, average overall rating, and average pace |
| Main chart | Comparison, trend, or pattern | Scatter plot or bar chart |
| Detail | Inspect the filtered records | Sortable drill-down table |

### Tool comparison

| Tool | Use | Strength | Trade-off |
| --- | --- | --- | --- |
| Streamlit | Rapid prototyping | Build a dashboard directly in Python | Less control over large production apps |
| Plotly Dash | Production dashboards | React-based rendering and fine-grained callbacks | Steeper learning curve |
| Power BI | Business analytics | Low-code visual workflow | Customization and licensing constraints |
| Tableau | Data exploration | Drag-and-drop chart design | Licensing and Python integration overhead |

### Streamlit example

This fragment assumes that the app has already produced a filtered player DataFrame.

```python
import streamlit as st
import plotly.express as px

# Sidebar filters
age     = st.slider("Age range", 16, 45, (20, 28))
overall = st.slider("Min. Overall", 60, 99, 75)

# KPI cards
c1, c2, c3 = st.columns(3)
c1.metric("Players", len(filtered))
c2.metric("Mean overall",  f"{filtered['overall'].mean():.1f}")
c3.metric("Mean pace",      f"{filtered['pace'].mean():.1f}")

# Main chart and drill-down table
st.plotly_chart(px.scatter(filtered, x='pace', y='shooting'))
st.dataframe(filtered.sort_values('overall', ascending=False))
```

## 3. Real-Time Visualization

Live charts answer what is happening now. For example, a football analyst can monitor player positions while a match is still in progress.

**Data path** — YOLOv8 detections → JSON coordinates → WebSocket → Streamlit `st.empty()` → live chart.

- **Data source** — Cameras, sensors, APIs, and IoT devices supply events. YOLOv8 can extract player coordinates from video frames.
- **Transport** — A persistent, bidirectional WebSocket carries updates without opening a new connection for every message.
- **Rendering** — Streamlit uses a placeholder created with `st.empty()` to update the figure in place.

### WebSocket server at about 30 FPS

This example assumes `positions_df` contains `track_id`, `x`, and `y`.

```python
import asyncio, websockets, json

async def stream_positions(websocket):
    for row in positions_df.itertuples():
        await websocket.send(json.dumps({
            'track_id': row.track_id,
            'x': row.x,
            'y': row.y
        }))
        await asyncio.sleep(0.033)   # 30 FPS

async def main():
    async with websockets.serve(stream_positions, 'localhost', 8765):
        await asyncio.Future()

asyncio.run(main())
```

Throttle visual updates when rendering cannot keep up with incoming events. Keep a bounded position history, such as the last N frames, to control memory use.

## 4. Large-Scale Data Visualization

When millions of points overlap, individual marks can obscure the distribution. Choose an aggregation or rendering approach based on the amount of data and the visual task.

| Data size | Method | Tool |
| --- | --- | --- |
| Below 100K | Draw points directly | Matplotlib or Plotly |
| 100K–500K | Alpha blending | Matplotlib |
| 500K–2M | Hexagonal aggregation | Matplotlib |
| 2M–1B | Pixel-level aggregation | Datashader |
| 1B+ | Lazy or out-of-core computation | Vaex |
| Any scale | Columnar storage | Parquet |

These ranges are illustrative and depend on the hardware, dataset, and plot.

### Alpha blending

```python
# For 100K–500K points
import matplotlib.pyplot as plt

fig, ax = plt.subplots(figsize=(12, 8))
ax.scatter(df['x'], df['y'],
           alpha=0.03,   # Overlapping points appear darker
           s=1,
           color='#00BFFF')
ax.set_facecolor('#0a0a2e')
plt.savefig('outputs/alpha_blend.png', dpi=150)
```

### Hexbinning

```python
# For 500K–2M points
fig, ax = plt.subplots(figsize=(12, 8))
hb = ax.hexbin(df['x'], df['y'],
               gridsize=40,       # Bin resolution
               cmap='YlOrRd',     # Yellow for low counts, red for high counts
               mincnt=1)
plt.colorbar(hb, label='Density')
plt.savefig('outputs/hexbin.png', dpi=150)
```

### Datashader

```python
# For 2M–1B points
import datashader as ds
import datashader.transfer_functions as tf
from colorcet import fire

cvs     = ds.Canvas(plot_width=1200, plot_height=800,
                    x_range=(0, 105), y_range=(0, 68))
aggregate = cvs.points(df, 'x', 'y', ds.count())
image  = tf.shade(aggregate, cmap=fire, how='log')
tf.set_background(image, 'black').to_pil().save('outputs/density.png')
```

### Vaex

```python
# For 1B+ records
import vaex

df = vaex.open('data/match_events.parquet')  # Opens the dataset without reading it all into RAM
print(f"Total records: {len(df):,}")          # → 4,200,000

# Lazy evaluation — Compute results when requested
summary = df[df.event_type == 'pass'].groupby('team_id', agg={
    'pass_count': vaex.agg.count(),
    'success_rate':     vaex.agg.mean('pass_success')
})
print(summary.to_pandas_df())
```

### File format comparison

| Format | Illustrative read time per 100 MB | Disk footprint | Human-readable |
| --- | --- | --- | --- |
| CSV | ~12 s | Large | Yes |
| Parquet | ~1.2 s | 60–80% smaller in the example comparison | No |
| Feather | ~0.8 s | Medium | No |

These example timings vary with compression, hardware, and the data. Columnar Parquet can reduce loading time and disk use in analytical workloads.

## Technology

| Layer | Tools |
| --- | --- |
| Data processing | pandas, NumPy, Vaex |
| Static charts | Matplotlib, seaborn |
| Interactive charts | Plotly, Streamlit, Dash |
| Real-time charts | YOLOv8, WebSocket, OpenCV |
| Large-scale data | Datashader, Parquet |
