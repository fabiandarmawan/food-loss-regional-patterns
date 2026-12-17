# Methods Note (v2): Food Loss in Agrifood Supply Chains (2015-2023)

## 1. Project Overview & Scope
- **Working Title:** Food Loss in Agrifood Supply Chains: Regional Patterns and a European/V4 Focus (2015-2023).
- **Temporal Window:** 2015–2023 (excluding 2024).
- **Geographic Scope:** European regional aggregates, UN sub-regions, World, and Visegrad Group (V4) countries (Hungary, Poland, Czechia, Slovakia).

## 2. Data Sources & Provenance
1. **FAO SDG 12.3.1a Food Loss Index & Percentage**
   - *File:* `data/raw/DF_SDG_12_3_1.xlsx` (Downloaded from FAO SDG Data Portal).
   - *Access Date:* December 2026.
2. **FAOSTAT Food Balance Sheets (Loss Data)**
   - *File:* `data/raw/FoodBalanceSheets_E_All_Data_Normalized.zip` (Bulk download from FAOSTAT, approx. 61 MB).
   - *Access Date:* December 2026.
   - *Note:* The zip archive is excluded from Git version control due to file size; instructions for local download are provided in the README.

## 3. Corrected World Value & Aggregation Logic
- In v2, regional and global SDG percentage aggregates were computed via unweighted commodity-group means, which inadvertently blended commodity-specific estimates with the official "Total" row and included 2024 data.
- In v3, aggregation is strictly based on the **"Total" product row** reported in the official FAO SDG series (`AG_FLS_PCT` and `AG_FLS_INDEX`), perfectly matching official published figures (e.g., World = 13.0% in 2015 and 13.3% in 2023).

## 4. Unit Conventions & Stream Separation
- **Stream 1a (Loss Percent):** Stored in `Loss_Percent` with `Indicator_Type = 'Percent'`.
- **Stream 1b (Loss Index):** Stored in `Loss_Index` with `Indicator_Type = 'Index'`.
- **Stream 2 (National Tonnages):** Stored in `Loss_1000t` with `Indicator_Type = '1000 t'` (absolute physical losses in 1,000 tonnes).
- *Rule:* Streams 1 and 2 are maintained in separate clean files to prevent unit mixing.

## 5. Flag Handling & Limitations
- All provider flags (`Official value`, `E` for Estimated, `I` for Imputed) are retained in the `Flag` column.
- **Imputation Note:** 100% of FAOSTAT V4 loss records are flagged as Estimated (`E`) or Imputed (`I`), representing modelled estimates from balance sheets rather than direct physical measurements.
