# Chapter 3: Data Transformation

---

# **Chapter 3: Data Transformation – Notes**

Data Transformation in Power BI is the stage where raw data is cleaned, shaped, and prepared before creating visuals. All transformation work is done inside **Power Query Editor**, which acts like an ETL tool and records each step automatically.

---

## **1. Load vs Transform**

When importing data into Power BI, you get two options:

| Option             | Meaning                                     | Best Use Case                                  |
| ------------------ | ------------------------------------------- | ---------------------------------------------- |
| **Load**           | Loads the data directly into the data model | Data is already clean and ready                |
| **Transform Data** | Opens **Power Query Editor**                | Data needs cleaning, shaping, or restructuring |

Power BI uses the term **Queries** for tables inside Power Query.

---

## **2. Entering Power Query**

Home tab → Transform Data
Inside Power Query you see:

* **Queries pane** – list of tables (queries)
* **Data preview**
* **Applied Steps** – each transformation recorded automatically

---

## **3. Basic Checks Before Transforming**

### **A. Column Quality & Distribution**

View tab → enable:

* Column Quality
* Column Distribution
* Column Profile

This helps detect:

* Nulls
* Errors
* Duplicate patterns

### **B. Check through Filters**

You can also apply a filter dropdown to spot:

* Wrong spellings
* Inconsistent values
* Outliers

---

## **4. Key Transformations**

### **A. Remove Unnecessary Data**

* Remove Columns
* Remove Top/Bottom rows
* Remove Blank rows
* Remove Duplicates
* Filter rows

---

### **B. Fix Data Types**

Always assign correct data types:

* Text
* Number
* Decimal
* Date
* Date/Time

Correct types ensure accurate relationships and DAX formulas.

---

### **C. Replace Values**

Two ways:

1. **Home → Replace Values**
2. **Right-click column → Replace Values**

Advanced settings:

* Option: **Match entire cell contents**
  Useful for avoiding accidental partial replacements.

---

### **D. Split and Merge Columns**

* **Split** by delimiter or number of characters
* **Merge** multiple columns into one with a chosen separator

---

### **E. Standardize Text**

* Trim → removes extra leading/trailing spaces
* Clean → removes non-printable characters

These prevent join and grouping issues.

---

### **F. Group By**

Used to summarize data:

* Sum
* Average
* Count
* Minimum
* Maximum

---

### **G. Sort**

Sort columns in ascending or descending order.

---

### **H. Pivot & Unpivot**

* **Pivot:** Turns row values into columns
* **Unpivot:** Converts multiple columns into row entries
  Critical for fixing cross-tab or misaligned data.

---

## **5. Applied Steps & Undoing Changes**

* Every action becomes a new **Applied Step**.
* To undo:

  * Open **Query Settings**
  * Delete or adjust the step
* Power Query replays the step-by-step logic on every refresh.

---

## **6. Close & Apply**

Use **Close & Apply** (top-left corner) to:

* Save changes
* Load the cleaned data into the Power BI model

Changes are not reflected in the model unless applied.

---

## **7. Auto-Refresh with Source Changes**

If you add or update data in the original Excel file:

* Power BI fetches new rows when you **Refresh**
* Transform steps apply automatically on new data

---

## **8. Import Mode vs DirectQuery Mode (SQL Source)**

When connecting to SQL Server, two main modes exist:

### **1. Import Mode**

* Data is copied (imported) into Power BI
* Fast performance in visuals
* Supports full DAX
* Scheduled refresh required

Best for:

* Medium or small datasets
* Heavy analytics

---

### **2. DirectQuery Mode**

* Data stays in SQL
* Power BI sends live queries to the database
* No data storage in the PBIX file

Pros:

* Real-time data
* Suitable for huge databases

Cons:

* Slower visuals (depends on SQL performance)
* Many DAX functions not supported
* Query limits depending on data source

---

### **Difference Summary**

| Feature             | Import Mode        | DirectQuery          |
| ------------------- | ------------------ | -------------------- |
| Data Storage        | Stored inside PBIX | Stored in SQL        |
| Performance         | Fast               | Depends on SQL speed |
| Real-time           | No                 | Yes                  |
| DAX support         | Full               | Limited              |
| File Size           | Larger             | Smaller              |
| Refresh Requirement | Scheduled refresh  | No refresh needed    |

---

## **9. Why Transformation Matters**

Clean data ensures:

* Accurate dashboards
* Correct DAX calculations
* Better performance
* A clear and reliable data model

Transformation is the foundation for successful Power BI development.

---

Here is the **Size & Capacity difference** for Power BI Import Mode vs DirectQuery Mode, explained clearly and concisely.

---

# **Size & Capacity in Power BI (Import vs DirectQuery)**

## **1. Import Mode – Size & Capacity**

* Data is **physically stored** inside the PBIX file.
* The file grows as you import more tables.
* Power BI Desktop can handle large models, but practical performance limits exist.

### **Typical Capacity Limits**

* PBIX file can go up to **hundreds of MBs** comfortably.
* Beyond **1 GB**, performance slows unless extremely optimized.
* In Power BI Service (cloud):

  * **Pro License:** Max dataset size **1 GB (after compression)**
  * **Premium License:** Dataset can go up to **400 GB**

### **Compression Benefit**

Power BI engine (VertiPaq) compresses strongly:
Actual imported data often becomes **5–10 times smaller**.

---

## **2. DirectQuery Mode – Size & Capacity**

* Data is **not stored** inside Power BI.
* Only metadata + schema load into PBIX (very small).
* File size remains tiny (usually **< 10–20 MB**).

### **Capacity Constraints**

* No dataset size limit inside Power BI because data stays in SQL.
* However:

  * SQL Server performance becomes the bottleneck
  * Each visual sends a query to SQL (slower dashboards)

### **Query Limits**

* Power BI limits how many queries can run at once
* Timeout often occurs if SQL is slow or the dataset is huge

---

# **Import Mode vs DirectQuery – Summary**

| **Feature**              | **Import Mode**                  | **DirectQuery**                        |
| ------------------------ | -------------------------------- | -------------------------------------- |
| **Data Storage**         | Stored inside PBIX               | Stored in SQL                          |
| **PBIX File Size**       | Large (compressed data included) | Very small                             |
| **Size Limit – Pro**     | 1 GB                             | Not applicable                         |
| **Size Limit – Premium** | Up to 400 GB                     | Not applicable                         |
| **Performance**          | Fast (in-memory VertiPaq engine) | Slower, depends on SQL speed           |
| **Real-time Support**    | No                               | Yes                                    |
| **DAX Support**          | Full                             | Limited                                |
| **Refresh Requirement**  | Scheduled refresh needed         | No refresh needed (live queries)       |
| **File Size Impact**     | Larger                           | Smaller                                |
| **Best Use Case**        | Small to medium datasets         | Very large databases or real-time data |

---
