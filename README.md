# 🍕 Slice & Dice: Pizza Sales Performance Analysis

Slice & Dice is a comprehensive data analysis project that leverages SQL to uncover actionable insights from a year's worth of pizza sales data. This project meticulously tracks KPIs to optimize inventory, staffing, and marketing strategies for a pizza business.

---

## 🚀 Key Business Insights

This project addresses critical business questions through advanced SQL querying:

- **Peak Period Analysis**: Identifies the specific days and hours with the highest order volume to optimize staffing.
- **Top & Bottom Performers**: Calculates the best and worst-selling pizzas to refine the menu.
- **Revenue Distributions**: Tracks average revenue on daily, weekly, and monthly scales.
- **Product Demand**: Analyzes the popularity of different pizza sizes and categories.
- **Operational Efficiency**: Measures monthly order performance and revenue trends.

---

## 📊 SQL Deep Dive

The project includes a robust SQL script (`pizza_Sales.sql`) that covers:
1.  **Data Cleaning**: Handling null values and ensuring data integrity.
2.  **Schema Definition**: Table creation and data type optimization.
3.  **Advanced Analytics**: Complex CTEs (Common Table Expressions) and window functions for ranking performance.

---

## 📁 Project Structure

```bash
├── data/               # Raw Sales Data
│   └── pizza_sales_excel_file.csv
├── sql/                # Analytical SQL Scripts
│   └── pizza_Sales.sql
├── .gitignore          # Git exclusion rules
└── README.md           # Project documentation
```

---

## 🛠️ Tech Stack

- **Database**: MySQL / SQL Server / PostgreSQL
- **Data Engineering**: SQL
- **Dataset**: Comprehensive Pizza Sales CSV (approx. 50k rows)

---

## ⚙️ How to Use

### 1. Database Setup
1. Create a database named `project`.
2. Execute the table creation script found in `sql/pizza_Sales.sql`.

### 2. Data Loading
- Import the `data/pizza_sales_excel_file.csv` into the `pizza_sales` table using your SQL IDE's import wizard or a `LOAD DATA INFILE` command.

### 3. Running Analytics
- Run the queries provided in the `Business tasks` section of the SQL file to generate reports on revenue, peak times, and product performance.

---

## 🤝 Contributing
Feel free to fork this project and submit a Pull Request with additional analytical queries!

---

## 📄 License
This project is licensed under the MIT License.
