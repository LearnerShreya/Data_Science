



## **Chapter 3: PyPlot Functions In-Depth**

**Goal of PyPlot Functions:** To convert raw numbers into pictures (graphs/charts) so you can easily understand, compare, and find trends in data without reading long tables.

### **1. `plt.plot()` - For Line Graphs**
Used to draw a **line graph** by connecting data points. Ideal for visualizing **trends or relationships over time or between two sets of data**.

**Syntax:**
```python
plt.plot(x, y, color='color_name', linestyle='style', linewidth=number, marker='symbol', label='your_label')
```

**Parameters:**
*   `x`, `y`: Your data (lists/arrays).
*   `color`: Color of the line (e.g., `'blue'`, `'green'`, `'#FF0000'`).
*   `linestyle`: `'-'` (solid), `'--'` (dashed), `':'` (dotted), `'-.'` (dash-dot).
*   `linewidth`: Thickness of the line (e.g., `2`).
*   `marker`: Symbol for data points (`'o'`, `'s'`, `'^'`, `'D'`, `'x'`, `'+'`).
*   `label`: Name for the data series (used in legend).

**Practical Example (Monthly Sales):**
```python
import matplotlib.pyplot as plt

months = ['Jan', 'Feb', 'Mar', 'Apr']
sales = [1000, 1500, 1200, 1800]

plt.plot(months, sales, color='blue', linestyle='--', linewidth=2, marker='o', label='2025 Sales Data')
plt.title('Monthly Sales Data Report')
plt.xlabel('Months')
plt.ylabel('Sales')
plt.legend()
plt.grid(True, color='gray', linestyle=':', linewidth=0.5)
plt.show()
```
**Use Case:** Time series analysis (stock prices, weather data).

### **2. `plt.xlabel()` & `plt.ylabel()` - Axis Labels**
Adds descriptive text below the X-axis and beside the Y-axis.

**Syntax:**
```python
plt.xlabel('X-axis Label Text')
plt.ylabel('Y-axis Label Text')
```
**Why use it?** Makes your graph self-explanatory. Anyone (technical or non-technical) can understand what the input and output variables represent.

### **3. `plt.title()` - Graph Title**
Adds a headline at the top of your graph.

**Syntax:**
```python
plt.title('Your Graph Title Here')
```
**Why use it?** Explains what the plot is about. Essential for dashboards, reports, and presentations.

### **4. `plt.legend()` - Legend**
Adds a small box explaining what each line/color represents.

**Syntax:**
```python
plt.legend(loc='upper left', fontsize=12)
```
*   `loc`: Location (`'upper left'`, `'lower right'`, etc.).
*   `fontsize`: Size of the legend text.
*   **Note:** Legend only shows if you set a `label` in your `plot()` command.

### **5. `plt.grid()` - Grid Lines**
Adds horizontal and vertical grid lines in the background for easier point reading.

**Syntax:**
```python
plt.grid(True, color='grey', linestyle=':', linewidth=1)
```

### **6. `plt.xlim()` & `plt.ylim()` - Axis Limits**
Control the range (minimum and maximum) displayed on the X and Y axes.

**Syntax:**
```python
plt.xlim([x_min, x_max])  # e.g., plt.xlim([0, 5])
plt.ylim([y_min, y_max])  # e.g., plt.ylim([0, 2000])
```
**Use Case:** To "zoom in" on a specific area of your data.

### **7. `plt.xticks()` & `plt.yticks()` - Customize Tick Labels**
Replace default numeric ticks with meaningful labels (e.g., "Month 1", "Q1").

**Syntax:**
```python
plt.xticks([1, 2, 3, 4], ['Month 1', 'Month 2', 'Month 3', 'Month 4'])
```
**Why use it?** Adds clarity and professionalism. Makes data easy to read.

### **8. `plt.show()` - Display Plot**
**Essential.** Instructs Python to display the final designed plot on your screen or notebook cell. Without it, the plot won't appear properly.

---

## **Chapter 4: Creating Different Types of Charts**

### **1. Bar Charts (`plt.bar()` & `plt.barh()`)**
**Use Case:** To compare different **categories** side-by-side (e.g., sales by product, scores by student).
**Idea:** The **length/height of the bar** is directly proportional to its value. Our brain quickly identifies bigger vs. smaller bars.

**Syntax:**
```python
plt.bar(x, height, color='color', width=0.8, label='label') # Vertical bars
plt.barh(x, height, color='color', label='label') # Horizontal bars (use 'barh')
```

**Example: Product Sales Comparison**
```python
import matplotlib.pyplot as plt

products = ['Product A', 'Product B', 'Product C', 'Product D']
sales = [1000, 1500, 800, 1200]

plt.bar(products, sales, color='orange', label='Sales 2025')
plt.title('Product Sales Comparison')
plt.xlabel('Product')
plt.ylabel('Sales')
plt.legend()
plt.show()
```

**Key Points for Bar Charts:**
*   Use for **categorical** data.
*   **Always label your axes.**
*   Choose between vertical (`bar`) or horizontal (`barh`) based on readability.

### **2. Pie Charts (`plt.pie()`)**
**Use Case:** To show the **percentage contribution of parts to a whole** (e.g., revenue by region, market share).
**Idea:** Draws a circle divided into slices. Each slice shows a percentage of the whole.

**Syntax:**
```python
plt.pie(values, labels=category_labels, colors=color_list, autopct='%1.1f%%')
```
*   `values`: Data to plot (e.g., revenue per region).
*   `labels`: Names for each slice.
*   `autopct`: Format string to display the **percentage value** on each slice. `'%1.1f%%'` means show 1 digit before and 1 digit after the decimal, followed by a % sign (e.g., 35.7%).

**Example: Revenue Contribution by Region**
```python
import matplotlib.pyplot as plt

regions = ['North', 'South', 'East', 'West']
revenue = [3000, 2000, 1500, 1000]
colors = ['gold', 'skyblue', 'lightgreen', 'coral']

plt.pie(revenue, labels=regions, colors=colors, autopct='%1.1f%%')
plt.title('Revenue Contribution by Region')
plt.show()
```

**Key Points for Pie Charts:**
*   Limit categories to **5-6 max** for clarity.
*   Always use `autopct` to show exact percentages.

### **3. Histograms (`plt.hist()`)**
**Use Case:** To show the **distribution of continuous numerical data** (How spread out is the data? Where is it concentrated?).
**Idea:** Divides data into ranges (called **bins**) and shows the **frequency** (count) of data points in each range. Taller bar = more data points in that range.

**Syntax:**
```python
plt.hist(data, bins=number_of_bins, color='color', edgecolor='color')
```
*   `data`: Your numerical data (list/array).
*   `bins`: Number of ranges/intervals to divide the data into.
*   `edgecolor`: Color of the border around each bar.

**Example: Distribution of Student Scores**
```python
import matplotlib.pyplot as plt

scores = [45, 67, 89, 56, 78, 88, 92, 60, 74, 81, 59, 66, 75, 82, 90, 85, 70, 73, 68, 77]

plt.hist(scores, bins=5, color='purple', edgecolor='black')
plt.title('Score Distribution of Students')
plt.xlabel('Score Range')
plt.ylabel('Number of Students')
plt.show()
```
**Interpretation:** The histogram shows where most students' scores are clustered (e.g., between 70-85). It tells you about the **spread and concentration** of your data.

**Key Points for Histograms:**
*   Use for **continuous numerical data**, not categories.
*   Python automatically calculates ranges if you specify `bins`.

### **4. Scatter Plots (`plt.scatter()`)**
**Use Case:** To visualize the **relationship or correlation between two variables** (e.g., study hours vs. exam score, advertising budget vs. sales). Heavily used in **machine learning** for clustering and regression visualization.
**Idea:** Each data point is plotted as a dot on the graph. The pattern of dots reveals the relationship.

**Syntax:**
```python
plt.scatter(x, y, color='color', marker='symbol', label='label')
```

**Example: Study Time vs. Exam Score**
```python
import matplotlib.pyplot as plt

hours_studied = [1, 2, 3, 4, 5, 6, 7, 8]
exam_scores = [50, 55, 60, 65, 70, 75, 80, 85]

plt.scatter(hours_studied, exam_scores, color='green', marker='o', label='Student Data')
plt.title('Relationship Between Study Time and Exam Score')
plt.xlabel('Hours Studied')
plt.ylabel('Exam Score')
plt.legend()
plt.grid(True)
plt.show()
```
**Interpretation:** An **upward pattern** of dots indicates a **positive relationship** (more study hours → higher scores). A downward pattern indicates a negative relationship. No pattern indicates no relationship.

**Customizing Markers:** Change the `marker` parameter: `'o'` (circle), `'s'` (square), `'^'` (triangle up), `'D'` (diamond), `'x'` (cross), `'+'` (plus).

**Comparing Two Groups on One Scatter Plot:**
```python
# Group 1 (Class A)
plt.scatter([1,2,3], [50,55,60], color='blue', marker='o', label='Class A')
# Group 2 (Class B)
plt.scatter([1,2,3], [45,50,52], color='orange', marker='^', label='Class B')
plt.legend()
plt.show()
```

---

## **Chapter 5: Subplots & Layout Adjustment**

### **What are Subplots?**
A way to place **multiple plots (axes) within a single figure (window/canvas)**. Ideal for **comparing related datasets side-by-side** (e.g., sales chart and expenses chart on the same page).

**Why use Subplots?**
1.  Compare multiple charts easily.
2.  Saves space.
3.  Quickly analyze related datasets together.
4.  Used in **Exploratory Data Analysis (EDA)**, ML model comparison, dashboards, and reports.

### **Two Methods to Create Subplots**

#### **Method 1: The Quick & Easy Way (`plt.subplot()`)**
*   Divides the figure area into a grid (rows x columns).
*   You place plots in specific cells of this grid.

**Syntax:**
```python
plt.subplot(n_rows, n_cols, index)
```
*   `index` specifies the position (1-based numbering, from left to right, top to bottom).

**Example: Line Chart and Bar Chart Side-by-Side**
```python
import matplotlib.pyplot as plt

# Data
x = [1, 2, 3, 4]
y = [10, 25, 15, 30]

# First subplot (1 row, 2 columns, 1st position)
plt.subplot(1, 2, 1)
plt.plot(x, y, color='blue')
plt.title('Line Chart')

# Second subplot (1 row, 2 columns, 2nd position)
plt.subplot(1, 2, 2)
plt.bar(x, y, color='green')
plt.title('Bar Chart')

plt.tight_layout() # Adjusts spacing to prevent overlap
plt.show()
```

#### **Method 2: The Professional, Object-Oriented Way (`plt.subplots()`)**
*   **Recommended** for real projects and interviews.
*   Gives you **precise control** over each subplot (figure and axes objects).
*   You can individually set titles, labels, styles for each axes.

**Syntax:**
```python
fig, ax = plt.subplots(n_rows, n_cols, figsize=(width, height))
# fig -> The whole Figure (window)
# ax -> An array of Axes (plot areas). Use ax[0], ax[1], etc.
```

**Example (Object-Oriented):**
```python
import matplotlib.pyplot as plt

x = [1, 2, 3, 4]
y = [10, 25, 15, 30]

# Create a 1x2 grid of subplots
fig, ax = plt.subplots(1, 2, figsize=(10, 5))

# First axes (ax[0]) - Line plot
ax[0].plot(x, y, color='blue')
ax[0].set_title('Line Plot')

# Second axes (ax[1]) - Bar plot
ax[1].bar(x, y, color='green')
ax[1].set_title('Bar Chart')

plt.tight_layout()
plt.show()
```

**When to use the Object-Oriented method?**
1.  When you need separate titles/labels for each plot.
2.  When you want equal size and control for each part.
3.  For complex layouts and dashboards.

### **`plt.tight_layout()` - Automatic Adjustment**
Automatically adjusts the spacing between subplots to prevent titles, labels, or legends from **overlapping**. Always use `plt.tight_layout()` just before `plt.show()`.

### **Customizing Individual Subplots**
With the object-oriented method, you can customize each subplot precisely.

```python
fig, ax = plt.subplots(1, 2, figsize=(10,5))
ax[0].plot(x, y, color='blue')
ax[0].set_title('Custom Title 1', color='red') # Set title color for first subplot
ax[1].bar(x, y, color='green')
ax[1].set_title('Custom Title 2')
```

### **Setting a Main Title for the Entire Figure**
Use the `Figure` object (`fig`) to set a super-title for all subplots.

```python
fig.suptitle('Comparison of Line and Bar Charts', fontsize=16)
```

---

## **Chapter 6: Saving Your Figures (`plt.savefig()`)**

### **Why Save Figures?**
*   To share charts in reports, presentations, or emails (as image/PDF files).
*   To keep a record of your analysis for future reference.
*   Without saving, plots only appear on screen and disappear when the script ends.

**The Solution:** `plt.savefig()` function saves the current figure to a file on your machine.

### **Syntax & Parameters**
```python
plt.savefig('filename.ext', dpi=300, bbox_inches='tight')
```

**Key Parameters:**
1.  **`filename.ext`:** Name of the output file **with extension**. Supports formats: PNG (`.png`), JPEG (`.jpg`), PDF (`.pdf`), SVG (`.svg`). *Example:* `'line_plot.png'` or `'report.pdf'`.
2.  **`dpi` (Dots Per Inch):** Controls **image resolution**. Higher DPI = clearer, higher-quality image (good for printing/reports). Use `dpi=300` for high quality, `dpi=100` for screen viewing.
3.  **`bbox_inches='tight'`:** Automatically **crops** extra white space around the plot. Makes the saved image neat and clean.

### **Practical Example**
```python
import matplotlib.pyplot as plt

x = [1, 2, 3, 4]
y = [10, 20, 15, 25]

plt.plot(x, y, color='blue', marker='o')
plt.title('A Simple Line Plot')
plt.xlabel('X Axis')
plt.ylabel('Y Axis')

# SAVE the figure BEFORE showing it
plt.savefig('line_plot.png', dpi=300, bbox_inches='tight')

# Then display it
plt.show()
```
This saves a high-resolution PNG file named `line_plot.png` in your current working directory.

### **Best Practices for Saving Figures**
1.  **Order Matters:** Call `plt.savefig()` **before** `plt.show()`. If you call `show()` first, it may create an empty or new figure.
2.  **Use High DPI for Reports:** `dpi=300` is excellent for publications or printed reports.
3.  **Always Crop Whitespace:** Use `bbox_inches='tight'` for a professional, clean look without unnecessary borders.
4.  **Save to Specific Folder:** Provide the full path: `plt.savefig('C:/Reports/my_plot.png')`.

---

## **Project: Netflix Data Visualization**

**Goal:** To better understand Netflix's content library by visualizing data to answer questions like:
*   What type of content does Netflix have? (Movies vs. TV Shows)
*   How has the number of releases changed over the years?
*   Which countries produce the most content?
*   How are content ratings (PG, R, TV-MA) distributed?
*   What is the duration distribution of movies?

**Dataset:** Netflix Titles dataset (~8800 rows) with columns: `show_id`, `type`, `title`, `director`, `cast`, `country`, `release_year`, `rating`, `duration`, `listed_in`, `description`.

### **Project Plan & Steps**
1.  **Load Data** using Pandas.
2.  **Clean Data** (handle missing values, duplicates, fix columns).
3.  **Understand Data** (explore rows, columns, data types).
4.  **Identify Questions to Answer** (listed above).
5.  **Visualize Data** (EDA using Matplotlib).
6.  **Save Visualizations** and create a report.

### **Visualizations to Create:**
1.  **Bar Chart:** Movies vs. TV Shows count (`plt.bar()`).
2.  **Pie Chart:** Percentage of each content rating (`plt.pie()`).
3.  **Line Plot:** Number of releases over the years (`plt.plot()`).
4.  **Histogram:** Distribution of movie durations (`plt.hist()`).
5.  **Scatter Plot (Optional):** Relationship between release year and number of shows.
6.  **Horizontal Bar Chart:** Top 10 countries by number of shows (`plt.barh()`).
7.  **Subplots:** Compare Movies and TV Shows released per year (`plt.subplots()`).

### **Full Project Code Implementation**

```python
# STEP 1: Import Required Libraries
import pandas as pd
import matplotlib.pyplot as plt

# STEP 2: Load the Data
df = pd.read_csv('netflix_titles.csv') # Ensure file is in the same folder

# STEP 3: Clean Data (Drop rows with missing values in key columns)
df = df.dropna(subset=['type', 'title', 'country', 'release_year', 'rating', 'duration'])

# VISUALIZATION 1: Bar Chart - Movies vs. TV Shows
type_counts = df['type'].value_counts()
plt.figure(figsize=(6,4))
plt.bar(type_counts.index, type_counts.values, color=['skyblue', 'orange'])
plt.title('Number of Movies vs TV Shows on Netflix')
plt.xlabel('Type')
plt.ylabel('Count')
plt.tight_layout()
plt.savefig('movies_vs_tv_shows.png', dpi=300, bbox_inches='tight')
plt.show()

# VISUALIZATION 2: Pie Chart - Content Ratings
rating_counts = df['rating'].value_counts()
plt.figure(figsize=(8,6))
plt.pie(rating_counts.values, labels=rating_counts.index, autopct='%1.1f%%', startangle=90)
plt.title('Percentage of Content Ratings on Netflix')
plt.tight_layout()
plt.savefig('content_ratings_pie.png', dpi=300, bbox_inches='tight')
plt.show()

# VISUALIZATION 3: Line Plot - Releases Over Years
release_counts = df['release_year'].value_counts().sort_index()
plt.figure(figsize=(10,6))
plt.plot(release_counts.index, release_counts.values, color='red', marker='o')
plt.title('Release Year vs Number of Shows')
plt.xlabel('Release Year')
plt.ylabel('Number of Shows')
plt.grid(True, linestyle=':', alpha=0.7)
plt.tight_layout()
plt.savefig('release_year_scatter.png', dpi=300, bbox_inches='tight')
plt.show()

# VISUALIZATION 4: Histogram - Movie Durations
# Filter only movies
movie_df = df[df['type'] == 'Movie'].copy()
# Clean duration: remove ' min' and convert to integer
movie_df['duration'] = movie_df['duration'].str.replace(' min', '').astype(int)

plt.figure(figsize=(8,6))
plt.hist(movie_df['duration'], bins=30, color='purple', edgecolor='black')
plt.title('Distribution of Movie Durations (in minutes)')
plt.xlabel('Duration (minutes)')
plt.ylabel('Number of Movies')
plt.tight_layout()
plt.savefig('movie_duration_histogram.png', dpi=300, bbox_inches='tight')
plt.show()

# VISUALIZATION 5: Horizontal Bar Chart - Top 10 Countries
country_counts = df['country'].value_counts().head(10)
plt.figure(figsize=(8,6))
plt.barh(country_counts.index, country_counts.values, color='teal')
plt.title('Top 10 Countries by Number of Shows on Netflix')
plt.xlabel('Number of Shows')
plt.ylabel('Country')
plt.tight_layout()
plt.savefig('top_10_countries.png', dpi=300, bbox_inches='tight')
plt.show()

# VISUALIZATION 6: Subplots - Movies & TV Shows per Year
content_by_year = df.groupby(['release_year', 'type']).size().unstack().fillna(0)

fig, ax = plt.subplots(1, 2, figsize=(12, 5))

# First subplot - Movies
ax[0].plot(content_by_year.index, content_by_year['Movie'], color='blue')
ax[0].set_title('Movies Released per Year')
ax[0].set_xlabel('Year')
ax[0].set_ylabel('Number of Movies')
ax[0].grid(True, linestyle=':', alpha=0.5)

# Second subplot - TV Shows
ax[1].plot(content_by_year.index, content_by_year['TV Show'], color='orange')
ax[1].set_title('TV Shows Released per Year')
ax[1].set_xlabel('Year')
ax[1].set_ylabel('Number of TV Shows')
ax[1].grid(True, linestyle=':', alpha=0.5)

fig.suptitle('Comparison of Movies and TV Shows Released Over Years', fontsize=14)
plt.tight_layout()
plt.savefig('movies_tv_shows_comparison.png', dpi=300, bbox_inches='tight')
plt.show()

print("All visualizations have been created and saved successfully!")
```

### **Key Takeaways from the Project**
*   Applied all core Matplotlib functions (`plot`, `bar`, `barh`, `pie`, `hist`, `scatter`, `subplots`, `savefig`).
*   Combined Pandas for data manipulation with Matplotlib for visualization.
*   Created a professional data analysis report with multiple chart types.
*   Answered business questions visually: Movies > TV Shows, most content is TV-MA rated, releases peaked around 2018-2020, US produces the most content, etc.
*   Saved all charts as high-quality PNG files for sharing and reporting.

---

## **Conclusion & Next Steps**

You have now mastered **Matplotlib** from basic line charts to advanced subplots and saving figures. You understand:
*   The **importance of data visualization**.
*   The **core components** of a Matplotlib figure.
*   How to create **Bar Charts, Pie Charts, Histograms, Scatter Plots, and Line Graphs**.
*   How to create and customize **multiple subplots** in