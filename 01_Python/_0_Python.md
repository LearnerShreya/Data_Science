# Python

## Content Structure

```
Python Programming
│
├── **Introduction**
│   ├── What is Python and why it is popular
│   ├── History and Origin of Python
│   ├── Python 2 vs Python 3
│   ├── Features of Python & Limitations
│   ├── Major Applications of Python
│   ├── **Python differences from other languages**
│   ├── Installation & Environment Setup
│   ├── Setting up PATH & Environment Variables
│   ├── IDEs → VS Code, PyCharm, Jupyter, IDLE
│   ├── Running Python → Script mode vs Interactive mode
│   └── **Python Interactive Help feature**
│
├── **Python Basics**
│   ├── Keywords & Identifiers
│   ├── Variables & Constants
│   ├── **Multiple assignment**
│   ├── Data Types → int, float, bool, str
│   ├── Type conversion & casting
│   ├── Input & Output
│   ├── Import command
│   ├── Operators → arithmetic, comparison, logical, identity, membership
│   ├── Expressions, precedence, associativity, non-associative operators
│   └── Comments & docstrings
│
├── **Strings**
│   ├── Indexing & slicing
│   ├── Escape sequences
│   ├── String methods
│   ├── Formatting → format(), f-string
│   └── Regular expressions (intro)
│
├── **Collections & Data Structures**
│   ├── List → creation, indexing, methods, list comprehension
│   ├── Tuple → immutable sequences
│   ├── Set → union, intersection, difference
│   ├── Dictionary → keys, values, items, functions & methods of dictionary
│   ├── Stacks & Queues (list / deque)
│   ├── PriorityQueue, Counter, OrderedDict, DefaultDict, namedtuple
│   ├── UserDict, UserList, UserString
│   └── Time complexity intuition for built-in structures
│
├── **Control Flow**
│   ├── if / elif / else
│   ├── for loop
│   ├── while loop
│   ├── break / continue / pass
│   ├── **assert**
│   ├── Enumerate
│   └── Range
│
├── **Functions & Modular Programming**
│   ├── Function definition & parameters
│   ├── Default & keyword arguments
│   ├── *args and **kwargs
│   ├── Lambda expressions
│   ├── Map, filter, reduce
│   ├── Recursion
│   ├── **Pass by value vs Pass by reference (Python evaluation model)**
│   ├── Scope & Lifetime of variables
│   ├── Decorators
│   ├── Built-in functions
│   ├── Modules & Packages (import, **init**)
│   ├── **Module search path**
│   └── **Module reloading**
│
├── **File Handling**
│   ├── open, read, write, close
│   ├── Text files vs binary files
│   ├── **File attributes → mode, encoding**
│   ├── **tell() & seek()**
│   ├── **Renaming & deleting files**
│   ├── CSV & JSON handling
│   ├── Exception-safe file handling using with statement
│   └── Directory operations (os, shutil)
│
├── **Exception Handling**
│   ├── Exceptions & built-in exceptions
│   ├── try / except / else / finally
│   ├── **User-defined exceptions**
│   └── Logging errors
│
├── **Object-Oriented Programming (OOP)**
│   ├── Class & Object
│   ├── Constructor (**init**)
│   ├── Instance vs Class variables
│   ├── Methods → instance, classmethod, staticmethod
│   ├── Accessing & editing attributes
│   ├── Built-in class attributes
│   ├── Inheritance → single, multiple, multilevel
│   ├── Polymorphism
│   ├── Abstraction
│   ├── Encapsulation
│   ├── **Garbage collection**
│   └── **Destroying objects & **del** (destructor)**
│
├── **Advanced OOP & Design Patterns**
│   ├── Magic/Dunder methods
│   ├── Operator overloading
│   ├── Properties & Getters/Setters
│   ├── Composition vs Aggregation
│   ├── SOLID overview
│   └── Common patterns (Singleton, Factory, Observer — basics)
│
├── **Functional Programming (Intermediate)**
│   ├── Immutable style
│   ├── Higher-order functions
│   ├── Closures
│   ├── Iterators & Generators
│   ├── **any() & all()**
│   ├── **with statement (as a context manager beyond file handling)**
│   ├── itertools & functools modules
│   └── **Data compression (intro)**
│
├── Python Standard Modules
│   ├── os, sys
│   ├── math, random, statistics
│   ├── datetime & calendar
│   ├── json, pickle
│   ├── re (regex)
│   ├── collections
│   └── pathlib
│
├── Virtual Environments & Dependency Management
│   ├── venv & virtualenv
│   ├── pip / pipx
│   ├── requirements.txt
│   ├── poetry / pipenv
│   └── Package versioning & upgrades
│
├── Testing
│   ├── unittest
│   ├── pytest
│   ├── mock objects
│   ├── Test-driven development (TDD)
│   └── Code coverage
│
├── Debugging & Performance
│   ├── Debugging (pdb, IDE debuggers)
│   ├── Profiling (cProfile, timeit)
│   ├── Memory optimization
│   ├── Concurrency issues
│   └── Exception diagnosis
│
├── Concurrency & Parallelism
│   ├── Threading
│   ├── Multiprocessing
│   ├── Asyncio
│   ├── Race conditions & GIL
│   └── Queues & IPC
│
├── Networking & Web
│   ├── HTTP requests → requests module
│   ├── REST API consumption
│   ├── Sockets
│   ├── Web scraping → BeautifulSoup, Selenium
│   └── FastAPI / Flask (intro)
│
├── Data & Scientific Computing
│   ├── NumPy
│   ├── Pandas
│   ├── Matplotlib / Seaborn
│   ├── Scikit-learn
│   ├── TensorFlow / PyTorch basics
│   └── Jupyter Notebook / JupyterLab
│
├── Database Connectivity
│   ├── SQLite
│   ├── MySQL / PostgreSQL connectors
│   ├── ORM → SQLAlchemy
│   └── CRUD operations & transactions
│
├── Security & Best Practices
│   ├── Environment variables (dotenv)
│   ├── Secrets handling
│   ├── Dependency vulnerabilities
│   ├── Linting → Flake8, Pylint
│   ├── Formatter → Black, isort
│   └── Type checking → mypy
│
├── Packaging & Deployment
│   ├── Setup.py & pyproject.toml
│   ├── Building modules & wheels
│   ├── Publishing to PyPI
│   ├── Dockerizing Python apps
│   ├── CI/CD basics
│   └── Cloud deployment (overview)
│
└── **Real-World Python Applications**
├── Automation & scripting
├── APIs & Backend Development
├── Data Science & Machine Learning
├── Computer Vision
├── NLP & Speech
├── Cybersecurity scripting
├── IoT & Arduino / Raspberry Pi
└── Desktop / GUI apps (Tkinter / PyQt)
```