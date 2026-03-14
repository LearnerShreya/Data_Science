# Matplotlib

## Content Structure

Matplotlib (Python Data Visualization Library)
│
├── Introduction
│   ├── What is Matplotlib and Why it is used
│   ├── Installation and Importing (pyplot, style)
│   ├── State Machine Interface vs Object-Oriented Interface
│   ├── Figure, Axes, and Axis Explanation
│   └── Anatomy of a Plot
│
├── Basic Plotting
│   ├── Line Plot
│   ├── Scatter Plot
│   ├── Bar Plot (vertical & horizontal)
│   ├── Pie Chart
│   ├── Histogram
│   ├── Box Plot
│   ├── Area Plot
│   └── Stack Plot
│
├── Plot Customization
│   ├── Title, Subtitle
│   ├── xlabel, ylabel
│   ├── xlim, ylim
│   ├── xticks, yticks
│   ├── Tick Rotation & Formatting
│   ├── Legends & Labels
│   ├── Grid
│   ├── Text Annotation
│   ├── Line Styles, Line Width, Color
│   ├── Marker Styles
│   └── alpha (transparency)
│
├── Subplots & Layouts
│   ├── subplot()
│   ├── subplots() (OO interface)
│   ├── add_subplot()
│   ├── sharex, sharey
│   ├── multi-row / multi-column grids
│   ├── adjusting spacing → tight_layout, subplots_adjust
│   └── nested axes and insets
│
├── Styles & Themes
│   ├── Default style vs custom style
│   ├── plt.style.available
│   ├── plt.style.use
│   ├── Seaborn-style plots in Matplotlib
│   └── Creating custom style sheets
│
├── Colors & Colormaps
│   ├── Named colors
│   ├── Hex colors, RGB, RGBA
│   ├── Custom color combinations
│   ├── Colormaps → Sequential, Diverging, Categorical
│   ├── cmap parameter
│   └── colorbar
│
├── 2D & Advanced Charts
│   ├── Step Plot
│   ├── Violin Plot
│   ├── KDE Plot (with seaborn integration)
│   ├── Heatmap
│   ├── Hexbin Plot
│   ├── Contour & Filled Contour Plot
│   ├── Quiver Plot
│   ├── Stream Plot
│   └── Error Bar Plot
│
├── 3D Visualization (mplot3d)
│   ├── 3D Line Plot
│   ├── 3D Scatter Plot
│   ├── 3D Bar Plot
│   ├── 3D Surface Plot
│   ├── Mesh Grid & Wireframe Plot
│   ├── Contour Plot in 3D
│   └── 3D Projections & Colorbars
│
├── Images & Grids
│   ├── imshow
│   ├── matshow
│   ├── interpolation
│   ├── display image matrix from NumPy
│   └── multi-image display grids
│
├── Animation
│   ├── FuncAnimation
│   ├── ArtistAnimation
│   ├── Animation with update function
│   ├── Animating Scatter / Line changes
│   ├── Animation speed control
│   └── Saving animations (GIF, MP4)
│
├── Interactive Features
│   ├── event handling (hover, click)
│   ├── zooming & panning
│   ├── widget sliders
│   ├── check buttons & radio buttons
│   ├── draggable legends & annotations
│   └── using Matplotlib in Jupyter Notebook
│
├── Text, Fonts & Layout
│   ├── TeX formatting in labels
│   ├── font families, sizes
│   ├── multiline text
│   ├── annotations with arrows
│   ├── layout handling → constrained_layout
│   └── watermarking
│
├── Data Integration
│   ├── Plotting with NumPy arrays
│   ├── Plotting with Pandas DataFrames
│   ├── Plotting directly from SQL / CSV / Excel
│   └── Live plotting with streaming data
│
├── Saving & Exporting Figures
│   ├── savefig with DPI & resolution
│   ├── SVG, PDF, PNG, JPG export
│   ├── tight bounding boxes
│   ├── transparent background
│   └── vector vs raster graphics
│
├── Performance Optimization
│   ├── Reducing rendering overhead
│   ├── Blitting (fast animation techniques)
│   ├── Large dataset visualization tricks
│   ├── limiting number of markers
│   ├── using line collections
│   └── GPU acceleration overview
│
└── Advanced Topics
    ├── Object-Oriented Matplotlib Mastery
    ├── Artist Layer & Draw Tree
    ├── Custom Tickers & Formatters
    ├── Creating Custom Plot Types
    ├── Integrating Matplotlib into Dashboards
    ├── Embedding in GUI Apps (Tkinter, PyQt, Streamlit)
    ├── Matplotlib + Plotly + Seaborn comparison
    └── Debugging Matplotlib warnings