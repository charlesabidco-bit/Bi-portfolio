# NYC Waste and Recycling Operations: DAX measures

## Total Tons and Diversion Rate

```dax
Total Tons =
SUMX ( FactTonnage,
    FactTonnage[RefuseTons] + FactTonnage[PaperTons]
        + FactTonnage[MGPTons] + FactTonnage[OrganicsTons] )

Recycling Tons = SUM ( FactTonnage[PaperTons] ) + SUM ( FactTonnage[MGPTons] )
Organics Tons  = SUM ( FactTonnage[OrganicsTons] )
Diverted Tons  = [Recycling Tons] + [Organics Tons]

Diversion Rate = DIVIDE ( [Diverted Tons], [Total Tons] )
```

The rate is a ratio of sums, not an average of monthly rates, so a big district counts more than a small one. DIVIDE returns blank instead of an error when a filter leaves no tons.

## Year-over-year comparison

```dax
Total Tons PY = CALCULATE ( [Total Tons], SAMEPERIODLASTYEAR ( DimDate[Date] ) )
Total Tons YoY % = DIVIDE ( [Total Tons] - [Total Tons PY], [Total Tons PY] )

Diversion Rate PY = CALCULATE ( [Diversion Rate], SAMEPERIODLASTYEAR ( DimDate[Date] ) )
Diversion Change (pts) = [Diversion Rate] - [Diversion Rate PY]
```

SAMEPERIODLASTYEAR compares the same months only, so 2024 (Jan to Sep) is compared with Jan to Sep 2023, not all of 2023. That needs the marked date table.

## District ranking

```dax
District Diversion Rank =
RANKX ( ALLSELECTED ( DimDistrict[DistrictKey] ), [Diversion Rate], , DESC, DENSE )
```

ALLSELECTED keeps the slicers, so picking Brooklyn ranks districts within Brooklyn.

## Date table

```dax
DimDate =
ADDCOLUMNS (
    CALENDAR ( DATE ( 2019, 11, 1 ), DATE ( 2024, 9, 30 ) ),
    "Year", YEAR ( [Date] ),
    "MonthNum", MONTH ( [Date] ),
    "Month", FORMAT ( [Date], "MMM" ),
    "YearMonth", FORMAT ( [Date], "YYYY-MM" )
)
```
