# Make Relationship – Power BI Star Schema Project

A practice project demonstrating how to build a **star schema data model** in Power BI by creating relationships between a central fact table and multiple dimension tables.

## 📁 Project Structure

| File | Type | Description |
|---|---|---|
| `fct_Sales.xlsx` | Fact Table | Transaction-level sales data — Order ID, Date, Customer, Product, Quantity, Unit Price, Discount %, Channel, and Region |
| `dim_Customer.xlsx` | Dimension Table | Customer master data — Customer ID, Name, City, State, and Segment |
| `dim_Product.xlsx` | Dimension Table | Product master data — Product ID, Name, Category, Subcategory, and Cost |
| `dim_Date.xlsx` | Dimension Table | Date lookup table — Year, Month, Quarter, Week, and Day Name (used for time-based analysis) |
| `makereletionship.xlsx` | Power BI Workbook | Combined workbook / data model where relationships between the fact and dimension tables are established |
| `Screenshot 2026-03-29 232457.png` | Reference Image | Screenshot of the Power BI data model / relationships view |

## 🧩 Data Model

This project follows a classic **star schema** design:

```
              dim_Customer
                    |
dim_Date  ----  fct_Sales  ----  dim_Product
                    |
                dim_Region (via fct_Sales)
```

- `fct_Sales` sits at the center and connects to each dimension table via foreign keys (`CustomerID`, `ProductID`, `Date`).
- Each dimension table has a unique key that forms a **one-to-many relationship** with the fact table.

## 🛠️ How the Relationships Were Built (Power BI)

1. Open Power BI Desktop and load all five Excel files (**Home → Get Data → Excel**).
2. Go to **Model View**.
3. Drag `dim_Customer[CustomerID]` onto `fct_Sales[CustomerID]` to create the relationship.
4. Repeat for `dim_Product[ProductID]` → `fct_Sales[ProductID]`.
5. Repeat for `dim_Date[Date]` → `fct_Sales[Date]`.
6. Confirm each relationship is **one-to-many (1:*)** with a single active cross-filter direction.
7. Use the resulting model to build visuals (e.g., sales by category, sales trend by month, sales by customer segment).

## 📊 Tech Stack

- Microsoft Excel (data source files)
- Power BI Desktop (data modeling & relationships)

## 🚀 Getting Started

1. Clone this repository.
2. Open `makereletionship.xlsx` or import all four `dim_*` / `fct_*` files into Power BI Desktop.
3. Recreate the relationships as described above (or verify they already exist in Model View).
4. Build your own visuals on top of the model.

## 📌 Notes

This is a learning/practice project focused on understanding **data modeling fundamentals** — specifically how fact and dimension tables relate to each other in a star schema, which is a core concept in Power BI and data analytics.
