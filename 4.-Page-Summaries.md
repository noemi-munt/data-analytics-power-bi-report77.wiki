### Executive Summary Page  
This page aims to give an overview of the company's performance as a whole and visualises outcomes against key targets.

**Key Visuals:** 
- **KPIs**: Quarterly revenue, orders, and profit compared to a target of 5% growth across each measure. Red indicates a target is not met.
- **Cards**: Total revenue, orders, and profit  
- **Line Chart**: Revenue over time  
- **Donut Charts**: Revenue by country and store type  
- **Bar Chart**: Orders by product category  
- **Table**: Top 10 Products


![Executive Summary](https://github.com/user-attachments/assets/c0fd9bd4-94ba-439a-a5f7-8f87c0e7d44f)


---

### Customer Detail Page  
This page aims to provide a comprehensive analysis of the customer base and allows filtering by country and product categories.

**Key Visuals:** 
- **Donut charts**: Customer distribution by country and product category  
- **Line chart**: Customer growth over time  
- **Table**: Top 20 customers by revenue  
- **Cards**: Top customer by revenue, number of unique customers, revenue per customer 

![Customer Summary](https://github.com/user-attachments/assets/692f888a-d586-4019-810f-513eefe156b3)


---

### Product Detail Page  
This page aims to give the Product Team an overview of total revenue, top products, and profitability across different product categories.

**Key Visuals:**  
- **Gauge Visuals**: Quarterly targets of 10% quarter-on-quarter growth in all three key metrics. 
- **Table**: Top 10 Products 
- **Line Graph**: Revenue by product category over time  
- **Scatter Graph**: Profit per item vs quantity sold  
![Product Detail](https://github.com/user-attachments/assets/b5b81151-a2f5-4135-969a-ad248e18f9da)
#### Slicer Toolbar

Slicers allow users to filter report pages, but multiple slicers can clutter the layout. To resolve this, a pop-out toolbar is created using Power BI's bookmarks feature. This toolbar can be accessed via a navigation bar button and hidden when not in use.

To implement the toolbar: 
1. Create a slicer panel
1. Add a filter button which opens the slicer panel
1. Add two slicers in "Vertical List" style
    1. `Products[Category]` (with "multi-select" enabled)
    1. `Stores[Country]` (with "Select All" enabled)
1. Group the slicers, toolbar shape, and back button
1. Open the Bookmarks pane and create:
    1. Slicer Bar Closed (with toolbar hidden)
    1. Slicer Bar Open (with toolbar visible)
1. Uncheck "Data" to prevent bookmarks from affecting slicer selections.
1. In the Format pane, enable Action for:
    1. The "Filter button" (assign to "Slicer Bar Open" bookmark)
    1. The "Back button" (assign to "Slicer Bar Closed" bookmark)

![Product Detail Toolbar](https://github.com/user-attachments/assets/c64745cc-a01a-413c-96c7-76bd6f96b838)

---

### Stores Map Page
This page allows Regional Managers to compare individual stores agaisnt their profit targets and to drillthrough to key metrics of each store.

**Key Visuals:**  
- **Map**: Showing the `ProfitYTD` with the ability to move through the Geography hierarchy from region all the way down to individual stores
- **Country Slicer**: Allows the user to select multiple regions 
- **Gauge Tooltip**: Hovering over a store shows a `Prfit YTD` gauge against the `Profit Goal` target
![Stores Map](https://github.com/user-attachments/assets/0e41d695-9e94-40d1-a102-d44f75226f04)

#### Drillthrough Page Setup
The drillthrough page gives a quick summary of a stores performance in key Quarterly targets and top selling products.

**Key Visuals:**
- **Table**: Top 5 products based on `Total Orders`
- **Column Chart**: `Total Orders` by product category 
- **Gauges**: `Profit YTD` and `Revenue YTD` against a target of 20% year-on-year growth vs. the same period in the previous year. 
- **Card**: Showing the currently selected store

![Stores Drillthrough](https://github.com/user-attachments/assets/e316b2a9-bfb4-42d6-9832-49c9b5a4247e)

#### Tooltip Setup
Create a custom tooltip page, and copy the profit gauge visual from the drillthrough page, then set the tooltip of the map visual to the tooltip page.

![Stores Map Tooltip](https://github.com/user-attachments/assets/232fd8e9-15b3-4089-8e68-bbfc5645d5cf)

---