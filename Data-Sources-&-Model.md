## Data Sources & Model
**Imported Tables:**  
- `Orders` is imported from an Azure SQL Database
- `Stores` is imported from an Azure Blob Storage
- `Products` and `Customers` are imported from local csv files

**Data Transformation:** 
  - Remove sensitive client information such as card numbers from the `Orders` table
  - Create a `Full Name` column in the `Customers` table by combining `[First Name]` and `[Last Name]` 
  - Ensure all regions are correctly and consistently spelled in `Stores[Region]`
  - Removed null/empty/duplicate records  
  - Deleted unnecessary columns  
  - Ensured consistent naming conventions  

**Data Model:**  
- Built a **star schema** to optimise query performance and maintainability.  
- Summary of relationships:  
  - `Products[product_code]` → `Orders[product_code]`  
  - `Stores[store_code]` → `Orders[Store Code]`  
  - `Customers[User UUID]` → `Orders[User ID]`  
  - `Date[date]` → `Orders[Order Date]`  
  - `Date[date]` → `Orders[Shipping Date]`  

![Data Model](https://github.com/user-attachments/assets/2b2b02df-4b0c-42bd-b963-c2ff66e3cb38)
