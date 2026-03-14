# NumPy

## Content Structure

NumPy (Numerical Python)
│
├── Introduction
│   ├── What is NumPy and Why it is used
│   ├── Difference between Python Lists and NumPy Arrays
│   ├── Installation and Importing (pip, conda)
│   ├── ndarray Object Overview
│   └── Memory & Performance Advantages
│
├── Array Creation
│   ├── Using array(), asarray()
│   ├── arange(), linspace(), logspace()
│   ├── zeros(), ones(), full(), empty()
│   ├── eye(), identity(), diag()
│   ├── random Module → rand, randint, randn, random_sample
│   └── From Python Lists, Tuples, and Ranges
│
├── Array Properties & Attributes
│   ├── shape
│   ├── size
│   ├── ndim
│   ├── itemsize
│   ├── dtype
│   ├── astype() for type conversion
│   └── reshape(), ravel(), flatten()
│
├── Indexing & Slicing
│   ├── Basic Indexing
│   ├── Slicing in 1D, 2D, and 3D
│   ├── Negative Indexing
│   ├── Fancy Indexing
│   ├── Boolean Indexing
│   └── Filtering with Conditions
│
├── Operations on Arrays
│   ├── Element-wise Arithmetic
│   ├── Comparison Operations
│   ├── Logical Operations
│   ├── Broadcasting Concept
│   ├── Universal Functions (ufuncs)
│   └── Vectorization
│
├── Mathematical & Statistical Functions
│   ├── sum, mean, median, std, var
│   ├── min, max, argmin, argmax
│   ├── percentile, quantile
│   ├── exp, log, sqrt, power
│   ├── trigonometric Functions
│   └── round, floor, ceil
│
├── Linear Algebra (numpy.linalg)
│   ├── Dot Product
│   ├── Matrix Multiplication
│   ├── Determinant
│   ├── Inverse
│   ├── Transpose
│   ├── Eigenvalues & Eigenvectors
│   └── Norms & Ranks
│
├── Aggregation & Group Operations
│   ├── axis Parameter Explanation
│   ├── cumsum, cumprod
│   ├── histogram
│   ├── bincount
│   ├── unique, count_nonzero
│   └── digitize
│
├── Sorting & Searching
│   ├── sort
│   ├── argsort
│   ├── lexsort
│   ├── partition
│   ├── searchsorted
│   └── argwhere, where
│
├── Reshaping & Combining Arrays
│   ├── reshape, resize, squeeze, expand_dims
│   ├── Transpose, swapaxes, moveaxis
│   ├── Concatenation → concatenate, vstack, hstack, dstack
│   ├── Splitting → split, vsplit, hsplit
│   ├── Tile and Repeat
│   └── Broadcasting Rules Deep Explanation
│
├── Handling Missing / Special Values
│   ├── isnan
│   ├── isinf
│   ├── nan_to_num
│   ├── nanmean, nansum, nanstd
│   └── masked Arrays (ma)
│
├── Memory & Performance
│   ├── In-place Operations
│   ├── Views vs Copies
│   ├── Strides and Data Buffer Layout
│   ├── Vectorized Code vs Loops
│   ├── Memory Footprint Optimization
│   └── Best Practices for Large Arrays
│
├── Random Module (numpy.random)
│   ├── Random Number Generators
│   ├── Seeding for Reproducibility
│   ├── randint, rand, uniform, normal
│   ├── shuffle, permutation
│   ├── choice (Random Sampling)
│   └── Statistical Distributions (binomial, poisson, gamma, etc.)
│
├── File Handling
│   ├── savetxt, loadtxt (CSV/TSV)
│   ├── save, load (NPY and NPZ)
│   ├── genfromtxt for missing data
│   └── memmap (Memory-mapped files for large arrays)
│
├── Interoperability
│   ├── Conversion with Pandas
│   ├── Conversion with Torch / TensorFlow / JAX
│   ├── Integration with C/C++ and Fortran (brief)
│   └── Using NumPy in SciPy and Scikit-learn Pipelines
│
└── Advanced Concepts
    ├── Broadcasting Internals
    ├── Vectorization Best Patterns
    ├── Strided Tricks
    ├── Memory Alignment & C-Style vs F-Style Arrays
    ├── Numba & Cython Acceleration Intro
    └── NumPy Error Handling & Warnings
