# KrakenParser Usage Guide

## INSTALLATION

```bash
conda create -n krakenparser pip -y
conda activate krakenparser
pip install krakenparser
```

## HELP

```
! KrakenParser -h
```

```
Usage: KrakenParser [OPTIONS] COMMAND [ARGS]...                                
                                                                                
 KrakenParser: Convert Kraken2 Reports to CSV and analyze microbial diversity.  
                                                                                
 To execute the full pipeline automatically, just use the global options.       
                                                                                
 Alternatively, you can run specific parts of the pipeline manually in the      
 following order:                                                               
                                                                                
 mpa ➔ combine ➔ split ➔ process ➔ csv ➔ relabund ➔ diversity                   
                                                                                
 Each step behaves as an independent tool. Type 'krakenparser <command> --help' 
 to see options for a specific step.                                            
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ --input       -i               PATH     Directory containing Kraken2 report  │
│                                         files.                               │
│ --output      -o               PATH     Output directory.                    │
│ --viruses     -viruses                  Extract only VIRUSES domain taxa in  │
│                                         the pipeline.                        │
│ --bacteria    -bacteria                 Extract only BACTERIA domain taxa in │
│                                         the pipeline.                        │
│ --fungi       -fungi                    Extract only FUNGI kingdom taxa in   │
│                                         the pipeline.                        │
│ --archaea     -archaea                  Extract only ARCHAEA domain taxa in  │
│                                         the pipeline.                        │
│ --keep-human  -keep-human               Do not filter human-related taxa.    │
│ --version     -V                        Show version and exit.               │
│ --depth       -d               INTEGER  Rarefaction depth for β-diversity.   │
│                                         [default: 1000]                      │
│ --seed        -s               INTEGER  Random seed for reproducible         │
│                                         rarefaction.                         │
│ --overwrite   -overwrite                Overwrite the output directory if it │
│                                         already exists.                      │
│ --help        -h                        Show this message and exit.          │
╰──────────────────────────────────────────────────────────────────────────────╯
╭─ Advanced (Step-by-step pipeline control) ───────────────────────────────────╮
│ mpa        Convert a Kraken2 report to MetaPhlAn (MPA) format.               │
│ combine    Combine MPA files into a single tab-delimited table.              │
│ split      Split a combined MPA table into per-rank TXT files.               │
│ process    Reads a source file, processes its first line, modifies taxa      │
│            names in a destination file, and updates it.                      │
│ csv        Reads a TXT file, reorganizes the data, and converts it into a    │
│            CSV file.                                                         │
│ relabund   Calculates taxa relative abundance and saves it to a CSV file.    │
│ diversity  Calculate α & β-diversities for microbial communities.            │
╰──────────────────────────────────────────────────────────────────────────────╯
```

## COMPLETE PIPELINE USAGE EXAMPLE

First, download the demo data

**_Input_**

```
! wget https://github.com/PopovIILab/KrakenParser/raw/refs/heads/dev/demo_data.zip && \
    unzip demo_data.zip && rm -rf demo_data.zip
```

Then run `KrakenParser`

**_Input_**

```
! KrakenParser -i demo_data/kreports/ -o results
```

The resulted output files:

```
results/
├─ counts/
│  ├─ counts_species.csv
│  ├─ counts_genus.csv
│  ├─ ...
│  └─ counts_phylum.csv
├─ rel_abund/
│  ├─ ra_species.csv
│  ├─ ra_genus.csv
│  ├─ ...
│  └─ ra_phylum.csv
├─ diversity/
│  ├─ alpha_div.csv
│  ├─ beta_div_bray.csv
│  └─ beta_div_jaccard.csv
├─ intermediate/
│  ├─ mpa/
│  │  ├─ {sample}.txt
│  │  ├─ ...
│  ├─ COMBINED.txt
│  └─ txt/
│     ├─ counts_species.txt
│     ├─ counts_genus.txt
│     ├─ ...
│     └─ counts_phylum.txt
└─ krakenparser.log
```

Then group low abundant (<4.0%) taxa on species level

```
! KrakenParser relabund -i results/counts/counts_species.csv -o results/rel_abund/ra_species_4.csv -O 4
```

The resulted `results/rel_abund/ra_species_4.csv ` file:

```
Sample_id,taxon,rel_abund_perc
Sample_id,taxon,rel_abund_perc
X1,Other (<4.0%),42.686249843331495
X1,Escherichia coli,12.75490546506176
X1,Haemophilus ducreyi,10.075525825933164
X1,Salmonella enterica,9.632211973651838
X1,Staphylococcus aureus,8.720517307808358
X1,Klebsiella pneumoniae,7.072132502100518
X1,Bacteroides fragilis,4.549653472470442
X1,Morganella morganii,4.508803609642424
X2,Other (<4.0%),46.04232622442552
X2,Morganella morganii,16.5117268346954
X2,Escherichia coli,15.349350872456869
X2,Salmonella enterica,10.345628717042564
X2,Klebsiella pneumoniae,7.063587503374482
X2,Haemophilus ducreyi,4.68737984800517
...
X8,Bartonella krasnovii,25.39596964453076
X8,Pediococcus pentosaceus,9.254716232772273
X8,Latilactobacillus sakei,8.688709539996534
X8,Staphylococcus aureus,7.8557850790470285
X8,Bacteroides fragilis,5.997643719867084
X8,Escherichia coli,5.454406567029118
X8,Haemophilus ducreyi,5.004744878322517
X9,Other (<4.0%),46.9787738378817
X9,Escherichia coli,18.22909641989718
X9,Salmonella enterica,10.944105961952845
X9,Klebsiella pneumoniae,9.848017408277853
X9,Staphylococcus aureus,7.364958937831675
X9,Haemophilus ducreyi,6.635047434158754
```

This file will be used as the input in all the visualization APIs documentation later on