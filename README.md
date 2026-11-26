# Marketing Funnel Analysis (Olist)

Which marketing channels bring leads that become won deals, and how much do those sellers sell afterwards? A five-page Power BI report on Olist's published marketing funnel and e-commerce data, prepared with Python and SQL.

## Data and licence
- Marketing Funnel by Olist (Kaggle): 8,000 marketing qualified leads, first contact Jun 2017 to May 2018, and 842 won deals. https://www.kaggle.com/datasets/olistbr/marketing-funnel-olist
- Brazilian E-Commerce Public Dataset by Olist (Kaggle): orders, items and products, joined to the deals by seller. https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce
- Both are real, anonymised data published by Olist under CC BY-NC-SA 4.0, credit Olist. This is my own analysis, not an Olist product, and Olist does not endorse it.

## Contents
`Olist_Marketing_Funnel.pbix`: five-page Power BI report (Overview, Channels, Revenue, Segments, About). Star schema: FactLeads (one row per lead) and FactSales (seller x month x category) share DimChannel, DimDate, DimSegment and DimLandingPage. Two date roles on FactLeads: contact date (active) and close date (inactive, used with USERELATIONSHIP). DAX measures include leads, won deals, win rate, days to close, funnel value and seller GMV.

`Olist_Marketing_Funnel_Report.pdf`: PDF export of the five report pages.

## Code
The data was cleaned and modelled with Python and queried with SQL before the Power BI build. This repository currently holds the report and this README only.

## Read this before quoting numbers
1. The data has no ad spend, impressions or clicks, so ROAS, CTR and cost per lead cannot be computed. Metrics here are leads, win rate, days to close and seller GMV.
2. 14.5% of leads have an unknown or blank origin. They are kept as "Unknown" and "Not recorded", not guessed.
3. The first deal was closed on 5 Dec 2017, so leads contacted before that show almost no wins.
4. Only 379 of the 842 won sellers have orders in the public order data (orders end Aug 2018). GMV is in BRL, counts purchases on or after the deal date, and excludes canceled and unavailable orders.
5. One deal is dated before its first contact; its days to close is left blank.
