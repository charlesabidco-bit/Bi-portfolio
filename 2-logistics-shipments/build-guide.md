# Global Health Shipment Logistics: build guide

**Data source:** USAID Supply Chain Management System (SCMS) Supply Chain Shipment Pricing Data, published as a public dataset. 10,324 shipments, 2006 to 2015.

## Business questions
1. What share of shipments arrive on time, and how late are the late ones?
2. How much does each shipment mode cost per kilogram and as a share of goods value?
3. Which destination countries have the worst delivery performance?
4. Does shipping direct from the vendor beat shipping from a regional distribution center?

## Files in data/
- FactShipments.csv: one row per shipment line (ShipmentID, Country, ShipmentMode, FulfillVia, VendorINCOTerm, ProductGroup, SubClassification, ScheduledDeliveryDate, DeliveredDate, DaysLate, LineItemQuantity, LineItemValueUSD, FreightCostUSD, FreightCostStatus, WeightKg, InsuranceUSD). 10,324 rows. FreightCostUSD and WeightKg are blank where the source had a note instead of a number.
- DimCountry.csv: Country. 43 rows.
- DimShipmentMode.csv: ShipmentMode. 5 rows.

## Data model (star schema)
- DimCountry[Country] 1 to many FactShipments[Country]
- DimShipmentMode[ShipmentMode] 1 to many FactShipments[ShipmentMode]
- DimDate[Date] 1 to many FactShipments[ScheduledDeliveryDate]. Mark DimDate as the date table (CALENDAR(DATE(2006,1,1),DATE(2015,12,31))).

## Power Query steps
These steps start from the raw public CSV. If you load the cleaned CSVs in data/ instead, they are already done and you only need to set column types.

1. Parse the three date columns ("2-Jun-06") with the en-US locale.
2. Add DaysLate as delivered date minus scheduled date.
3. Freight Cost and Weight mix numbers with notes like "Freight Included in Commodity Cost" or "See ASN-93". Convert with try … otherwise null and keep the note as FreightCostStatus.
4. Relabel blank shipment modes as "Not recorded" so they stay visible.
5. Keep only the columns the report needs.

```powerquery
let
    Source = Csv.Document(File.Contents("C:\PowerBI\SCMS_Delivery_History_Dataset.csv"),
        [Delimiter = ",", Encoding = 65001, QuoteStyle = QuoteStyle.Csv]),
    Headers = Table.PromoteHeaders(Source, [PromoteAllScalars = true]),
    Dates = Table.TransformColumnTypes(Headers, {
        {"Scheduled Delivery Date", type date}, {"Delivered to Client Date", type date}}, "en-US"),
    DaysLate = Table.AddColumn(Dates, "DaysLate", each
        Duration.Days([Delivered to Client Date] - [Scheduled Delivery Date]), Int64.Type),
    Freight = Table.AddColumn(DaysLate, "FreightCostUSD", each
        try Number.From([#"Freight Cost (USD)"], "en-US") otherwise null, type number),
    FreightStatus = Table.AddColumn(Freight, "FreightCostStatus", each
        if [FreightCostUSD] <> null then "Numeric"
        else if Text.Contains([#"Freight Cost (USD)"], "Included") then "Included in commodity cost"
        else if Text.Contains([#"Freight Cost (USD)"], "Invoiced") then "Invoiced separately"
        else "Recorded on another shipment", type text),
    Weight = Table.AddColumn(FreightStatus, "WeightKg", each
        try Number.From([#"Weight (Kilograms)"], "en-US") otherwise null, type number),
    Mode = Table.ReplaceValue(Weight, "N/A", "Not recorded", Replacer.ReplaceValue, {"Shipment Mode"}),
    Result = Table.SelectColumns(Mode, {"ID", "Country", "Shipment Mode", "Fulfill Via",
        "Vendor INCO Term", "Product Group", "Scheduled Delivery Date", "Delivered to Client Date",
        "DaysLate", "Line Item Value", "FreightCostUSD", "FreightCostStatus", "WeightKg"})
in
    Result
```

## Report page layout
- Slicers row: Shipment mode (tile), Product group (dropdown), Scheduled year (dropdown)
- KPI cards: Shipments, Shipment Value, On-Time %, Avg Days Late (Late Only), Freight % of Value, Freight per Kg
- Stacked column chart: shipments by DimDate[Year], legend ShipmentMode
- Line chart: On-Time % by DimDate[Year] with a constant line at 85%
- Bar chart: Freight per Kg by ShipmentMode
- Column chart: Shipments by Delivery Timing (sort by a DeliveryTimingOrder column)
- Table: Country, Shipments (data bars), Shipment Value, On-Time % (conditional formatting below 85%), Avg Days Late, Freight % of Value

## Key insights
1. 88.5% of shipments arrived on or before schedule. The late 11.5% averaged 21.4 days late.
2. Air costs 3.3 times truck per kg ($5.26 vs $1.59) and freight is 8.5% of goods value by air vs 3.2% by truck. Air was used for 59% of shipments.
3. Cheaper modes ran later: truck was on time 83.9% of the time and ocean 82.5%, against 90.4% for air.
4. Direct-from-vendor shipments beat distribution centers on timing: 94.7% on time vs 82.8% from regional distribution centers.
5. 2011 was the worst year at 76.5% on time, down from 96% to 99% in 2007 to 2009. Congo (DRC) was the weakest country with 100+ shipments: 75.1% on time and 65.6 days late on average when late.

## Rebuild and publish
1. In Power BI Desktop: Get data > Text/CSV, load each file in data/.
2. Model view: create DimDate with the DAX in DAX-measures.md, mark it as the date table, and create the relationships above.
3. Create a measures table (Enter data, one blank column) and add the measures from DAX-measures.md.
4. Build the page using the layout above. Use one accent color and gray for context.
5. Save the .pbix, then Publish to a workspace in the Power BI Service.
6. To share it on a resume without a login, use File > Embed report > Publish to web (only for public data like this), or upload the .pbix and screenshots to GitHub.
