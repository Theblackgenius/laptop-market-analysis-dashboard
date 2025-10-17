# 💻 Laptop Market Analysis Dashboard  

### 🔍 Overview  
This project explores laptop pricing, performance, and design trends using **SQL for data cleaning** and **Power BI for interactive dashboards**.  
It demonstrates end-to-end analytics — from transforming messy scraped data into insights, to building dashboards that reveal what drives laptop prices across brands and specifications.  

---

## 🧠 Objectives  
- Clean and model raw laptop data using SQL.  
- Visualize market and performance insights in Power BI.  
- Identify price drivers such as **RAM, GPU, screen type, and weight**.  
- Deliver a clear, business-ready report for decision-makers.  

---

## 🗂️ Dataset  

**Source:** *Laptop Price Dataset (uncleaned)* —  from an online e-commerce website, Kaggle.  
**Link** (https://www.kaggle.com/datasets/ehtishamsadiq/uncleaned-laptop-price-dataset/data)

The uncleaned dataset contained over **1,300 laptop listings**, each with details such as brand, screen size, processor, memory, storage, operating system, and price.  
It included a mix of **categorical** (brand, model name, screen resolution, processor, OS) and **numerical** variables (screen size, memory, storage capacity, price).  

However, the raw dataset was inconsistent and required extensive cleaning. It contained:  
- Missing values in key fields (price, storage, OS).  
- Mixed formats (“8GB” vs “16 GB”).  
- Combined fields (e.g., SSD and HDD data in one column).  
- Duplicates and spacing errors in brand and model names.  

**Target Variable:** `Price` — continuous variable representing laptop cost.  

✅ After cleaning, the dataset became reliable for analysis and visualization in Power BI.  

---

## ⚙️ Data Cleaning (SQL)  

The raw dataset was imported into SQL Server for structured cleaning and transformation before visualization in Power BI.  

**Cleaning Pipeline Overview:**  
1. **Created Staging Tables** — cloned the raw `laptopdata` table into `l_data_staging_1` and `staging_2` to preserve the source while cleaning.  
2. **Removed Duplicates** — used window functions (`ROW_NUMBER() OVER(PARTITION BY ...)`) to identify identical rows and retained only the first instance.  
3. **Standardized Values** — normalized text casing and numeric precision (rounded prices, removed unit suffixes).  
4. **Dropped Redundant Columns** — removed extra index fields from CSV import.  
5. **Profiled Data** — used `SELECT DISTINCT` and summary queries to validate each key field.  
6. **Verified Outputs** — calculated averages and rankings by brand to ensure integrity after cleaning.  

**Example SQL Snippet:**
```sql
-- Identify and remove duplicate rows
WITH DUPES AS (
    SELECT *,
           ROW_NUMBER() OVER (
               PARTITION BY Company, TypeName, Inches, ScreenResolution, Cpu, Ram, Memory, Gpu, OpSys, Weight, Price
           ) AS NUM
    FROM l_data_staging_1
)
DELETE FROM staging_2
WHERE NUM > 1;

-- Round prices and remove redundant columns
UPDATE staging_2 SET Price = CEIL(Price);
ALTER TABLE staging_2
DROP COLUMN `Unnamed: 0`, DROP COLUMN NUM;

-- Validate cleaned data
SELECT DISTINCT Company FROM staging_2;
SELECT Company, CEIL(AVG(Price)) AS AvgPrice
FROM staging_2
GROUP BY Company;
```

✅ **Result:** A deduplicated, normalized, and analysis-ready dataset (`staging_2`) — fully clean and consistent for import into Power BI.  

---

## 📊 Power BI Development  

### Data Model  
- One fact table: `LaptopData` (cleaned and processed).  
- Calculated columns and DAX measures:  
  - `Average Price`  
  - `Price Band`  
  - `Value Score = (RAM * Storage) / Price`  
  - `Average Weight`, `Touchscreen %`, `Avg Price by Brand`  

---

## 🧾 Dashboard Pages  

### **Page 1 – Market Overview**  
**Purpose:** Show the overall laptop market structure.  
**Visuals:**  
- KPI cards – Total Laptops | Min/Max/Avg Price  
- Histogram – *Laptop Price Distribution*  
- Bar Chart – *Average Price by Brand*  
- Donut Chart – *Market Share by Brand*  
**Insight:** Mid-range laptops dominate; Apple and Razer lead the premium segment.  

---

### **Page 2 – Price Drivers**  
**Purpose:** Understand what pushes prices up.  
**Visuals:**  
- Scatter – *Price vs RAM*  
- Bar – *Average Price by Laptop Type*  
- Bar – *Average Price by GPU Brand*  
- Donut – *Operating System Market Share*  
**Insight:** Price rises with RAM and GPU quality; Nvidia and MacOS dominate the premium tier.  

---

### **Page 3 – Design & Build Insights**  
**Purpose:** Explore how design choices affect price and brand strategy.  
**Visuals:**  
- KPI Cards – Average Weight | % Touchscreen | Avg Price (Touch vs Non-Touch)  
- Donut – *Touch vs Non-Touch Share*  
- Bar – *Average Price by Screen Type*  
- Horizontal Bar – *Average Weight by Brand*  
- Scatter – *Weight vs Price*  
- Histogram – *Weight Distribution by Category*  
**Insight:** Lightweight ultrabooks and touchscreen models consistently command higher prices.  


---

### **Page 4 – Executive Dashboard**  
**Purpose:** Summarize all insights for decision-makers.  
**Layout:**  
- KPI Row → Avg Price | Avg RAM | Top GPU | Touch %  
- Three Columns → Market | Performance | Design  
- Insight Box → Key takeaways at bottom  
**Insight:** The laptop market is mid-range heavy; pricing is driven by both performance and design.  

---

## 🧮 Key DAX Measures  

```DAX
Price Band =
SWITCH(TRUE(),
    [Price] < 30000, "<30K (Budget)",
    [Price] <= 60000, "30K–60K (Lower Midrange)",
    [Price] <= 100000, "60K–100K (Upper Midrange)",
    [Price] <= 200000, "100K–200K (Premium)",
    "200K+ (Luxury)"
)

Value Score = DIVIDE([RAM] * [Storage], [Price])
```

---

## 🎨 Design Principles  
- Consistent three-color palette (purple, gray, white).  
- Even grid alignment across visuals.  
- Clear, reader-friendly titles (“Who Dominates Each Price Tier?”).  
- Small insight boxes under charts for storytelling.  

---


## 📈 Key Insights  
- Mid-range laptops (₹30K–₹100K) cover ~70 % of the market.  
- Apple & Razer lead premium; HP & Lenovo dominate mid-tier.  
- Performance (RAM/GPU) and design (weight/touchscreen) drive price.  
- Touchscreen models cost ≈ 30 % more; lightweight ultrabooks offer best value.  

---

## 🧰 Tools & Tech  
**MySQL** · **Power BI** · **DAX** · **Excel**  

---

## 🔮 Future Improvements  
- Add CPU benchmark data for stronger performance scoring.  
- Automate data refresh with Power Query or API.  
- Integrate predictive pricing model (Python + Power BI).  

---

## 🧭 How to Use  
1. Clone or download this repository.  
2. Open `/pbix/Laptop_Market_Analysis_Dashboard.pbix` in **Power BI Desktop**.  
3. Use slicers (Brand, Type, GPU) to explore data interactively.  
4. Review `/sql/cleaning_queries.sql` for all SQL preprocessing logic.  

---


## ✍️ Author  
**Daniel Olanrewaju (2025)**  
🔗 [GitHub](https://github.com/Theblackgenius) | [LinkedIn](https://www.linkedin.com/in/tobisucre/)