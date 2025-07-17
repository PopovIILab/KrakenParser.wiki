Stacked Barplot and Streamgraph can be combined to provide the most comprehensive view on relative abundance across samples possible.

## Step 1: Create Stacked Barplot

> Detailed instructions can be found at [`Stacked Barplot API`](https://github.com/PopovIILab/KrakenParser/wiki/Stacked-Barplot-API) page

```python

df = pd.read_csv("demo_data/counts/csv_relabund/counts_species_2.csv")

kpstbar = kp.stacked_barplot(
    df,
    figsize=(12, 6),
    bar_width = 0.6,
    edge_linewidth = 0.6,
    cmap="tab20",
    xticks_fontsize=12,
    # To create combined figure it is VERY important to use `None` background_color
    background_color=None
    )

# Save the figure using `transparent=True`
kpstbar.savefig("kpstbar.png", transparent=True)
kpstbar.plotfig()
```

**Sample output:**

![kpstbar](https://github.com/user-attachments/assets/916b0164-28be-4f49-9634-707408487b85)

## Step 2: Create Streamgraph

> Detailed instructions can be found at [`Streamgraph API`](https://github.com/PopovIILab/KrakenParser/wiki/Streamgraph-API) page

```python

df = pd.read_csv("demo_data/counts/csv_relabund/counts_species_2.csv")

kpstream = kp.streamgraph(
    df,
    figsize=(12, 6),
    # To create combined figure it is VERY important adjust fill_alpha
    fill_alpha=0.2,
    edgecolor="black",
    edge_linewidth = 0.6,
    cmap="tab20",
    xticks_fontsize=12,
    # To create combined figure it is VERY important to use `None` background_color
    background_color=None
    )

# Save the figure using `transparent=True`
kpstream.savefig("kpstream.png", transparent=True)
kpstream.plotfig()
```

**Sample output:**

![kpstream_alpha](https://github.com/user-attachments/assets/403d732d-fb4e-4f39-851a-ef8456ccfef4)

## Step 3: Create combined figure

### With transparent background

```python
from PIL import Image

# Load both images as RGBA
bottom = Image.open("kpstream.png").convert("RGBA")
top    = Image.open("kpstbar.png").convert("RGBA")

# Paste the top image over the bottom using its own alpha channel
bottom.paste(top, (0, 0), top)

# Save &/or show
bottom.save("combined.png")
bottom.show()
```

**Sample output:**

![combined](https://github.com/user-attachments/assets/cd5463f2-143d-4042-a847-1d3db3b50eaf)

### With white background

```python
from PIL import Image

# Load both images as RGBA
bottom = Image.open("kpstream.png").convert("RGBA")
top    = Image.open("kpstbar.png").convert("RGBA")

# Paste the top image over the bottom using its own alpha channel
bottom.paste(top, (0, 0), top)

# Now flatten onto a white background
white_bg = Image.new("RGB", bottom.size, (255, 255, 255))
# Use alpha as mask
white_bg.paste(bottom, mask=bottom.split()[3])  

# Save &/or show
white_bg.save("combined_white.png")
white_bg.show()
```

**Sample output:**

![combined_white](https://github.com/user-attachments/assets/48b3f6e3-6dd5-4298-a793-23dcd549e90c)