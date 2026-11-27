# Retail Store Sales Performance: build guide

**Data source:** Public Walmart weekly store sales dataset (45 anonymized stores), derived from Walmart's store sales forecasting data on Kaggle. Weeks ending Feb 5, 2010 to Oct 26, 2012.

## Business questions
1. Are sales growing once you compare the same weeks year over year?
2. How much do holiday weeks lift sales, and which weeks really peak?
3. How concentrated are sales in the top stores, and which stores are shrinking?
4. Do outside factors like unemployment or fuel prices explain store sales?

## Files in data/
- FactWeeklySales.csv: one row per store per week (WeekEnding, StoreID, WeeklySales, HolidayWeek, TemperatureF, FuelPrice, CPI, UnemploymentRate). 6,435 rows.
- DimStore.csv: StoreID, StoreName. 45 rows.

## Data model (star schema)
- DimStore[StoreID] 1 to many FactWeeklySales[StoreID]
- DimDate[Date] 1 to many FactWeeklySales[WeekEnding]. Mark DimDate as the date table.

## Power Query steps
These steps start from the raw public CSV. If you load the cleaned CSVs in data/ instead, they are already done and you only need to set column types.

1. Load the CSV, set Date to date and the measure columns to numbers.
2. Rename columns to business names (WeekEnding, WeeklySales, HolidayWeek).
3. Build DimStore from the distinct store IDs.
4. Build DimDate in DAX with ISO year and week columns.

```powerquery
let
    Source = Csv.Document(File.Contents("C:\PowerBI\walmart_weekly_sales.csv"),
        [Delimiter = ",", Encoding = 65001, QuoteStyle = QuoteStyle.Csv]),
    Headers = Table.PromoteHeaders(Source, [PromoteAllScalars = true]),
    Typed = Table.TransformColumnTypes(Headers, {{"Store", Int64.Type}, {"Date", type date},
        {"Weekly_Sales", type number}, {"Holiday_Flag", Int64.Type}, {"Temperature", type number},
        {"Fuel_Price", type number}, {"CPI", type number}, {"Unemployment", type number}}, "en-US"),
    Renamed = Table.RenameColumns(Typed, {{"Store", "StoreID"}, {"Date", "WeekEnding"},
        {"Weekly_Sales", "WeeklySales"}, {"Holiday_Flag", "HolidayWeek"},
        {"Temperature", "TemperatureF"}, {"Fuel_Price", "FuelPrice"}, {"Unemployment", "UnemploymentRate"}})
in
    Renamed

// DimStore (new blank query)
let
    Stores = Table.Distinct(Table.SelectColumns(FactWeeklySales, {"StoreID"})),
    Named = Table.AddColumn(Stores, "StoreName", each "Store " & Text.From([StoreID]), type text)
in
    Named
```

## Report page layout
- Slicers row: Year (tile), Week type (HolidayWeek, tile), Store (dropdown)
- KPI cards: Total Sales, Avg Weekly Sales per Store, LFL Growth %, Holiday Week Lift %, Peak Week Sales
- Line chart: Total Sales by WeekEnding
- Bar chart: Total Sales by StoreName, Top N filter = 10
- Matrix as heatmap: rows Year, columns Month, values Total Sales with background color scale
- Scatter chart: one dot per StoreName, X = average UnemploymentRate, Y = Avg Weekly Sales per Store
- Table: StoreName, Total Sales (data bars), Store Share %, LFL Growth % (conditional formatting)

## Key insights
1. Growth is slow. On a like-for-like basis 2011 was flat against 2010 (−0.2%) and 2012 was up 2.6% on the same weeks of 2011.
2. The real peak is the week before Christmas, which the holiday flag misses. The week ending Dec 24, 2010 sold $80.9M, 75% above the median week of $46.2M. The flagged Christmas week (ending Dec 31) is lower. Flagged holiday weeks average 7.8% above other weeks.
3. Sales are concentrated: the top 5 stores bring in 21.5% of sales and the top 10 bring in 39.1%. Store 20 sold 8.1 times as much as Store 33.
4. Store growth splits widely: from −20.6% (Store 35) to +11.5% (Store 38) in 2011 vs 2010. 25 of 45 stores grew.
5. Outside factors barely matter here: weekly sales have almost no correlation with unemployment (r = −0.11), fuel price (0.01) or temperature (−0.06). Store-level drivers matter more.

## Rebuild and publish
1. In Power BI Desktop: Get data > Text/CSV, load each file in data/.
2. Model view: create DimDate with the DAX in DAX-measures.md, mark it as the date table, and create the relationships above.
3. Create a measures table (Enter data, one blank column) and add the measures from DAX-measures.md.
4. Build the page using the layout above. Use one accent color and gray for context.
5. Save the .pbix, then Publish to a workspace in the Power BI Service.
6. To share it on a resume without a login, use File > Embed report > Publish to web (only for public data like this), or upload the .pbix and screenshots to GitHub.
