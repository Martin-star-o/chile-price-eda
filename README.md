# Exploratory Data Analysis: Consumer Price & Retail Studies in Chile

## Objectives
- Check data completeness and duplicates.
- Find which studies and data sources contribute the most.
- Measure how much of the `value` column is numeric.
- Compare the typical price per cup of 6 coffee types.

## Files
- [Notebook](https://github.com/Martin-star-o/chile-price-eda/blob/main/finalfinal.ipynb)
- `studies.csv`
- `all_tables_long.csv`

## Key Results
- No missing cells and no duplicate rows.
- 379 of 698 values (54.3%) are clean numbers.
- `comida-exotica-supermercado` has the most records (99).
- The median typical price of coffee is 583 CLP per cup, from 125 (instant) to 912 (drip bags).

## Data Source
Benjamin SV (2026). *Precios de supermercados y ferias en Chile, noviembre 2026: 20 comparaciones* (v1.0.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.24519460

License: CC BY 4.0. The analysis in this repository is based on this data set; the data files are unchanged.

## Limitations
- Online store prices are a snapshot taken between 16 and 21 November 2026.
- Online prices were collected without selecting an address or store.
- Lider is not included in the comparisons between chains.
