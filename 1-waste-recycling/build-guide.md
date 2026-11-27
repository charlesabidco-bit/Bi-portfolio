# NYC Waste and Recycling Operations: build guide

**Data source:** NYC Department of Sanitation, DSNY Monthly Tonnage Data, NYC Open Data (https://data.cityofnewyork.us/City-Government/DSNY-Monthly-Tonnage-Data/ebb7-mvp5). Nov 2019 to Sep 2024.

## Business questions
1. How many tons does the city collect each month, and what share is diverted from landfill?
2. Is the diversion rate improving year over year?
3. Which boroughs and community districts lead or lag on recycling?
4. How fast is organics (compost) collection growing?

## Files in data/
- FactTonnage.csv: one row per district per month (MonthStart, DistrictKey, RefuseTons, PaperTons, MGPTons, OrganicsTons). 3,487 rows.
- DimDistrict.csv: DistrictKey, Borough, CommunityDistrict, Neighborhood. 60 rows.

## Data model (star schema)
- DimDistrict[DistrictKey] 1 to many FactTonnage[DistrictKey], single direction
- DimDate[Date] 1 to many FactTonnage[MonthStart], single direction. Mark DimDate as the date table.

## Power Query steps
These steps start from the raw public CSV. If you load the cleaned CSVs in data/ instead, they are already done and you only need to set column types.

1. Load the DSNY CSV and promote headers.
2. Set the seven tonnage columns to Decimal Number and replace nulls with 0.
3. Turn the text month "2023 / 10" into a real date (first of the month).
4. Add OrganicsTons as the sum of the four organics columns.
5. Build DistrictKey from a borough code and the district number, for example BK-6.
6. Keep Nov 2019 to Sep 2024. October 2024 was dropped because the source extract only had part of that month.

```powerquery
let
    Source = Csv.Document(File.Contents("C:\PowerBI\DSNY_Monthly_Tonnage_Data.csv"),
        [Delimiter = ",", Encoding = 65001, QuoteStyle = QuoteStyle.Csv]),
    Headers = Table.PromoteHeaders(Source, [PromoteAllScalars = true]),
    TonCols = {"REFUSETONSCOLLECTED", "PAPERTONSCOLLECTED", "MGPTONSCOLLECTED",
        "RESORGANICSTONS", "SCHOOLORGANICTONS", "LEAVESORGANICTONS", "XMASTREETONS"},
    Typed = Table.TransformColumnTypes(Headers,
        List.Transform(TonCols, each {_, type number}), "en-US"),
    NoNulls = Table.ReplaceValue(Typed, null, 0, Replacer.ReplaceValue, TonCols),
    MonthStart = Table.AddColumn(NoNulls, "MonthStart", each
        #date(Number.From(Text.BeforeDelimiter([MONTH], " / ")),
              Number.From(Text.AfterDelimiter([MONTH], " / ")), 1), type date),
    Organics = Table.AddColumn(MonthStart, "OrganicsTons", each
        [RESORGANICSTONS] + [SCHOOLORGANICTONS] + [LEAVESORGANICTONS] + [XMASTREETONS], type number),
    BoroCodes = [Manhattan = "MN", Bronx = "BX", Brooklyn = "BK", Queens = "QN", #"Staten Island" = "SI"],
    Key = Table.AddColumn(Organics, "DistrictKey", each
        Record.Field(BoroCodes, [BOROUGH]) & "-" & Text.TrimStart([COMMUNITYDISTRICT], "0"), type text),
    Period = Table.SelectRows(Key, each
        [MonthStart] >= #date(2019, 11, 1) and [MonthStart] <= #date(2024, 9, 1)),
    Renamed = Table.RenameColumns(Period, {{"REFUSETONSCOLLECTED", "RefuseTons"},
        {"PAPERTONSCOLLECTED", "PaperTons"}, {"MGPTONSCOLLECTED", "MGPTons"}}),
    Result = Table.SelectColumns(Renamed,
        {"MonthStart", "DistrictKey", "RefuseTons", "PaperTons", "MGPTons", "OrganicsTons"})
in
    Result
```

## Report page layout
- Slicers row: Borough (tile slicer), Year (tile slicer)
- KPI cards: Total Tons, Refuse Tons, Recycling Tons, Organics Tons, Diversion Rate (show Total Tons YoY % and Diversion Change (pts) as the card subtitle)
- Stacked column chart: DimDate[YearMonth] on the axis, Refuse, Paper, MGP and Organics tons as values
- Line chart: Diversion Rate by DimDate[YearMonth]
- Bar chart: Diversion Rate by DimDistrict[Borough] (cross-filters the page)
- Column chart: Organics Tons by DimDate[Year]
- Table: Borough, CommunityDistrict, Neighborhood, Total Tons (data bars), Recycling Tons, Organics Tons, Diversion Rate (conditional formatting), sorted by Diversion Rate

## Key insights
1. Collection fell 7.4% from 2020 to 2023, from 3.34M to 3.09M tons. Recycling (paper and MGP) fell faster, down 16% from 660.5K to 552.9K tons.
2. The diversion rate has stalled near 19%. It was 20.2% in 2020 and 19.2% in 2023, and Jan to Sep 2024 sits at 19.0%.
3. Organics is the one growing stream. It tripled from 13.1K tons in 2020 to 40.1K in 2023, and Jan to Sep 2024 is up 67% on the same months of 2023.
4. Borough gap of almost 7 points: Manhattan diverted 23.0% in 2023 and the Bronx 16.3%.
5. District gap of 3 to 1: Brooklyn district 6 (Park Slope, Carroll Gardens and Red Hook) diverted 32.8% in 2023, while Brooklyn district 16 (Brownsville and Ocean Hill) diverted 10.7%. That points outreach at specific districts, not whole boroughs.

## Rebuild and publish
1. In Power BI Desktop: Get data > Text/CSV, load each file in data/.
2. Model view: create DimDate with the DAX in DAX-measures.md, mark it as the date table, and create the relationships above.
3. Create a measures table (Enter data, one blank column) and add the measures from DAX-measures.md.
4. Build the page using the layout above. Use one accent color and gray for context.
5. Save the .pbix, then Publish to a workspace in the Power BI Service.
6. To share it on a resume without a login, use File > Embed report > Publish to web (only for public data like this), or upload the .pbix and screenshots to GitHub.
