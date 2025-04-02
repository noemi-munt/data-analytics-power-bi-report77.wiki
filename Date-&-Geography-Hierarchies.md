## Date hierarchy 
The date hierarchy was created to allow Drill through on the trend line graphs. The hierarchy is defined as:
  - `Start of Year` → `Start of Quarter` → `Start of Month` → `Start of Week` → `Date`

## Geography hierarchy  
The geography hierachry was created to allow Drill through on the Stores Map page. The hierarchy is defined as:
  - `Region` → `Country` → `Country Region`

To calculate the `Country` column the `Country Code` column was converted to the country's full name.

#### DAX for Country Column  
```DAX
Country = 
IF( 
    Stores[Country Code] = "GB", "United Kingdom",
    IF(Stores[Country Code] = "DE", "Germany", "United States")
)
```
Then select the new column and mark the column data category as country type. This ensures correct map labeling in the Stores Map page.

To calculate the `Geography` column the store's region was concatenated to the store's country. 
#### DAX for Geography Column  
```DAX
Geography = CONCATENATE(
    Stores[Country Region], 
    CONCATENATE(", ", Stores[Country])
)
```