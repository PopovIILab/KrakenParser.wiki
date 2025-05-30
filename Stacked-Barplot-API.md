# `Stacked Barplot` FUNCTION

This API provides a function to create a stacked bar plot from `KrakenParser` relative abundance tables.

---

### PARAMETERS

| PARAMETER | DESCRIPTION |
|-----------|-------------|
| `df` | Input data as a pandas DataFrame <br>**TYPE**: `pd.DataFrame` |
| `metadata` | Optional DataFrame with sample metadata (must include 'Sample_id') <br>**TYPE**: `pd.DataFrame` |
| `metadata_group` | Column in `metadata` to group samples by for aggregation <br>**TYPE**: `str ` |
| `sample_order` | The order of columns (samples) <br>**TYPE**: `list ` |
| `figsize` | Size of the figure (width, height)<br>**TYPE**: `Tuple[int, int]`<br>**DEFAULT**: `(14, 7)` |
| `cmap` | Colormap name (e.g. `"tab20"`) or list of HEX colors for pathway groups<br>**TYPE**: `str or List[str]`<br>**DEFAULT**: `"tab20"` |
| `bar_width` | Width parameter for bars<br>**TYPE**: `float`<br>**DEFAULT**: `0.6` |
| `edgecolor` | Color of the edges around each stacked area<br>**TYPE**: `str`<br>**DEFAULT**: `"black"` |
| `edge_linewidth` | Line width of group borders in each stacked bar<br>**TYPE**: `float`<br>**DEFAULT**: `0.3` |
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
| `grid_linestyle` | Line style for the grid (e.g. `"--"`)<br>**TYPE**: `str`<br>**DEFAULT**: `"--"` |
| `grid_alpha` | Transparency of grid lines<br>**TYPE**: `float`<br>**DEFAULT**: `0.7` |
| `legend_fontsize` | Font size of the legend<br>**TYPE**: `float`<br>**DEFAULT**: `9.0` |
| `legend_fontstyle ` | Font style of the legend<br>**TYPE**: `str `<br>**DEFAULT**: `"italic"` |
| `legend_loc` | Location of the legend<br>**TYPE**: `str`<br>**DEFAULT**: `"upper left"` |
| `legend_bbox` | Manual anchor for legend box<br>**TYPE**: `Tuple[float, float]`<br>**DEFAULT**: `(1.05, 1)` |
| `show_legend` | Whether to display legend<br>**TYPE**: `bool`<br>**DEFAULT**: `True` |
| `background_color` | Background color of the figure<br>**TYPE**: `str or None`<br>**DEFAULT**: `None` |

---

### RETURNS

Returns an object with:  
- `fig`: the Matplotlib figure  
- `ax`: the Matplotlib axis  

The object includes `.plotfig()` and `.savefig()` methods for convenience.

---

## USAGE EXAMPLE

> Where to get demo data? [Here](https://github.com/PopovIILab/KrakenParser/wiki)

```python
import krakenparser as kp
import pandas as pd

df = pd.read_csv("demo_data/counts/csv_relabund/counts_species_2.csv")

kpstbar = kp.stacked_barplot(
    df,
    figsize=(12, 6),
    bar_width = 0.6,
    edge_linewidth = 0.6,
    cmap="tab20",
    xticks_fontsize=12,
    background_color=None
    )

# Show the figure
kpstbar.plotfig()
```

**Sample output**:

![kpstbar](https://github.com/user-attachments/assets/916b0164-28be-4f49-9634-707408487b85)

To save the plot:

```python
kpstbar.savefig("pic_name.png", dpi=600)
```