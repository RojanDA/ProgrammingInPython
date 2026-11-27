# Python for Data Analytics: Beginner to Intermediate

A complete step-by-step course and setup guide. You will learn Python for data analytics using **Jupyter Notebooks inside VS Code**, with an isolated **`.venv`** virtual environment, **NumPy**, **pandas**, and the rest of the core data stack.

---

## Table of Contents

1. [What You Will Learn](#1-what-you-will-learn)
2. [Download Links (All in One Place)](#2-download-links-all-in-one-place)
3. [Step 1: Install Python](#3-step-1-install-python)
4. [Step 2: Install VS Code](#4-step-2-install-vs-code)
5. [Step 3: Install VS Code Extensions](#5-step-3-install-vs-code-extensions)
6. [Step 4: Create the Course Folder](#6-step-4-create-the-course-folder)
7. [Step 5: Create the `.venv` Virtual Environment](#7-step-5-create-the-venv-virtual-environment)
8. [Step 6: Activate the `.venv`](#8-step-6-activate-the-venv)
9. [Step 7: Install NumPy, pandas and Other Libraries](#9-step-7-install-numpy-pandas-and-other-libraries)
10. [Step 8: Register `.venv` as a Jupyter Kernel](#10-step-8-register-venv-as-a-jupyter-kernel)
11. [Step 9: Create and Run Your First Notebook](#11-step-9-create-and-run-your-first-notebook)
12. [Step 10: Verify Everything Works](#12-step-10-verify-everything-works)
13. [Recommended Folder Structure](#13-recommended-folder-structure)
14. [The Full Course Curriculum](#14-the-full-course-curriculum)
15. [Capstone Projects](#15-capstone-projects)
16. [Daily Workflow Cheat Sheet](#16-daily-workflow-cheat-sheet)
17. [Troubleshooting](#17-troubleshooting)
18. [Free Datasets and Practice Resources](#18-free-datasets-and-practice-resources)
19. [Study Tips](#19-study-tips)

---

## 1. What You Will Learn

By the end of this course you will be able to:

- Write clean Python code (variables, loops, functions, classes, error handling)
- Work with arrays and fast numeric operations using **NumPy**
- Load, clean, transform, group, merge and analyze data using **pandas**
- Visualize data with **Matplotlib** and **Seaborn**
- Run basic statistics and hypothesis tests
- Connect Python to **SQL** databases
- Perform full exploratory data analysis (EDA) and present insights
- Build portfolio projects ready for a Data Analyst job application

**Prerequisites:** none. A computer (Windows, macOS or Linux) and an internet connection are enough.

---

## 2. Download Links (All in One Place)

| Tool | Purpose | Link |
|------|---------|------|
| Python | Programming language | https://www.python.org/downloads/ |
| VS Code | Code editor | https://code.visualstudio.com/download |
| Git (optional) | Version control | https://git-scm.com/downloads |
| Python extension | VS Code Python support | https://marketplace.visualstudio.com/items?itemName=ms-python.python |
| Jupyter extension | Notebooks in VS Code | https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter |
| Pylance extension | Smart code completion | https://marketplace.visualstudio.com/items?itemName=ms-python.vscode-pylance |
| NumPy docs | Reference | https://numpy.org/doc/stable/ |
| pandas docs | Reference | https://pandas.pydata.org/docs/ |
| Matplotlib docs | Reference | https://matplotlib.org/stable/ |
| Seaborn docs | Reference | https://seaborn.pydata.org/ |
| SciPy docs | Reference | https://docs.scipy.org/doc/scipy/ |
| scikit-learn docs | Reference | https://scikit-learn.org/stable/ |
| Kaggle datasets | Practice data | https://www.kaggle.com/datasets |

NumPy, pandas and the other libraries are **not** downloaded from a website. You install them with `pip` inside your `.venv` (Step 7).

---

## 3. Step 1: Install Python

### Windows

1. Open https://www.python.org/downloads/ and click **Download Python 3.x.x** (use the latest stable 3.12 or 3.13; avoid pre-release versions).
2. Run the installer.
3. **IMPORTANT:** on the first screen, tick **"Add python.exe to PATH"** at the bottom, then click **Install Now**.
4. When it finishes, click **Close**.
5. Open **Command Prompt** or **PowerShell** and check:

```powershell
python --version
pip --version
```

You should see something like `Python 3.12.x`. If `python` is not recognized, try `py --version`. If that works, use `py` instead of `python` in all commands below. If neither works, reinstall and make sure the PATH box is ticked.

### macOS

1. Download the macOS installer from https://www.python.org/downloads/ and run it.
2. Check in Terminal:

```bash
python3 --version
pip3 --version
```

On macOS and Linux use `python3` and `pip3` for commands outside the virtual environment. Inside the activated `.venv`, plain `python` and `pip` work.

### Linux (Ubuntu/Debian)

```bash
sudo apt update
sudo apt install python3 python3-pip python3-venv -y
python3 --version
```

---

## 4. Step 2: Install VS Code

1. Go to https://code.visualstudio.com/download
2. Download the installer for your operating system.
3. **Windows:** during setup, tick these options:
   - Add "Open with Code" action to Windows Explorer file context menu
   - Add "Open with Code" action to Windows Explorer directory context menu
   - Add to PATH
4. Finish the installation and open VS Code.

---

## 5. Step 3: Install VS Code Extensions

1. In VS Code, click the **Extensions** icon in the left sidebar (or press `Ctrl+Shift+X`).
2. Search for and install each of these (all by Microsoft):
   - **Python** (`ms-python.python`)
   - **Jupyter** (`ms-toolsai.jupyter`)
   - **Pylance** (`ms-python.vscode-pylance`), usually installed automatically with Python
3. Optional but helpful:
   - **Rainbow CSV** (makes CSV files readable)
   - **Data Wrangler** (`ms-toolsai.datawrangler`), a visual pandas data viewer
4. Restart VS Code after installing.

The Jupyter extension already includes the notebook interface (cells, outputs, variable viewer). You do **not** need to install the separate "Jupyter Notebook" web app.

---

## 6. Step 4: Create the Course Folder

Pick a location you will remember, for example `Documents`.

### Option A: Using File Explorer / Finder

1. Create a new folder named `python-data-analytics`.
2. Open VS Code, then **File > Open Folder...** and select that folder.
3. Click **Yes, I trust the authors** if prompted.

### Option B: Using the terminal

**Windows (PowerShell):**

```powershell
cd $HOME\Documents
mkdir python-data-analytics
cd python-data-analytics
code .
```

**macOS / Linux:**

```bash
cd ~/Documents
mkdir python-data-analytics
cd python-data-analytics
code .
```

`code .` opens the current folder in VS Code. If the `code` command is not found, reopen VS Code, press `Ctrl+Shift+P` (`Cmd+Shift+P` on macOS), and run **Shell Command: Install 'code' command in PATH**.

### Open the VS Code terminal

Inside VS Code press **Ctrl + `** (backtick) or use **Terminal > New Terminal**. Make sure the terminal path ends with `python-data-analytics`. All following commands run here.

---

## 7. Step 5: Create the `.venv` Virtual Environment

A virtual environment is an isolated Python installation just for this project. It keeps your libraries separate from other projects and prevents version conflicts.

Run in the VS Code terminal, inside your course folder:

**Windows:**

```powershell
python -m venv .venv
```

**macOS / Linux:**

```bash
python3 -m venv .venv
```

After a few seconds a new `.venv` folder appears in your project. Do not edit or move files inside it.

If VS Code shows a popup *"We noticed a new environment has been created. Do you want to select it for the workspace folder?"*, click **Yes**.

---

## 8. Step 6: Activate the `.venv`

Activation makes `python` and `pip` in your terminal use the `.venv` copy.

**Windows PowerShell:**

```powershell
.venv\Scripts\Activate.ps1
```

**Windows Command Prompt (cmd):**

```cmd
.venv\Scripts\activate.bat
```

**macOS / Linux:**

```bash
source .venv/bin/activate
```

When it works, your terminal prompt starts with `(.venv)`:

```
(.venv) PS C:\Users\you\Documents\python-data-analytics>
```

### Windows error: "running scripts is disabled on this system"

Run this once in PowerShell, then activate again:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

Type `Y` and press Enter. (Alternative: switch the VS Code terminal to Command Prompt and use `activate.bat`.)

### Confirm you are using the .venv Python

```powershell
python -c "import sys; print(sys.executable)"
```

The path printed must contain `.venv`.

### To leave the environment later

```bash
deactivate
```

---

## 9. Step 7: Install NumPy, pandas and Other Libraries

With `(.venv)` active, first upgrade pip:

```bash
python -m pip install --upgrade pip
```

Install the two core libraries:

```bash
pip install numpy pandas
```

Install the full data analytics toolkit:

```bash
pip install numpy pandas matplotlib seaborn scipy scikit-learn openpyxl sqlalchemy jupyter ipykernel
```

What each one is for:

| Library | Purpose |
|---------|---------|
| `numpy` | Fast arrays and numerical computing |
| `pandas` | DataFrames: loading, cleaning and analyzing tabular data |
| `matplotlib` | Core plotting library |
| `seaborn` | Statistical charts built on Matplotlib |
| `scipy` | Statistics and scientific functions |
| `scikit-learn` | Machine learning (useful later) |
| `openpyxl` | Read and write Excel `.xlsx` files with pandas |
| `sqlalchemy` | Connect Python to SQL databases |
| `ipykernel` | **Required** to run the `.venv` as a Jupyter kernel |
| `jupyter` | Jupyter tooling (optional in VS Code, but handy) |

### Save your libraries to `requirements.txt`

```bash
pip freeze > requirements.txt
```

Anyone (or you, on another computer) can recreate the same setup with:

```bash
pip install -r requirements.txt
```

### Check installed versions

```bash
pip list
```

---

## 10. Step 8: Register `.venv` as a Jupyter Kernel

A **kernel** is the Python engine that runs your notebook cells. You must tell VS Code to use the Python inside `.venv`.

### Part A: Install ipykernel (if you did not already)

```bash
pip install ipykernel
```

### Part B (optional but recommended): Register a named kernel

```bash
python -m ipykernel install --user --name=python-data-analytics --display-name "Python (Data Analytics .venv)"
```

This makes a kernel called **Python (Data Analytics .venv)** appear in kernel lists.

### Part C: Select the kernel inside VS Code

1. Create or open a notebook (see Step 9).
2. Click **Select Kernel** in the top-right corner of the notebook.
3. Choose **Python Environments...**
4. Pick the one marked **`.venv`** (path like `.\.venv\Scripts\python.exe` or `./.venv/bin/python`).
   - Or pick **Jupyter Kernel...** and choose **Python (Data Analytics .venv)** if you did Part B.
5. The top-right now shows `.venv (Python 3.x.x)`.

If the `.venv` is not listed:

1. Press `Ctrl+Shift+P` and run **Python: Select Interpreter**.
2. Choose **Enter interpreter path... > Find...** and select:
   - Windows: `python-data-analytics\.venv\Scripts\python.exe`
   - macOS / Linux: `python-data-analytics/.venv/bin/python`
3. Run **Developer: Reload Window**, then select the kernel again.

---

## 11. Step 9: Create and Run Your First Notebook

1. In VS Code, press `Ctrl+Shift+P` and run **Create: New Jupyter Notebook**.
   - Or create a file named `01_first_notebook.ipynb` in the folder.
2. Save it (`Ctrl+S`) inside `python-data-analytics`.
3. Select the `.venv` kernel (Step 8, Part C).
4. In the first cell type:

```python
print("Hello, Data Analytics!")
```

5. Press **Shift + Enter** to run the cell and move to the next one.

### Notebook basics

| Action | Shortcut |
|--------|----------|
| Run cell | `Ctrl + Enter` |
| Run cell and go to next | `Shift + Enter` |
| Add cell below | `B` (command mode) |
| Add cell above | `A` (command mode) |
| Delete cell | `D D` (command mode) |
| Switch cell to Markdown | `M` (command mode) |
| Switch cell to Code | `Y` (command mode) |
| Command mode / Edit mode | `Esc` / `Enter` |
| Restart kernel | Click **Restart** in the toolbar |

Use **Markdown cells** for notes and headings, and **Code cells** for Python.

---

## 12. Step 10: Verify Everything Works

Paste this into a notebook cell and run it:

```python
import sys
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

print("Python executable:", sys.executable)
print("NumPy version:", np.__version__)
print("pandas version:", pd.__version__)

arr = np.array([1, 2, 3, 4, 5])
print("Mean:", arr.mean())

df = pd.DataFrame({"name": ["Asha", "Ravi", "Sita"], "score": [88, 92, 79]})
display(df)

df.plot(kind="bar", x="name", y="score")
plt.title("Test Chart")
plt.show()
```

Success checklist:

- `sys.executable` shows a path that contains `.venv`
- NumPy and pandas versions print without errors
- A DataFrame table and a bar chart appear below the cell

If all three are true, your setup is complete.

---

## 13. Recommended Folder Structure

```
python-data-analytics/
├── .venv/                    <- virtual environment (do not edit)
├── data/
│   ├── raw/                  <- original datasets (never modify)
│   └── processed/            <- cleaned datasets you create
├── notebooks/
│   ├── 01_python_basics.ipynb
│   ├── 02_data_structures.ipynb
│   ├── 03_functions_and_oop.ipynb
│   ├── 04_numpy.ipynb
│   ├── 05_pandas_basics.ipynb
│   ├── 06_data_cleaning.ipynb
│   ├── 07_pandas_advanced.ipynb
│   ├── 08_visualization.ipynb
│   ├── 09_statistics.ipynb
│   ├── 10_sql_with_python.ipynb
│   └── 11_eda_workflow.ipynb
├── projects/
│   ├── project_01_sales_analysis/
│   ├── project_02_customer_segmentation/
│   └── project_03_capstone/
├── requirements.txt
├── .gitignore
└── README.md
```

Create a `.gitignore` file (if you use Git) containing at least:

```
.venv/
__pycache__/
.ipynb_checkpoints/
data/raw/
```

---

## 14. The Full Course Curriculum

Suggested pace: **10 to 12 weeks**, about 1 to 2 hours per day. Do every exercise yourself and type the code instead of copy-pasting.

### Module 1: Python Fundamentals (Week 1)

**Topics**
- Running code, `print()`, comments
- Variables and data types: `int`, `float`, `str`, `bool`, `None`
- Type conversion (`int()`, `str()`, `float()`)
- Operators: arithmetic, comparison, logical, assignment
- String methods and f-strings
- Getting input with `input()`
- Conditional statements: `if`, `elif`, `else`
- Loops: `for`, `while`, `break`, `continue`, `range()`

**Practice**
- Temperature converter
- Simple grade calculator with letter grades
- FizzBuzz
- Multiplication table generator

### Module 2: Data Structures (Week 2)

**Topics**
- Lists: indexing, slicing, methods (`append`, `pop`, `sort`, `extend`)
- Tuples and immutability
- Dictionaries: keys, values, `.items()`, nested dictionaries
- Sets: uniqueness, union, intersection
- List, dictionary and set comprehensions
- Iterating with `enumerate()` and `zip()`
- Sorting with `sorted()` and `key=`

**Practice**
- Word frequency counter
- Remove duplicates from a list
- Group students by grade using a dictionary
- Merge two dictionaries

### Module 3: Functions, Modules and Error Handling (Week 3)

**Topics**
- Defining functions, parameters, default arguments, return values
- `*args` and `**kwargs`
- Scope (local vs global)
- `lambda` functions, `map()`, `filter()`
- Importing modules, the standard library (`math`, `random`, `datetime`, `os`, `json`, `csv`)
- Reading and writing files with `with open()`
- Exceptions: `try`, `except`, `finally`, `raise`
- Intro to classes and objects (`__init__`, methods, attributes)

**Practice**
- Reusable statistics helper functions (mean, median, mode)
- Read a CSV with the `csv` module and compute totals
- Safe number-input function with error handling
- A simple `BankAccount` class

### Module 4: NumPy (Week 4)

**Topics**
- Why NumPy is faster than lists
- Creating arrays: `np.array`, `zeros`, `ones`, `arange`, `linspace`, `random`
- Shape, dtype, `reshape`, `ndim`, `size`
- Indexing, slicing, boolean masking, fancy indexing
- Vectorized operations and broadcasting
- Aggregations: `sum`, `mean`, `std`, `min`, `max`, `argmax`, with `axis`
- Sorting, `unique`, `where`, `cumsum`
- Stacking and splitting: `concatenate`, `vstack`, `hstack`
- Handling missing values with `np.nan`
- Matrix basics: dot product, transpose

**Practice**
- Normalize a dataset (min-max and z-score)
- Simulate 1,000 dice rolls and analyze the distribution
- Replace outliers using boolean masks
- Compare list vs array speed using `%timeit`

### Module 5: pandas Fundamentals (Weeks 5 to 6)

**Topics**
- `Series` and `DataFrame`
- Loading data: `read_csv`, `read_excel`, `read_json`
- Inspecting: `head`, `tail`, `info`, `describe`, `shape`, `columns`, `dtypes`
- Selecting: `df["col"]`, `df[["a","b"]]`, `loc`, `iloc`
- Filtering with conditions, `&`, `|`, `isin`, `between`, `query`
- Sorting: `sort_values`, `sort_index`
- Creating and modifying columns, `rename`, `drop`
- `value_counts`, `unique`, `nunique`
- Saving data: `to_csv`, `to_excel`

**Practice**
- Load any Kaggle CSV and answer 10 questions about it
- Find the top 10 records by a metric
- Create a new "profit margin" column

### Module 6: Data Cleaning (Week 6)

**Topics**
- Finding missing values: `isna`, `isnull`, `notna`
- Handling them: `dropna`, `fillna`, interpolation, choosing a strategy
- Duplicates: `duplicated`, `drop_duplicates`
- Fixing data types: `astype`, `to_numeric`, `to_datetime`
- String cleaning with `.str` (`strip`, `lower`, `replace`, `contains`, `split`, regex basics)
- Detecting outliers (IQR method, z-score)
- Standardizing categories and inconsistent labels
- Renaming and reordering columns
- Validating results with assertions and sanity checks

**Practice**
- Clean a deliberately messy dataset (dirty names, mixed date formats, blanks)
- Write a reusable `clean_dataframe()` function

### Module 7: Advanced pandas (Weeks 7 to 8)

**Topics**
- `groupby` with `agg`, multiple aggregations, named aggregations
- `transform` and `apply`
- Pivot tables: `pivot_table`, `pivot`, `melt`, `crosstab`
- Combining data: `merge` (inner, left, right, outer), `join`, `concat`
- Working with dates: `dt` accessor, resampling, rolling windows, `shift`, `pct_change`
- Binning with `cut` and `qcut`
- MultiIndex basics
- Window functions: rolling mean, expanding, cumulative sums, ranking
- Performance tips: vectorization over loops, categorical dtype, `chunksize`

**Practice**
- Monthly sales trend with a 3-month rolling average
- Merge customers, orders and products tables
- Top-N per group (best product in each category)
- Cohort-style retention table

### Module 8: Data Visualization (Week 8)

**Topics**
- Matplotlib: figure, axes, line, bar, scatter, histogram, pie
- Titles, labels, legends, colors, annotations, subplots
- Saving figures with `savefig`
- Seaborn: `histplot`, `boxplot`, `violinplot`, `scatterplot`, `lineplot`, `heatmap`, `pairplot`, `countplot`
- Correlation heatmaps
- Choosing the right chart for the question
- Principles of clear, honest charts (labels, scales, no clutter)

**Practice**
- A 2x2 dashboard of subplots for one dataset
- Correlation heatmap with interpretation
- Distribution comparison across categories with a boxplot

### Module 9: Statistics for Analysts (Week 9)

**Topics**
- Descriptive statistics: mean, median, mode, variance, standard deviation, percentiles
- Distributions: normal, skew, kurtosis
- Correlation vs causation
- Sampling and the central limit theorem
- Confidence intervals
- Hypothesis testing: null and alternative, p-values, t-test, chi-square test
- A/B testing basics
- Introduction to linear regression with `scikit-learn`

**Practice**
- Run an A/B test on a conversion dataset using `scipy.stats`
- Fit a simple regression and interpret the coefficients

### Module 10: SQL with Python (Week 10)

**Topics**
- Connecting to SQLite, MySQL or PostgreSQL with `sqlalchemy`
- `pd.read_sql` and `df.to_sql`
- Writing SQL queries inside Python
- Combining SQL for extraction with pandas for analysis
- Parameterized queries (avoid SQL injection)

**Practice**
- Load a CSV into SQLite, query it, then analyze the results in pandas

### Module 11: Full EDA Workflow (Week 11)

**Topics**
- The analysis process: ask a question, collect data, clean, explore, analyze, communicate
- Structuring a notebook with Markdown headings
- Writing insights and recommendations, not just code
- Reproducibility: fixed seeds, clear data sources, `requirements.txt`
- Exporting a notebook to HTML or PDF
- Publishing work on GitHub

### Module 12: Portfolio and Job Readiness (Week 12)

- Polish 3 projects with clear README files
- Write business-style summaries (problem, method, findings, recommendation)
- Practice interview questions on Python, pandas and statistics
- Build your GitHub profile and a LinkedIn project section

---

## 15. Capstone Projects

Pick at least three. Each should include a business question, a cleaning step, visualizations, and written conclusions.

1. **Sales Performance Analysis**: revenue by region, product and month; find top customers and seasonal trends.
2. **Customer Segmentation**: RFM (recency, frequency, monetary) analysis using pandas groupby and quantiles.
3. **Public Health or Population Data**: clean and compare indicators across countries over time.
4. **E-commerce Funnel and A/B Test**: conversion rates and statistical significance.
5. **Financial Transactions Analysis**: patterns, outliers and anomaly flags (for example, the PaySim dataset on Kaggle).
6. **Your Own Topic**: scrape or download data about something you care about (sports, movies, local prices).

---

## 16. Daily Workflow Cheat Sheet

Every time you return to study:

1. Open VS Code, then **File > Open Folder** and choose `python-data-analytics`.
2. Open a terminal (`Ctrl + `` ` ``).
3. Activate the environment:
   - Windows PowerShell: `.venv\Scripts\Activate.ps1`
   - macOS / Linux: `source .venv/bin/activate`
4. Open a notebook and confirm the top-right kernel says `.venv`.
5. Study, run cells, save with `Ctrl+S`.
6. When you install a new library, run `pip freeze > requirements.txt`.

Handy commands:

| Task | Command |
|------|---------|
| Install a library | `pip install package_name` |
| Install a specific version | `pip install pandas==2.2.3` |
| Upgrade a library | `pip install --upgrade pandas` |
| Uninstall a library | `pip uninstall package_name` |
| List installed libraries | `pip list` |
| Save libraries | `pip freeze > requirements.txt` |
| Install from file | `pip install -r requirements.txt` |

Handy notebook magics:

```python
%timeit sum(range(1000))      # time a statement
%matplotlib inline            # show plots inside the notebook
pd.set_option("display.max_columns", None)   # show all columns
```

---

## 17. Troubleshooting

**`python` is not recognized (Windows)**
Reinstall Python and tick **Add python.exe to PATH**, or use `py` instead of `python`. Restart VS Code afterwards.

**PowerShell blocks `Activate.ps1`**
Run `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser`, or use Command Prompt with `.venv\Scripts\activate.bat`.

**`.venv` kernel not listed in the notebook**
1. Make sure `ipykernel` is installed in the `.venv` (`pip install ipykernel`).
2. Run **Python: Select Interpreter** and pick the `.venv` one.
3. Run **Developer: Reload Window**.
4. Click **Select Kernel > Python Environments** again.

**`ModuleNotFoundError: No module named 'pandas'` (or numpy)**
The notebook is using the wrong kernel. Check the kernel name in the top-right. Run `import sys; print(sys.executable)`; the path must contain `.venv`. Then confirm the library is installed in that environment with `pip list`.

**You installed a library but the notebook does not see it**
Restart the kernel (toolbar > **Restart**). If still failing, install from inside the notebook so it hits the correct environment:

```python
%pip install pandas
```

**`pip install` is very slow or fails**
Check your internet connection, upgrade pip (`python -m pip install --upgrade pip`), and retry. If your network is restricted, try a different network.

**Charts do not appear**
Add `import matplotlib.pyplot as plt` and finish plotting code with `plt.show()`.

**Moved or renamed the project folder and the `.venv` stopped working**
Virtual environments hold absolute paths. Delete the `.venv` folder, create a new one (Step 5), and reinstall with `pip install -r requirements.txt`.

**The notebook feels frozen**
A cell may still be running (look for the spinning icon). Click **Interrupt**, or **Restart** the kernel.

---

## 18. Free Datasets and Practice Resources

**Datasets**
- Kaggle Datasets: https://www.kaggle.com/datasets
- Google Dataset Search: https://datasetsearch.research.google.com/
- UCI Machine Learning Repository: https://archive.ics.uci.edu/
- World Bank Open Data: https://data.worldbank.org/
- Our World in Data: https://ourworldindata.org/
- data.gov: https://data.gov/

**Learning and practice**
- Official Python tutorial: https://docs.python.org/3/tutorial/
- pandas "10 minutes to pandas": https://pandas.pydata.org/docs/user_guide/10min.html
- NumPy absolute beginners guide: https://numpy.org/doc/stable/user/absolute_beginners.html
- Kaggle Learn (free micro-courses): https://www.kaggle.com/learn
- HackerRank Python practice: https://www.hackerrank.com/domains/python
- LeetCode pandas problems: https://leetcode.com/studyplan/introduction-to-pandas/
- VS Code Jupyter documentation: https://code.visualstudio.com/docs/datascience/jupyter-notebooks
- VS Code Python environments documentation: https://code.visualstudio.com/docs/python/environments

---

## 19. Study Tips

- **Type every line yourself.** Copy-pasting teaches you very little.
- **Learn by asking questions of data.** Pick a dataset and ask real questions ("Which month had the highest sales?"), then find the code to answer them.
- **Read error messages from the bottom up.** The last line tells you what went wrong.
- **Practice daily, even 30 minutes.** Consistency beats long, rare sessions.
- **Keep notes in Markdown cells** explaining *why* you did each step, not just what.
- **Use the official docs.** Search "pandas groupby" and read the docs page; this builds a skill employers value.
- **Build in public.** Push finished notebooks to GitHub with a clear README for each project.
- **Revisit old notebooks** after two weeks and try to improve them.

---

Happy learning, and good luck on your Data Analyst journey!