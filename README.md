# Databricks Learning - E-Commerce Dataset 🛒

A sample e-commerce dataset for learning Databricks and Apache Spark.

## 📂 Dataset Structure

```
db_test/
├── data/
│   ├── customers.csv      # 20 customers
│   ├── products.csv       # 20 products
│   ├── orders.csv         # 20 orders
│   └── order_items.csv    # 38 line items
└── notebooks/             # Your Databricks notebooks
```

## 📊 Data Schema

### customers.csv
| Column | Type | Description |
|--------|------|-------------|
| customer_id | INT | Unique customer ID |
| first_name | STRING | Customer first name |
| last_name | STRING | Customer last name |
| email | STRING | Email address |
| city | STRING | City |
| state | STRING | State code |
| country | STRING | Country |
| signup_date | DATE | Account creation date |

### products.csv
| Column | Type | Description |
|--------|------|-------------|
| product_id | STRING | Product ID (P001-P020) |
| product_name | STRING | Product name |
| category | STRING | Main category |
| subcategory | STRING | Subcategory |
| price | DECIMAL | Unit price |
| stock_quantity | INT | Available stock |
| supplier | STRING | Supplier name |

### orders.csv
| Column | Type | Description |
|--------|------|-------------|
| order_id | STRING | Order ID (ORD-XXXXX) |
| customer_id | INT | FK to customers |
| order_date | DATE | Order date |
| status | STRING | Pending/Processing/Shipped/Delivered |
| shipping_address | STRING | Delivery address |
| total_amount | DECIMAL | Order total |
| payment_method | STRING | Payment type |

### order_items.csv
| Column | Type | Description |
|--------|------|-------------|
| order_item_id | INT | Line item ID |
| order_id | STRING | FK to orders |
| product_id | STRING | FK to products |
| quantity | INT | Quantity ordered |
| unit_price | DECIMAL | Price per unit |
| subtotal | DECIMAL | Line item total |

## 🚀 Quick Start in Databricks

1. **Connect this repo** to your Databricks workspace (Repos → Add Repo)
2. **Create a notebook** and load the data:

```python
# Load CSV files
customers_df = spark.read.csv("/Workspace/Repos/<your-email>/db_test/data/customers.csv", header=True, inferSchema=True)
products_df = spark.read.csv("/Workspace/Repos/<your-email>/db_test/data/products.csv", header=True, inferSchema=True)
orders_df = spark.read.csv("/Workspace/Repos/<your-email>/db_test/data/orders.csv", header=True, inferSchema=True)
order_items_df = spark.read.csv("/Workspace/Repos/<your-email>/db_test/data/order_items.csv", header=True, inferSchema=True)

# Show data
customers_df.show()
```

## 💡 Practice Ideas

- **Joins**: Connect orders with customers and products
- **Aggregations**: Total sales by category, top customers
- **Window Functions**: Running totals, rankings
- **Data Cleaning**: Handle nulls, standardize formats
- **Delta Lake**: Convert CSVs to Delta tables

Happy learning! 🎉
