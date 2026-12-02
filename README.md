# Airbnb Listings Across Nine Global Markets

**Capstone Project 1: Power BI dashboard** by Mary Lireena Ambrose

An interactive three-page Power BI dashboard comparing Airbnb pricing, occupancy and annual revenue across nine global markets: Dubai, Los Angeles, London, Miami, New York City, San Francisco, Sydney, Tokyo and Toronto.

## Dashboard preview
<!-- Add screenshots to /images and uncomment:
![Market Overview](images/01-market-overview.png)
![Pricing and Occupancy](images/02-pricing-occupancy.png)
![Property and Host Factors](images/03-property-host-factors.png)
-->

**Live dashboard:** _add your Power BI "Publish to web" link here_

## Key findings
| Metric | Value |
|---|---|
| Distinct listings | 145,825 |
| Average occupancy | 67.05% |
| Average nightly rate | $198.69 |
| Average annual revenue | $17.95K |

- **Tokyo** has the highest average occupancy, followed by Sydney and London.
- **San Francisco** leads average annual revenue, followed by Sydney and Tokyo. Sydney is top three on both measures.
- As nightly price bands rise, average occupancy falls while average annual revenue rises.
- **Superhosts** have higher occupancy in every guest-capacity band: 72.43% vs 64.57% overall (a 7.86 percentage point gap). The gap is largest for 1-2 guests (10.10 pp) and smallest for 7+ guests (3.56 pp).
- Example filter, Tokyo entire homes: 7,064 listings, $133.42 average nightly rate, 86.74% occupancy.

These are associations between groups of listings, not causal effects. Market, property type and listing mix all influence the averages.

## Dashboard pages
1. **Market Overview**: KPI cards, ranked occupancy and revenue by market, occupancy gauge, top markets.
2. **Pricing and Occupancy**: occupancy and revenue by nightly price band, share of listings per band.
3. **Property and Host Factors**: occupancy matrix by guest capacity and superhost status, revenue by host status, top 5 property types.

Slicers for **Market** and **Listing Type** and navigation icons let you explore interactively.

## Data
- **Source:** Jae Seok An (Airbtics), [Airbnb Data: Listings Scraped Global Top 10 Cities](https://www.kaggle.com/datasets/jaeseokanairbtics/airbnb-data-listings-scraped-global-top-10-cities), Kaggle.
- 9 city CSV files, 146,292 source rows, 53-57 columns each.
- The raw CSVs are not included here. Download them from Kaggle.

## Measures and fields
- `Listing Count = DISTINCTCOUNT(Listings[airbnb_property_id])`
- Averages of occupancy, nightly rate and annual revenue within the selected filter context.
- Derived fields: Nightly Price Band (Under $100, $100-<$200, $200-<$300, $300+), Guest Capacity Band (1-2, 3-4, 5-6, 7+), Superhost Status.

## Repository structure
```
dashboard/   Airbnb_Capstone_Dashboard.pbix   (open in Power BI Desktop)
docs/        Dashboard report and capstone presentation (PDF)
images/      Dashboard screenshots
```

## How to use
1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows).
2. Download `dashboard/Airbnb_Capstone_Dashboard.pbix` and open it.
3. If prompted, refresh the data and point it to your local copy of the Kaggle CSVs.

## Tools
Power BI Desktop, DAX, Power Query.
