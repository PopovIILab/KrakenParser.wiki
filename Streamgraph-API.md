# `Streamgraph` FUNCTION

This API provides a function to create a streamgraph from `KrakenParser` relative abundance tables.

---

### PARAMETERS

| PARAMETER | DESCRIPTION |
|-----------|-------------|
| `df` | Input data as a pandas DataFrame <br>**TYPE**: `pd.DataFrame` |
| `metadata` | Optional DataFrame with sample metadata (must include 'Sample_id') <br>**TYPE**: `pd.DataFrame` |
| `metadata_group` | Column in `metadata` to group samples by for aggregation <br>**TYPE**: `str ` |
| `sample_order` | The order of columns (samples) <br>**TYPE**: `list ` |
| `figsize` | Size of the figure (width, height)<br>**TYPE**: `Tuple[int, int]`<br>**DEFAULT**: `(14, 7)` |
| `cmap` | Colormap name (e.g. `"tab20"`) or list of HEX colors for groups<br>**TYPE**: `str or List[str]`<br>**DEFAULT**: `"tab20"` |
| `bar_width` | Width parameter for bars<br>**TYPE**: `float`<br>**DEFAULT**: `0.6` |
| `fill_alpha` | Transparency of the filled area<br>**TYPE**: `float`<br>**DEFAULT**: `1.0` |
| `edgecolor` | Outline color for each stacked area (group layer)<br>**TYPE**: `str or None`<br>**DEFAULT**: `None` |
| `edge_linewidth` | Width of group layer outlines<br>**TYPE**: `float`<br>**DEFAULT**: `0.3` |
| `title` | Plot title<br>**TYPE**: `str or None`<br>**DEFAULT**: `None` |
| `title_fontsize` | Font size of the title<br>**TYPE**: `float`<br>**DEFAULT**: `16.0` |
| `title_color` | Font color of the title<br>**TYPE**: `str`<br>**DEFAULT**: `"black"` |
| `title_weight` | Font weight of the title<br>**TYPE**: `str`<br>**DEFAULT**: `"normal"` |
| `title_style` | Font style of the title<br>**TYPE**: `str`<br>**DEFAULT**: `"normal"` |
| `xlabel` | Label for the x-axis<br>**TYPE**: `str`<br>**DEFAULT**: `"Samples"` |
| `xlabel_fontsize` | Font size for x-axis label<br>**TYPE**: `float`<br>**DEFAULT**: `12.0` |
| `xlabel_color` | Font color of x-axis label<br>**TYPE**: `str`<br>**DEFAULT**: `"black"` |
| `xlabel_weight` | Font weight of x-axis label<br>**TYPE**: `str`<br>**DEFAULT**: `"normal"` |
| `xlabel_style` | Font style of x-axis label<br>**TYPE**: `str`<br>**DEFAULT**: `"normal"` |
| `ylabel` | Label for the y-axis<br>**TYPE**: `str`<br>**DEFAULT**: `"Total Completeness"` |
| `ylabel_fontsize` | Font size for y-axis label<br>**TYPE**: `float`<br>**DEFAULT**: `12.0` |
| `ylabel_color` | Font color of y-axis label<br>**TYPE**: `str`<br>**DEFAULT**: `"black"` |
| `ylabel_weight` | Font weight of y-axis label<br>**TYPE**: `str`<br>**DEFAULT**: `"normal"` |
| `ylabel_style` | Font style of y-axis label<br>**TYPE**: `str`<br>**DEFAULT**: `"normal"` |
| `xticks_rotation` | Rotation angle of x-axis tick labels<br>**TYPE**: `float`<br>**DEFAULT**: `45.0` |
| `xticks_ha` | Horizontal alignment of x-axis tick labels<br>**TYPE**: `str`<br>**DEFAULT**: `"center"` |
| `xticks_fontsize` | Font size of x-axis tick labels<br>**TYPE**: `float`<br>**DEFAULT**: `12.0` |
| `xticks_color` | Font color of x-axis tick labels<br>**TYPE**: `str`<br>**DEFAULT**: `"black"` |
| `xticks_weight` | Font weight of x-axis tick labels<br>**TYPE**: `str`<br>**DEFAULT**: `"normal"` |
| `xticks_style` | Font style of x-axis tick labels<br>**TYPE**: `str`<br>**DEFAULT**: `"normal"` |
| `grid` | Whether to show grid lines<br>**TYPE**: `bool`<br>**DEFAULT**: `True` |
| `grid_linestyle` | Grid line style (e.g. `"--"`)<br>**TYPE**: `str`<br>**DEFAULT**: `"--"` |
| `grid_alpha` | Transparency of grid lines<br>**TYPE**: `float`<br>**DEFAULT**: `0.7` |
| `legend_fontsize` | Font size of legend labels<br>**TYPE**: `float`<br>**DEFAULT**: `9.0` |
| `legend_fontstyle ` | Font style of the legend<br>**TYPE**: `str `<br>**DEFAULT**: `"italic"` |
| `legend_loc` | Legend position keyword <br>**TYPE**: `str`<br>**DEFAULT**: `"upper left"` |
| `legend_bbox` | Manual legend box anchor <br>**TYPE**: `Tuple[float, float]`<br>**DEFAULT**: `(1.05, 1)` |
| `show_legend` | Whether to display legend<br>**TYPE**: `bool`<br>**DEFAULT**: `True` |
| `background_color` | Background color of the figure<br>**TYPE**: `str or None`<br>**DEFAULT**: `None` |

---

### RETURNS

Returns an object with:  
- `fig`: the Matplotlib figure  
- `ax`: the Matplotlib axis  

The object includes `.plotfig()` and `.savefig()` methods for visualization or export.

---

## USAGE EXAMPLE

> Where to get demo data? [Here](https://github.com/PopovIILab/KrakenParser/wiki)

```python
import krakenparser as kp
import pandas as pd

df = pd.read_csv("demo_data/counts/csv_relabund/counts_species_2.csv")

kpstream = kp.streamgraph(
    df,
    figsize=(12, 6),
    edgecolor="black",
    edge_linewidth = 0.6,
    cmap="tab20",
    xticks_fontsize=12,
    background_color=None
    )

# Show the figure
kpstream.plotfig()
```

**Sample output**:

![kpstream](https://github.com/user-attachments/assets/8fc09fdb-e397-4c39-9290-ad11da5335a8)

To save the plot:

```python
kpstream.savefig("pic_name.png", dpi=600)
```