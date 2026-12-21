# FADA Lab

Sample Python programs and datasets for foundational data analysis exercises at Malla Reddy Technical Campus (academic year 2026–2027).

## Programs

- **`Program1.py`** reads student marks from `students.csv`, loads college details from `supplementary.json`, calculates totals and grades, and writes `combined_results.json`. It creates the input files with sample data if they are missing.
- **`Program2.py`** explores and cleans retail sales data with pandas, summarizes sales by category, and compares NumPy vectorized calculations with a Python loop. It creates `retail_sales.csv` if missing.
- **`Program3.py`** analyzes study hours and marks, reporting descriptive statistics, pass probabilities, and correlation. It creates `student_performance.csv` if missing.

The CSV and JSON files are included so each program can be run with the supplied sample data.

## Requirements

Python 3. For `Program2.py` and `Program3.py`, install pandas and NumPy:

```bash
python -m pip install pandas numpy
```

## Run

Run a program from this directory:

```bash
python Program1.py
python Program2.py
python Program3.py
```

`Program1.py` writes its combined output to `combined_results.json` in this directory.