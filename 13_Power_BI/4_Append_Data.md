# Chapter 4: Append Data

---

Appending allows us to combine multiple files or tables by placing their rows one below the other. This is especially useful when you have monthly, yearly, or region-wise files with the same structure. Power BI can automatically append all files in a folder through Power Query.

Appending means **combining data from multiple tables or files by stacking their rows**. It is used when multiple datasets have **similar structures** and need to be merged vertically into a single table.

Appending in Power BI is performed inside **Power Query Editor**, and it is one of the most common steps when working with monthly reports, regional data, or multiple Excel/PDF files.

---

## **1. What is Append in Power BI?**

Append = **Add rows from one table to another table**
This is the same as **UNION** in SQL.

Example:
If you have:

* Sales_Jan
* Sales_Feb
* Sales_Mar

Appending will create:
**Combined_Sales = Jan + Feb + Mar (all rows)**

Append is NOT used to match columns. That is **Merge**.

---

## **2. When Do We Use Append?**

Use Append when:

* You have multiple files (monthly, yearly, region-wise)
* You want to consolidate similar datasets
* The columns are the same or mostly the same
* You want a simpler data model with one master table

Common real-life examples:

* Monthly sales files from Excel
* Daily logs saved in multiple folders
* Multiple PDF invoices with the same structure
* Historical + new data files

---

## **3. How to Append Data in Power Query**

### **A. Basic Append (Two or More Tables)**

Steps:

1. Open Power Query → **Home → Append Queries**
2. Choose:

   * **Two tables**
   * **Three or more tables**
3. Select tables → OK
4. A new **Applied Step** is created
5. Data is combined into one table

You can choose:

* **Append Queries:** modifies the current table
* **Append Queries as New:** creates a new combined table (recommended)

---

## **4. Append Using Folder Method (Most Common Automation Technique)**

### **I. Import Files from a Folder**

* Home → Get Data → More → Folder
* Browse and select the folder path
* Power BI displays file properties (Content, Name, Extension, Date, etc.)
* Do **not** choose *Combine or Load* → click **Transform Data**

---

### **II. Work Inside Power Query (ETL Tool)**

Power Query opens with all files listed and ready for transformation.

---

### **III. Keep Only the Content Column**

* Right-click the **Content** column
* Choose **Remove Other Columns**
  This retains only the binary file data needed for extraction.

---

### **IV. Add a Custom Column to Extract Excel Data**

Go to:

* Add Column → Custom Column

Use the formula:

```
Excel.Workbook([Content])
```

This extracts sheets/tables from each file.

---

### **V. Remove the Binary Content Column**

Delete the original **Content** column since extraction is complete.

---

### **VI. Expand the Workbook Structure**

Click the expand icon on the new Table column.

This reveals:

* Item (Sheet/Table name)
* Kind
* Hidden
* Data (actual table content)

---

### **VII. Keep Only Required Columns**

Usually:

* Keep **Data**
* Optionally keep **Item** if you want to know the sheet name

To select multiple columns:

* Hold **Ctrl** → click column headers
* Right-click → Remove Other Columns

---

### **VIII. Expand the Data Column**

Click the expand icon on the **Data** column to load all rows from each file.

This automatically appends (stacks) the data from every file in the folder.

---

### **IX. Assign Proper Headers**

Go to:

* Home → Use First Row as Headers

This converts the first row into column names.

---

### **X. Rename Columns (Assign Correct Column Names)**

After headers are set:

* Double-click a column header or right-click → **Rename** to give meaningful column names.
* If multiple columns need renaming quickly:

  * Right-click → **Transform → Rename** (or use the column header menu)
* Keep names consistent across queries (same spelling & casing) so future appends/joins work cleanly.

---

### **XI. Rename Query and Table Names (Organize & Identify)**

* In **Query Settings** (right pane) change the **Query Name** to something descriptive (e.g., `Combined_Sales_Folder`).
* After loading to the model, open the **Fields** pane and rename the table if needed to match your naming convention.
  Good naming helps when building relationships and dashboards.

---

### **XII. Edit Query / Advanced Changes**

If you need to tweak steps or logic:

* Use **Query Settings → Applied Steps** to reorder, edit, or remove steps.
* For advanced edits, use **Home → Advanced Editor** to view/edit the M code directly.
* Use **Refresh Preview** if you change parameters or paths.

---

### **XIII. Check Data Quality**

Turn on:

* View → Column Quality

This highlights:

* Valid rows
* Errors
* Empty values

Use these indicators to spot issues early.

---

### **XIV. Remove Errors**

If any errors appear:

* Click the small error icon in a column → **Remove Errors**
  Or right-click the column → **Remove Errors**

---

### **XV. Final Cleanups**

* Set correct **Data Types** for each column (Home → Data Type)
* Remove any extra columns or rows you don't need
* Apply any final transforms (trim, clean, replace values, etc.)

---

### **XVI. Close & Apply (Load Data to Model)**

When everything is ready:

* Home → **Close & Apply**
  This saves the query changes and loads the appended dataset into the Power BI model.

---

### **XVII. Result & Automation**

* All files from the folder are now combined into one clean, appended table.
* Any new file added to the folder will be included automatically on the next **Refresh**.
* This creates a fully automated pipeline for consolidating data from multiple files.

---
---

## **5. Handling Column Differences During Append**

### **Case 1: Same column names**

* Perfect append
* Rows stack cleanly

### **Case 2: Different column names**

* Power BI creates null values for missing columns

Example:
If File A has “Discount” but File B doesn’t, rows from File B show null in the Discount column.

---

## **6. Append vs Merge (Important Difference)**

| Feature     | Append                   | Merge                      |
| ----------- | ------------------------ | -------------------------- |
| Purpose     | Combine rows             | Combine columns            |
| Works Like  | SQL UNION                | SQL JOIN                   |
| Requirement | Same column structure    | Matching key column        |
| Result      | Larger table (more rows) | Wider table (more columns) |

---

## **7. Applied Steps & Refresh**

* Append becomes part of **Applied Steps**
* You can delete, move, or edit the step anytime
* When source data updates or new files are added:

  * Power BI automatically refreshes
  * The append transformation re-applies

This makes append ideal for automated reporting workflows.

---

## **8. Best Practices for Append**

* Ensure consistent column names in all files
* Use **Promote Headers** after expanding tables
* Remove unnecessary columns before append
* Reassign correct data types after append
* Prefer **Append as New** to protect raw data
* Maintain a structured folder for file storage

---

## **9. Typical Workflow Summary**

1. Import data (table or folder)
2. Keep only necessary columns
3. Expand content to extract tables (if using folder)
4. Append queries
5. Promote headers
6. Fix data types
7. Remove errors
8. Load final appended table

---
