# `Streamgraph` FUNCTION

This API provides a function to create a clustermap from `KrakenParser` relative abundance tables.

---

### PARAMETERS

| PARAMETER | DESCRIPTION |
|-----------|-------------|
| `df` | Input data as a pandas DataFrame <br>**TYPE**: `pd.DataFrame` |
| `metadata` | Optional DataFrame with sample metadata (must include 'Sample_id') <br>**TYPE**: `pd.DataFrame` |
| `metadata_group` | Column in `metadata` to group samples by for aggregation <br>**TYPE**: `str ` |
| `sample_order` | The order of columns (samples) <br>**TYPE**: `list ` |
| `clust_linewidths` | Width of clustermap lines<br>**TYPE**: `float`<br>**DEFAULT**: `0.5` |
| `clust_linecolor` | Outline color for clustermap<br>**TYPE**: `str`<br>**DEFAULT**: `"grey"` |
| `x_axis` | Column name in `df` to be used for the X-axis<br>**TYPE**: `str`<br>**DEFAULT**: `"Sample_id"` |
| `y_axis` | Column name in `df` to be used for the Y-axis<br>**TYPE**: `str`<br>**DEFAULT**: `"taxon"` |
| `figsize` | Size of the figure (width, height)<br>**TYPE**: `Tuple[int, int]`<br>**DEFAULT**: `(14, 7)` |
| `cmap` | Colormap name (e.g. `"tab20"`) or list of HEX colors for groups<br>**TYPE**: `str or List[str]`<br>**DEFAULT**: `"tab20"` |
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
| `xticks_rotation` | Rotation angle of x-axis tick labels<br>**TYPE**: `float`<br>**DEFAULT**: `0.0` |
| `xticks_ha` | Horizontal alignment of x-axis tick labels<br>**TYPE**: `str`<br>**DEFAULT**: `"center"` |
| `xticks_fontsize` | Font size of x-axis tick labels<br>**TYPE**: `float`<br>**DEFAULT**: `12.0` |
| `xticks_color` | Font color of x-axis tick labels<br>**TYPE**: `str`<br>**DEFAULT**: `"black"` |
| `xticks_weight` | Font weight of x-axis tick labels<br>**TYPE**: `str`<br>**DEFAULT**: `"normal"` |
| `xticks_style` | Font style of x-axis tick labels<br>**TYPE**: `str`<br>**DEFAULT**: `"normal"` |
| `yticks_rotation` | Rotation angle of y-axis tick labels<br>**TYPE**: `float`<br>**DEFAULT**: `0.0` |
| `yticks_ha` | Horizontal alignment of y-axis tick labels<br>**TYPE**: `str`<br>**DEFAULT**: `"left"` |
| `yticks_fontsize` | Font size of y-axis tick labels<br>**TYPE**: `float`<br>**DEFAULT**: `12.0` |
| `yticks_color` | Font color of y-axis tick labels<br>**TYPE**: `str`<br>**DEFAULT**: `"black"` |
| `yticks_weight` | Font weight of y-axis tick labels<br>**TYPE**: `str`<br>**DEFAULT**: `"normal"` |
| `yticks_style` | Font style of y-axis tick labels<br>**TYPE**: `str`<br>**DEFAULT**: `"normal"` |
| `legend_ title` | Legend title <br>**TYPE**: `str`<br>**DEFAULT**: `"Relative abundance (%)"` |
| `cbar_pos` | Manual legend box anchor <br>**TYPE**: `Tuple[float, float]`<br>**DEFAULT**: `(1.05, 1)` |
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

kpclust = kp.clustermap(
    df,
    xticks_rotation = 0,
    clust_linewidths = 0.75,
    clust_linecolor = "black",
    yticks_style = "italic",
    cmap = "Blues",
    figsize=(12, 8),
    )

# Show the figure
kpclust.plotfig()
```

**Sample output**:

![kpclust](https://github.com/user-attachments/assets/98a4d540-7c43-4802-8f77-277a5637a7a1)

To save the plot:

```python
kpclust.savefig("pic_name.png", dpi=600)
```

If rotated clustermap is needed:

```python
import krakenparser as kp
import pandas as pd

df = pd.read_csv("demo_data/counts/csv_relabund/counts_species_2.csv")

kpclust = kp.clustermap(
    df,
    x_axis = "taxon",
    y_axis = "Sample_id",
    xticks_rotation = 90.0,
    clust_linewidths = 0.75,
    clust_linecolor = "black",
    xticks_style = "italic",
    cmap = "Blues",
    figsize=(12, 8),
    )

# Show the figure
kpclust.plotfig()
```

**Sample output**:

![kpclust_rotated](https://github.com/user-attachments/assets/3a5d86ca-ced4-41f8-bc09-4033f6b21b0d)

To save the plot:

```python
kpclust.savefig("pic_name.png", dpi=600)
```