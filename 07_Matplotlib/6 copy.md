Below are **clean, structured English notes** written **strictly from the provided content**, with **a few added clarifications only where necessary**.
Language is simple, explanatory, and exam friendly.

---

# **CHAPTER 6**

## **Plotting Bar Charts, Pie Charts, and Histograms**

In this chapter, we learn three very important and widely used data visualization techniques in Matplotlib:

1. **Bar Charts**
2. **Pie Charts**
3. **Histograms**

These charts help us understand data visually instead of reading long numerical tables. Visual representation makes comparison faster, easier, and less error prone.

---

## **6.1 Why Do We Need These Charts?**

When data is small, reading numbers may be manageable.
But in real life, data can contain hundreds or thousands of values.

Problems with raw data:

* Hard to compare values
* Time consuming
* Boring and error prone
* Important patterns can be missed

Charts solve these problems by:

* Showing comparisons instantly
* Highlighting maximum and minimum values
* Making patterns visually clear

---

## **6.2 Bar Charts**

### **What is a Bar Chart?**

A bar chart represents data using **rectangular bars**.
The **length or height of each bar** is directly proportional to the value it represents.

Bar charts are mainly used for **category comparison**.

---

### **When to Use a Bar Chart?**

Use a bar chart when:

* Data is **categorical** (products, months, categories, regions, etc.)
* You want to **compare values side by side**
* Data is **not continuous**

Example:

* Sales of different products
* Marks of students in different subjects
* Revenue from different categories

---

### **Example Scenario**

Suppose we have sales data of four products:

| Product | Sales |
| ------- | ----- |
| A       | 1000  |
| B       | 1500  |
| C       | 800   |
| D       | 1200  |

Comparing these values using numbers is difficult.
A bar chart makes comparison quick and clear.

---

### **Syntax of Bar Chart**

```python
plt.bar(x, height, color='color name', width=value, label='label name')
```

---

### **Example Code**

```python
import matplotlib.pyplot as plt

product = ['A', 'B', 'C', 'D']
sales = [1000, 1500, 800, 1200]

plt.bar(product, sales, color='orange', label='Sales 2025')

plt.xlabel('Product')
plt.ylabel('Sales')
plt.title('Product Sale Comparison')
plt.legend()

plt.show()
```

---

### **Key Points About Bar Charts**

* Taller bar means higher value
* Shorter bar means lower value
* Always label X and Y axes
* Use legend for clarity
* Bar charts can be:

  * Vertical (plt.bar)
  * Horizontal (plt.barh)

---

## **6.3 Pie Charts**

### **What is a Pie Chart?**

A pie chart represents data as **slices of a circle**.
Each slice shows the **percentage contribution** of a category to the whole.

---

### **When to Use a Pie Chart?**

Use a pie chart when:

* You want to show **proportion or percentage**
* Data represents **parts of a whole**
* Number of categories is small (maximum 5–6)

Example:

* Revenue contribution by region
* Percentage of marks scored
* Market share

---

### **Example Scenario**

A company earns revenue from four regions:

| Region | Revenue |
| ------ | ------- |
| North  | 3000    |
| South  | 2000    |
| East   | 1500    |
| West   | 1000    |

We want to know **which region contributes how much percentage** to total revenue.

---

### **Syntax of Pie Chart**

```python
plt.pie(values, labels=label_list, colors=color_list, autopct='%1.1f%%')
```

---

### **Meaning of autopct**

`%1.1f%%` means:

* 1 digit before decimal
* 1 digit after decimal
* Display percentage symbol

Example output: `25.5%`

---

### **Example Code**

```python
import matplotlib.pyplot as plt

regions = ['North', 'South', 'East', 'West']
revenue = [3000, 2000, 1500, 1000]

plt.pie(
    revenue,
    labels=regions,
    autopct='%1.1f%%',
    colors=['gold', 'skyblue', 'lightgreen', 'coral']
)

plt.title('Revenue Contribution By Region')
plt.show()
```

---

### **Key Points About Pie Charts**

* Shows contribution of each category
* Best for percentage based data
* Avoid too many slices
* Always use autopct for clarity

---

## **6.4 Histograms**

### **What is a Histogram?**

A histogram shows the **distribution of numerical continuous data**.
It groups data into **ranges called bins** and displays frequency for each range.

---

### **What is Data Distribution?**

Data distribution means:

* How data is spread across different value ranges
* Where data is concentrated
* Whether data values are close together or far apart

Example:

* Ages: 25, 26, 27 (low spread)
* Ages: 25, 35, 60 (high spread)

---

### **When to Use a Histogram?**

Use histogram when:

* Data is **numerical and continuous**
* You want to see **frequency distribution**
* Categories are not involved

Examples:

* Exam scores
* Ages
* Salaries
* Heights

---

### **Example Scenario**

Marks scored by students in an exam:

We want to know:

* How many students scored between 40–55
* How many between 55–70
* How many between 70–85
* How many between 85–100

This cannot be answered easily by just looking at numbers.

---

### **Syntax of Histogram**

```python
plt.hist(data, bins=number_of_bins, color='colorname', edgecolor='black')
```

---

### **Example Code**

```python
import matplotlib.pyplot as plt

scores = [
    45, 67, 89, 56, 78, 88, 92, 60, 74, 81,
    59, 66, 75, 82, 90, 85, 70, 73, 68, 77
]

plt.hist(scores, bins=5, color='purple', edgecolor='black')

plt.xlabel('Score Range')
plt.ylabel('Number of Students')
plt.title('Score Distribution of Students')

plt.show()
```

---

### **Understanding Histogram Output**

* X-axis shows score ranges (bins)
* Y-axis shows number of students
* Taller bar means more data points in that range
* Height of bar = frequency of values in that range

Python automatically:

* Calculates ranges
* Counts values in each range
* Plots bars accordingly

---

### **Key Points About Histograms**

* Used for continuous numerical data
* Not used for categories
* Bins represent value ranges
* Helps identify data concentration

---

## **6.5 Summary**

| Chart Type | Used For                    |
| ---------- | --------------------------- |
| Bar Chart  | Category comparison         |
| Pie Chart  | Proportion and percentage   |
| Histogram  | Numerical data distribution |

In this chapter, we learned:

* How to plot bar charts
* How to plot pie charts
* How to plot histograms
* When to use each chart
* How to interpret their output

---

If you want, I can next:

* Convert this into **exam ready short notes**
* Add **MCQs**
* Create **practice questions**
* Add **handwritten style explanation**
* Make **interview oriented Q&A**

Just tell me 👍
