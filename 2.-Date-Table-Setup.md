## Creating the Date Table  
To generate a date table, the following DAX expression was used:  
```DAX
Date Table =
CALENDAR(
    MIN(Orders[Order Date]),
    MAX(Orders[Order Date])
)
```
This generates a column of dates from the first to most recent order date. The following DAX expressions were used to created the calculated columns.

```DAX
Day of Week = FORMAT('Date Table'[Date], "dddd")
```

```DAX
Month Number = MONTH('Date Table'[Date])
```

```DAX
Month Name = FORMAT('Date Table'[Date], "mmmm")
```

```DAX
Quarter = "Q" & ROUNDUP(MONTH('Date Table'[Date]) / 3, 0)
```

```DAX
Year = YEAR('Date Table'[Date])
```

```DAX
Start of Year = STARTOFYEAR('Date Table'[Date])
```

```DAX
Start of Quarter = STARTOFQUARTER('Date Table'[Date])
```

```DAX
Start of Month = STARTOFMONTH('Date Table'[Date])
```

```DAX
Start of Week = 'Date Table'[Date] - WEEKDAY('Date Table'[Date], 2) + 1
```

Mark the table as the Date Table and ensure the active relationship between the Order table and Date table is between `Date Table[Date]` and `Orders[Order Date]`. This allows for date-based aggregations and time intelligence calculations.