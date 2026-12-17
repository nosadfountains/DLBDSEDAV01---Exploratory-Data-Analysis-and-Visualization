# Improving a data visualisation by telling a data story: The example of the Living Planet Index

This repository contains the code for my written assignment in the course DLBDSEDAV01.

- `notebooks/01_baseline.ipynb`: checks, data preparation and baseline plot (Fig. 1)
- `notebooks/02_storytelling_graphs.ipynb`: three storytelling graphs (Fig. 2 to Fig. 4)
- `figures`: all four graphs as PNG files

To run the code, install the packages with `pip install -r requirements.txt`, add the data as described below and run the notebooks in this order.

## Data

The analysis uses the Living Planet Index by region by the World Wildlife Fund (WWF) and the Zoological Society of London (ZSL), with minor processing by Our World in Data.

- Source: https://ourworldindata.org/grapher/living-planet-index-by-region
- Original data: Living Planet Index, WWF and ZSL
- Downloaded: 4 December 2026 (full data: CSV, metadata and readme)
- Files: `data/raw/living-planet-index-by-region.csv`, `data/raw/living-planet-index-by-region.metadata.json`, `data/raw/readme.md`
- SHA-256 of the CSV: `f6ef7ed7c074f9a35b813690cf7f8d5b345928e705a1262e50c2101c42e4f208`

### Licence

The data is subject to the WWF/ZSL data-use agreement (https://livingplanetindex.org/documents/data_agreement.pdf). The raw data must not be published or passed on. Therefore, the folders `data/raw` and `data/processed` are not part of this repository.

To reproduce the analysis, download the full data from the source link above and place the three files in `data/raw/`.