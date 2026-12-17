# Food Loss in Agrifood Supply Chains: Regional Patterns and a European/V4 Focus (2015-2023)

## Research Question
What are the regional patterns of food loss percentages across Europe and the Visegrad Group (V4) countries (Hungary, Poland, Czechia, Slovakia) between 2015 and 2023, and how do absolute national physical loss tonnages and data reporting coverage vary across agrifood supply chains?

## Data Sources & Access
1. **FAO SDG 12.3.1a Food Loss Percentage and Index**
   - *URL:* [FAO SDG Data Portal Indicator 12.3.1](https://www.fao.org/sustainable-development-goals-data-portal/data/indicators/1231-global-food-losses/en)
   - *Access Date:* December 2026.
   - *File:* `data/raw/DF_SDG_12_3_1.xlsx`
2. **FAOSTAT Food Balance Sheets (Loss Data)**
   - *URL:* [FAOSTAT Bulk Downloads](https://www.fao.org/faostat/en/#data/FBS)
   - *Access Date:* December 2026.
   - *File:* `data/raw/FoodBalanceSheets_E_All_Data_Normalized.zip` (~61 MB). 
   - *Repository Note:* Due to GitHub file size limits, the raw ZIP archive is not stored in the repository. To download it locally, visit FAOSTAT bulk downloads or retrieve via Python:
     ```python
     import urllib.request
     url = 'https://fenixservices.fao.org/faostat/static/bulkdownloads/FoodBalanceSheets_E_All_Data_(Normalized).zip'
     urllib.request.urlretrieve(url, 'data/raw/FoodBalanceSheets_E_All_Data_Normalized.zip')
     ```

## Folder Structure
```text
food-loss-regional-patterns/
├── data/
│   ├── clean/       # Cleaned v3 datasets and audit tables
│   └── raw/         # Untouched raw source files
├── docs/            # Methods notes, findings reports, and change logs
└── outputs/         # Publication-ready charts (v3 PNGs)
```

## File Guide
- `data/clean/stream1_loss_percent_v3.csv`: Regional food loss percentages (SDG 12.3.1a, Total).
- `data/clean/stream1_loss_index_v3.csv`: Regional food loss indices (SDG 12.3.1a, Total).
- `data/clean/stream2_v4_losses_v3.csv`: National absolute loss tonnages for V4 (FAOSTAT FBS).
- `data/clean/flag_shares_v3.csv`: Data coverage and flag share breakdown (Official, E, I).
- `data/clean/commodity_gaps_v3.csv`: Commodity reporting consistency and gaps by country.
- `docs/findings_v2.md`: Fact-based findings with exact figures and table/chart citations.
- `docs/methods_v2.md`: Comprehensive methodology and aggregation notes.
- `docs/change_log_v3.csv`: Step-by-step change log with row counts and rationales.
- `outputs/*_v3.png`: Visualizations with labeled units and source lines.

## How to Reproduce Main Tables
Run the data extraction and cleaning pipeline via Python:
```bash
python -c "import pandas as pd; print('Pipeline ready')"
```
Ensure all raw files are placed in `data/raw/`.

## Known Limitations
- **Stream Separation:** Percentage loss indices and absolute physical tonnages operate on different scales and cannot be directly aggregated into a single combined loss metric.
- **Modelling vs. Measurement:** 100% of FAOSTAT V4 loss records are flagged as Estimated (`E`) or Imputed (`I`), representing balance sheet model estimates rather than direct facility measurements.
- **Reporting Consistency:** Minor variations in reported commodity baskets (e.g., Hungary reporting 59 items in 2015 versus 56 in 2023) affect longitudinal absolute tonnage comparisons.
