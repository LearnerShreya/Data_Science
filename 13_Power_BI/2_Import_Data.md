# Chapter 2: Import Data

---

# **Chapter 2: Import Data – Notes**

## **What does “Import Data” mean in Power BI?**

Import Data is the process of bringing data from external sources (files, databases, cloud services, APIs) into Power BI Desktop so it can be cleaned, modeled, analyzed, and visualized.

---

# **Before Importing Data: Two Essential Steps**

### **1) Understanding the Data**

Before loading any dataset, you must:

* Check the structure (rows, columns)
* Understand column meanings
* Identify missing data, duplicates, wrong formats
* Verify data types (dates, numbers, text)
* Remove subtotal rows or merged cells (especially in Excel)

Understanding the dataset prevents modeling errors later.

---

### **2) Transformation using ETL Tool (Power Query)**

Power Query is Power BI’s ETL engine:

* **E**xtract → brings data from source
* **T**ransform → clean, reshape, filter, split, merge
* **L**oad → send clean data into Power BI Model

Power Query tasks include:

* Removing blanks
* Splitting columns
* Changing data types
* Handling errors
* Removing duplicates
* Filtering rows
* Merging multiple files

Power Query is the main tool for preparing clean, analysis-ready data.

---

# **Excel Shortcuts (Useful Before Importing)**

These shortcuts help clean or prepare Excel datasets **before** importing into Power BI.

### **Alt + A + T**

Opens **Text to Columns**
Used to split a column into multiple columns based on a delimiter.

### **Ctrl + Shift + D**

A shortcut that **duplicates the current line/selection** in many editors (VS Code, etc.).
Useful when preparing or reorganizing data before import.

> Not a built-in Excel native shortcut, but common in coding/data environments during preprocessing.

---

# **3 Methods to Import Data in Power BI**

### **Method 1: Home Tab → Get Data**

Located on the Ribbon.

Includes:

* Get Data
* Excel workbook
* SQL Server
* Enter Data
* Recent sources
* OneLake / Dataverse

Most common method for importing files, databases, and cloud connections.

**When to use:**
Whenever you are adding new external datasets.

---

### **Method 2: Data Pane (Right Side)**

On the right, the **Data pane** shows loaded tables.
If no tables exist, it allows users to add new data sources.

Useful when:

* You are already building a report
* You want to bring new tables without switching views

**When to use:**
To add additional data midway through a project.

---

### **Method 3: Canvas Import Tiles**

When a new file is opened, the central canvas shows options:

* Import data from Excel
* Import data from SQL Server
* Paste data into a blank table
* Use sample data
* Get data from another source

Quickest method in new reports.

**When to use:**
When starting a report from scratch.

---

### **Summary Table**

| Method                | Where it appears | Best use case                                      |
| --------------------- | ---------------- | -------------------------------------------------- |
| Home → Get Data       | Top Ribbon       | Importing new data from any supported source       |
| Data Pane → Add Data  | Right Panel      | Adding more tables anytime during report building  |
| Canvas → Import Tiles | Center Screen    | Quickly importing files when starting a new report |

---

# **Common Data Sources**

### **File Sources**

* Excel
* CSV
* Text
* JSON
* XML
* PDF
* Folder (combine multiple files)

### **Database Sources**

* SQL Server
* MySQL
* PostgreSQL
* Oracle
* Snowflake
* Azure SQL DB

### **Online Services**

* SharePoint
* Salesforce
* Web (APIs)
* Azure Storage
* Google Analytics

---

# **Quick Summary**

* Importing data is the first step in building a Power BI report
* Three import methods: Get Data, Data Pane, Canvas Tiles
* Understanding data and ETL transformation are mandatory steps
* Excel shortcuts help in preprocessing datasets
* Navigator window manages preview, selection, and load options
* Clean data → better model → better insights

---