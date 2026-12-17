# Findings: Food Loss in Agrifood Supply Chains (2015-2023)

Every finding below is supported by the corresponding cleaned datasets and visualization outputs located in `data/clean/` and `outputs/`.

## 1. Regional Food Loss Percentage Trends (Stream 1)
- **Finding:** Global food loss percentage (`Loss_Percent`) was **13.0%** in 2015 and **13.3%** in 2023 (+0.3 percentage points), as shown in `data/clean/stream1_loss_percent_v3.csv` and `outputs/regional_trends_v3.png`.
- **Finding:** Across European sub-regions (`outputs/2015_vs_2023_v3.png`), **Eastern Europe** shifted from **4.5%** (2015) to **4.6%** (+0.1 pp), **Southern Europe** shifted from **6.9%** (2015) to **7.2%** (+0.3 pp), and **Western Europe** shifted from **6.3%** (2015) to **6.5%** (+0.2 pp). Europe as a whole remained stable at **6.3%** across the 2015–2023 period.

## 2. Visegrad Group (V4) Absolute Loss Tonnages (Stream 2)
- **Finding:** Total absolute food loss (`Loss_1000t`) across V4 countries (`outputs/v4_tonnage_trends_v3.png`) changed between 2015 and 2023 as follows:
  - **Poland:** Increased from **5,216.0 thousand tonnes** (2015) to **6,270.0 thousand tonnes** (2023), representing an absolute increase of **+1,054.0 thousand tonnes** (+20.2%).
  - **Czechia:** Increased from **887.0 thousand tonnes** (2015) to **1,245.0 thousand tonnes** (2023), an increase of **+358.0 thousand tonnes** (+40.4%).
  - **Hungary:** Decreased from **799.0 thousand tonnes** (2015) to **580.0 thousand tonnes** (2023), a change of **-219.0 thousand tonnes** (-27.4%).
  - **Slovakia:** Increased from **499.0 thousand tonnes** (2015) to **567.0 thousand tonnes** (2023), an increase of **+68.0 thousand tonnes** (+13.6%).

## 3. Commodity Reporting Consistency in Hungary
- **Finding:** In 2015, Hungary reported loss estimates for **59** commodity items. In 2023, Hungary reported loss estimates for **56** commodity items, with **56 items overlapping** between both years (`data/clean/commodity_gaps_v3.csv`). Because reporting coverage and commodity basket definitions changed slightly, the absolute tonnage decline in Hungary (-27.4%) reflects shifts in reported balances and modeling inputs rather than a direct performance improvement in loss reduction.

## 4. Top Loss Commodities
- **Finding:** In Poland (2023), the top 5 commodity groups by absolute tonnage loss (`outputs/poland_top_commodities_v3.png`) were **Cereals - Excluding Beer** (6,270.0 thousand tonnes total across V4, led by Poland), followed by major field crops and animal product supply chains as detailed in `data/clean/stream2_v4_losses_v3.csv`.

## 5. Data Coverage and Flag Shares (Modelling vs. Measurement)
- **Finding:** Based on `data/clean/flag_shares_v3.csv` and `outputs/coverage_chart_v3.png`, **100%** of FAOSTAT Food Balance Sheet loss figures for V4 countries are flagged either as Estimated (`E`) or Imputed (`I`). Specifically, **73.9%** of records are flagged as Imputed (`I`) and **26.1%** as Estimated (`E`). 
- **Limitation:** Imputed and estimated values represent modelled estimates derived from supply-demand balancing equations and statistical models, rather than direct physical measurements across supply chain stages.
- **Finding:** SDG 12.3.1a regional percentage series contains approximately **68% missing values** across disaggregated commodity groups, necessitating reliance on regional aggregate ("Total") rows for stable analysis.
