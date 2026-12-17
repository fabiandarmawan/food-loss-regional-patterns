# Methods Note: Food Loss in Agrifood Supply Chains (2015-2023)

## 1. Overview & Scope
- **Working Title:** Food Loss in Agrifood Supply Chains: Regional Patterns and a European/V4 Focus (2015-2023).
- **Geographic Focus:** European regional aggregates and Visegrad Group (V4) countries (Hungary, Poland, Czechia, Slovakia).
- **Temporal Coverage:** 2015–2023.

## 2. Data Sources
1. **FAO SDG 12.3.1a Food Loss Percentage and Index** (`data/raw/DF_SDG_12_3_1.xlsx`)
2. **FAOSTAT Food Balance Sheets (Loss Data)** (`data/raw/FoodBalanceSheets_E_All_Data_Normalized.zip`)

## 3. Analytical Streams (Decision from Fabian)
- **Stream 1 (Regional Percentages):** SDG 12.3.1a percentage losses and index values across European sub-regions.
- **Stream 2 (National Tonnages):** FAOSTAT FBS absolute losses (element 5123, in 1000 tonnes) for V4 countries.
- *Rule:* These two streams are kept strictly separate to prevent unit mixing.

## 4. Cleaning & Limitations
- All original FAO status flags ('I', 'E', 'Official value') are preserved. No data imputation or gap-filling was performed.
