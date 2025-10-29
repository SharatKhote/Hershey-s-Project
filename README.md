# Hershey-s-Project

Overview
- This repository contains the raw sales dataset and supporting dimension files used to produce cleaned data, results and a dashboard for sales analysis.
- Primary intent: ETL / cleaning of RAW_DATA, produce cleaned outputs in `Clean Data/`, results in `Result/`, and visuals in `Dashboard/`.

Repository files
- [LICENSE](LICENSE)
- [README.md](README.md)
- [Clean Data/](Clean Data/)
- [Dashboard/](Dashboard/)
- [Result/](Result/)
- [RAW_DATA/](RAW_DATA/)
  - [RAW_DATA/DimChannel.csv](RAW_DATA/DimChannel.csv)
  - [RAW_DATA/DimDate.csv](RAW_DATA/DimDate.csv)
  - [RAW_DATA/DimGeography.csv](RAW_DATA/DimGeography.csv)
  - [RAW_DATA/DimProduct.csv](RAW_DATA/DimProduct.csv)
  - [RAW_DATA/DimPromotion.csv](RAW_DATA/DimPromotion.csv)
  - [RAW_DATA/FactSales.csv](RAW_DATA/FactSales.csv)

Data summary
- DimDate: calendar dimension with header:
  DateKey,Date,Year,FiscalYear,Quarter,Month,MonthName,Week,Day,DayName,IsMonthStart,IsMonthEnd  
  See [RAW_DATA/DimDate.csv](RAW_DATA/DimDate.csv).
- DimChannel: channel lookup with header:
  ChannelID,Channel  
  See [RAW_DATA/DimChannel.csv](RAW_DATA/DimChannel.csv).
- DimPromotion: promotion lookup with header:
  PromotionID,PromoName,StartDate,EndDate,DiscountPct,PromoType  
  See [RAW_DATA/DimPromotion.csv](RAW_DATA/DimPromotion.csv).
- DimProduct, DimGeography: product and geography lookups (samples in files). See [RAW_DATA/DimProduct.csv](RAW_DATA/DimProduct.csv) and [RAW_DATA/DimGeography.csv](RAW_DATA/DimGeography.csv).
- FactSales: transactional sales fact (order rows). See [RAW_DATA/FactSales.csv](RAW_DATA/FactSales.csv). Rows include order id, date key, product/geography/channel/promo ids, quantity, unit price and derived amounts (samples are present in the file).

Suggested workflow
1. Inspect raw CSV files in [RAW_DATA/](RAW_DATA/).
2. Implement cleaning/validation to:
   - enforce types (dates, integers, decimals),
   - validate foreign keys against dimension files,
   - apply promotion discounts where relevant.
3. Save canonical cleaned outputs under [Clean Data/].
4. Run aggregations / KPI calculations and persist under [Result/].
5. Point the assets in [Dashboard/](Dashboard/) to files in [Clean Data/](Clean Data/) or [Result/](Result/) for visualization.

Notes
- License: MIT — see [LICENSE](LICENSE) for attribution (Copyright 2025 SharatKhote).
- This README is a high-level guide. Implementation details, scripts and tooling are intentionally not presupposed in this repo; add processing scripts and document them here when available.
