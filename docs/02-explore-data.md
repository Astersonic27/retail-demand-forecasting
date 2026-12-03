# Step 2: Explore the Data (EDA)

## Goal
Understand the data before building any model. EDA means Exploratory Data
Analysis: making charts and summaries to find patterns.

## Data facts
- 913,000 rows, one per store, item and day
- Dates from 2013-01-01 to 2017-12-31 (5 years)
- 10 stores and 50 items
- No missing values
- Daily sales per row: average 52, minimum 0, maximum 231

## What I found
1. **Yearly seasonality:** sales peak in July and are lowest in January.
2. **Upward trend:** average sales grew from about 43 (2013) to about 59 (2017).
3. **Weekly cycle:** Sunday is the busiest day (about 62 units) and Monday the
   slowest (about 41 units).
4. **Store differences:** Store 2 sells the most (about 67) and Store 7 the
   least (about 36).

## What this means for the model
- Add calendar features: day of week and month
- Add store and item as features, because sales levels differ a lot
- Add lag and rolling features so the model sees recent sales
- Split train and test by time, never randomly

## Where the code is
`notebooks/01_eda.ipynb`
