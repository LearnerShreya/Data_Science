# Pandas

## Content Structure

Pandas (Python Data Analysis Library)
│
├── Introduction
│   ├── What is Pandas and Why it is used
│   ├── Series vs DataFrame
│   ├── Data Structures under the hood (NumPy dependency)
│   ├── Installation and Importing
│   └── Reading documentation basics
│
├── Creating Data
│   ├── From Lists, Dictionaries, Tuples
│   ├── From NumPy Arrays
│   ├── From CSV / Excel / JSON / SQL / HTML / Pickle
│   ├── read_clipboard, read_table
│   └── Data Import Options (sep, header, names, index_col, dtype, na_values etc.)
│
├── Core Attributes & Overview
│   ├── head, tail, sample
│   ├── info, describe
│   ├── shape, size, ndim
│   ├── dtypes, astype
│   ├── index & columns attributes
│   └── value_counts & nunique
│
├── Indexing, Selection & Filtering
│   ├── Column Selection
│   ├── Row Selection
│   ├── loc (label-based indexing)
│   ├── iloc (integer position-based indexing)
│   ├── At & iat
│   ├── Boolean Filtering
│   ├── Query Function
│   └── isin, between, duplicated
│
├── Data Cleaning & Preprocessing
│   ├── Handling Missing Values (isnull, notnull, fillna, dropna)
│   ├── Removing Duplicates
│   ├── Replacing Values
│   ├── String Operations (.str)
│   ├── DateTime Conversion (to_datetime)
│   ├── Outlier Detection Techniques
│   ├── Categorical Encoding (category dtype, get_dummies)
│   └── Renaming Columns & Indices
│
├── Operations on DataFrames
│   ├── Arithmetic Operations
│   ├── Broadcasting
│   ├── map, apply, applymap
│   ├── vectorization
│   ├── Sorting → sort_values, sort_index
│   ├── Rank function
│   └── eval for faster expressions
│
├── Working with Columns & Rows
│   ├── insert
│   ├── assign
│   ├── drop
│   ├── reorder/rename columns
│   ├── drop_duplicates
│   └── conditional new column creation
│
├── Grouping & Aggregation
│   ├── groupby
│   ├── Multiple aggregations (agg)
│   ├── transform
│   ├── pivot_table
│   ├── crosstab
│   ├── melt
│   ├── Wide vs Long Format
│   └── Window Functions (rolling, expanding, ewm)
│
├── Merging & Combining
│   ├── concat
│   ├── append
│   ├── merge (inner, left, right, outer)
│   ├── join
│   ├── merge_asof
│   └── update
│
├── Time Series & Date Handling
│   ├── DatetimeIndex
│   ├── Resampling & Frequency Conversion (resample)
│   ├── Shifting & Lagging
│   ├── Rolling Time Window
│   ├── Periods vs Timestamps
│   └── Time Zone Handling
│
├── MultiIndex (Hierarchical Indexing)
│   ├── Creating MultiIndex
│   ├── Indexing & Slicing in MultiIndex
│   ├── Stacking & Unstacking
│   ├── Swaplevel & Reorder levels
│   └── MultiIndex Aggregations
│
├── Statistical Operations
│   ├── describe, corr, cov
│   ├── skew, kurt
│   ├── rank
│   ├── diff, pct_change
│   └── clip
│
├── Visualization (with Matplotlib / Seaborn)
│   ├── plot, histogram, boxplot
│   ├── bar, scatter, line
│   ├── area, hexbin, pie
│   └── scatter_matrix
│
├── Performance Optimization
│   ├── Vectorization vs apply vs loops
│   ├── Memory Optimization Techniques
│   ├── Chunking for large datasets
│   ├── Categorical Data Types
│   ├── Sparse Data
│   └── Parallelization (Dask / Modin intro)
│
├── File Handling
│   ├── CSV → to_csv, read_csv
│   ├── Excel → read_excel, to_excel
│   ├── JSON → to_json, read_json
│   ├── SQL → read_sql, to_sql
│   ├── Pickle → to_pickle, read_pickle
│   ├── Parquet → to_parquet, read_parquet
│   └── Feather / ORC formats
│
├── Pandas with Databases & APIs
│   ├── SQLAlchemy Integration
│   ├── Import from MySQL/PostgreSQL
│   ├── REST API JSON parsing
│   └── ETL workflows with Pandas
│
└── Advanced Topics
    ├── Categoricals Deep Dive
    ├── Interval & Timedelta Data Types
    ├── Sparse Matrices Handling
    ├── DataFrame.pipe for clean pipelines
    ├── Parallel and Distributed Pandas (Dask/Modin)
    ├── Pandas Extension Arrays
    ├── pandas-flavor and pandas-profiling
    ├── Data Validation (Pandera, pydantic)
    └── Debugging and Warnings in Pandas
