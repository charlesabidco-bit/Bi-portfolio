# Global Health Shipment Logistics: DAX measures

## On-time delivery

```dax
Shipments = COUNTROWS ( FactShipments )

On-Time Shipments = CALCULATE ( [Shipments], FactShipments[DaysLate] <= 0 )
On-Time % = DIVIDE ( [On-Time Shipments], [Shipments] )

Avg Days Late (Late Only) =
CALCULATE ( AVERAGE ( FactShipments[DaysLate] ), FactShipments[DaysLate] > 0 )
```

Averaging only late shipments shows how bad a miss is. Averaging every shipment would hide misses behind the early arrivals.

## Freight cost

```dax
Shipment Value = SUM ( FactShipments[LineItemValueUSD] )

Freight % of Value =
VAR Priced = FILTER ( FactShipments,
    NOT ISBLANK ( FactShipments[FreightCostUSD] ) && FactShipments[LineItemValueUSD] > 0 )
RETURN DIVIDE ( SUMX ( Priced, FactShipments[FreightCostUSD] ),
                SUMX ( Priced, FactShipments[LineItemValueUSD] ) )

Freight per Kg =
VAR Priced = FILTER ( FactShipments,
    NOT ISBLANK ( FactShipments[FreightCostUSD] ) && FactShipments[WeightKg] > 0 )
RETURN DIVIDE ( SUMX ( Priced, FactShipments[FreightCostUSD] ),
                SUMX ( Priced, FactShipments[WeightKg] ) )
```

40% of shipments carry a note instead of a freight cost. Both measures use the same set of priced shipments on the top and bottom of the ratio, so unpriced shipments don't drag the rate down.

## Delivery timing bucket (calculated column)

```dax
Delivery Timing =
SWITCH ( TRUE (),
    FactShipments[DaysLate] < -7, "Early 8+ days",
    FactShipments[DaysLate] < 0,  "Early 1-7 days",
    FactShipments[DaysLate] = 0,  "On schedule",
    FactShipments[DaysLate] <= 7, "Late 1-7 days",
    FactShipments[DaysLate] <= 30, "Late 8-30 days",
    FactShipments[DaysLate] <= 90, "Late 31-90 days",
    "Late 90+ days" )
```

A column, not a measure, because it is used on a chart axis. Sort it by a matching order column so the buckets run early to late.
