# Retail Store Sales Performance: DAX measures

## Sales, share and rank

```dax
Total Sales = SUM ( FactWeeklySales[WeeklySales] )

Avg Weekly Sales per Store = DIVIDE ( [Total Sales], COUNTROWS ( FactWeeklySales ) )

Store Share % = DIVIDE ( [Total Sales], CALCULATE ( [Total Sales], ALL ( DimStore ) ) )

Store Rank = RANKX ( ALL ( DimStore ), [Total Sales], , DESC, DENSE )
```

The fact table has one row per store per week, so counting rows gives store-weeks and the average needs no extra table.

## Like-for-like growth (same ISO weeks)

```dax
LFL Growth % =
VAR CurYear = MAX ( DimDate[ISOYear] )
VAR WeeksCY = CALCULATETABLE ( VALUES ( DimDate[ISOWeek] ), FactWeeklySales )
VAR WeeksPY = CALCULATETABLE ( VALUES ( DimDate[ISOWeek] ),
    REMOVEFILTERS ( DimDate ), DimDate[ISOYear] = CurYear - 1, FactWeeklySales )
VAR Weeks = INTERSECT ( WeeksCY, WeeksPY )
VAR CY = CALCULATE ( [Total Sales], REMOVEFILTERS ( DimDate ),
    DimDate[ISOYear] = CurYear, TREATAS ( Weeks, DimDate[ISOWeek] ) )
VAR PY = CALCULATE ( [Total Sales], REMOVEFILTERS ( DimDate ),
    DimDate[ISOYear] = CurYear - 1, TREATAS ( Weeks, DimDate[ISOWeek] ) )
RETURN DIVIDE ( CY - PY, PY )
```

The data starts in February 2010 and stops in October 2012, so comparing calendar years would compare different numbers of weeks. Matching ISO weeks compares only weeks that exist in both years.

## Holiday-week lift

```dax
Holiday Week Lift % =
VAR Hol = CALCULATE ( AVERAGE ( FactWeeklySales[WeeklySales] ), FactWeeklySales[HolidayWeek] = 1 )
VAR Reg = CALCULATE ( AVERAGE ( FactWeeklySales[WeeklySales] ), FactWeeklySales[HolidayWeek] = 0 )
RETURN DIVIDE ( Hol - Reg, Reg )
```

## Date table with ISO weeks

```dax
DimDate =
ADDCOLUMNS (
    CALENDAR ( DATE ( 2010, 1, 1 ), DATE ( 2012, 12, 31 ) ),
    "Year", YEAR ( [Date] ),
    "MonthNum", MONTH ( [Date] ),
    "Month", FORMAT ( [Date], "MMM" ),
    "ISOWeek", WEEKNUM ( [Date], 21 ),
    "ISOYear", YEAR ( [Date] - WEEKDAY ( [Date], 3 ) + 3 )
)
```
