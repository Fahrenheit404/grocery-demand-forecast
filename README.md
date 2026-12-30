# How much should a store order?

Forecasting daily grocery demand with LightGBM, then turning each forecast into an order decision that balances waste against empty shelves.

**Main result:** over 42 test days, ordering with the model had a **12–28% lower estimated cost** than a simple rule with safety stock, for all 4 product groups. The costs are my own assumptions, not the retailer's.

## The problem

A store has to decide how much to order before it knows how much it will sell. Ordering too much creates waste. Ordering too little loses sales. An accurate forecast helps, but the store still needs to turn it into an order.

## Data

- **Source:** [Store Sales - Time Series Forecasting](https://www.kaggle.com/competitions/store-sales-time-series-forecasting) on Kaggle (Corporación Favorita, Ecuador)
- **Scope:** store 44 in Quito, 4 product groups (bread, dairy, beverages, cleaning), about 6,700 daily records
- **Dates:** 1 January 2013 to 15 August 2017

The data isn't included in this repository. Download it from Kaggle to run the notebook.

## Dashboard

A two-page Power BI report for the 4 product groups.

**Page 1: Sales overview.** What sells, and when? Filter by year and product.

![Power BI sales overview](dashboard.png)

- Beverages make up about 55% of units sold.
- Weekends are the busiest days: about 5,000 units per product a day, compared with about 3,000 on weekdays.
- Average sales are about 13% higher on holidays than on normal days, not counting days when the store was closed. This doesn't prove that holidays cause the increase, because some fall on weekends.

The last month in the trend looks low because the data ends on 15 August 2017. The dataset has no prices, so the dashboard shows units, not revenue.

**Page 2: Order planning.** How close is the forecast, and which ordering method costs least?

![Power BI order planning page](dashboard_page2.png)

- For bread (shown), the forecast follows the weekly pattern closely, but it was too high on the weekend of 12-13 August.
- The model has a lower estimated cost than the baseline with safety stock for all 4 product groups. For dairy, the plain baseline is still the cheapest.

## Method

1. **Baseline:** predict each day using sales from 14 days earlier.
2. **Model:** one LightGBM model per product group, using weekday, month, payday, holiday, promotion and past sales. Past sales are always at least 14 days old, to avoid data leakage.
3. **Testing:** three separate 14-day periods (5 July to 15 August 2017). Each model is trained only on earlier dates.
4. **Forecast range:** quantile models at 50%, 70%, 75% and 90%.
5. **Order decision:** choose the quantile with the newsvendor formula: `shortage cost / (shortage cost + leftover cost)`.

## Results

### 1. Is the forecast more accurate?

Average error (MAE) as a percentage of average daily sales. Lower is better.

| Product group | Baseline | LightGBM | Improvement | Periods won |
|---|---|---|---|---|
| Bread | 11.3% | 8.3% | 26.4% | 3 of 3 |
| Cleaning | 19.0% | 14.0% | 26.2% | 2 of 3 |
| Beverages | 15.2% | 13.2% | 13.4% | 3 of 3 |
| Dairy | 9.1% | 8.3% | 8.8% | 3 of 3 |

![Forecast range and real sales](forecast_chart.png)

### 2. Does it lead to better orders?

Change in estimated cost when ordering with the model. A minus means the model costs less.

| Product group | Order level | Compared with baseline | Compared with baseline + safety stock |
|---|---|---|---|
| Bread | 50% | -28% | -28% |
| Dairy | 70% | **+7%** | -19% |
| Beverages | 75% | -27% | -12% |
| Cleaning | 90% | -46% | -17% |

![Estimated cost of each ordering method](cost_chart.png)

*In the chart, "copy" is the baseline and "copy + safety" is the baseline with safety stock.*

I also tested two other sets of costs. The model stayed cheaper than the baseline with safety stock in all 12 cases, by 4% to 28%.

## What I learned

- **Lower error doesn't always mean lower cost.** For dairy, the model was more accurate than the baseline but cost 7% more to order with, because its forecasts were consistently too high.
- **Averages can hide problems.** The 50% beverages forecast looked perfectly calibrated over 42 days (50%). In fact it was too low in July and too high in August, and the errors cancelled out.
- **Recommendation:** use the model for bread, beverages and cleaning. For dairy, keep the simple method until the bias is corrected.

## Limitations

- The shortage and leftover costs are my assumptions, because the data has no cost information.
- Sales aren't the same as demand. The data doesn't show when shelves were empty.
- The results cover one store and 42 days.
- Each day is treated separately. That suits bread better than cleaning products, which can be sold later.
- The model assumes promotions are planned at least 14 days ahead.

## Next steps

- Correct the dairy bias using older data, then test it on new days.
- Test more stores and a longer period.
- Replace my cost assumptions with real margins and waste costs.

## Tools

Python, pandas, LightGBM, Matplotlib, Google Colab, Power BI
