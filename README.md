# W1D1: Python for ML — NumPy Fundamentals

## Objective

This project demonstrates fundamental NumPy operations required for Python-based machine learning.

## Topics Covered

- 1D, 2D, and 3D NumPy arrays
- Array shape verification
- Broadcasting
- Vectorised operations
- Matrix multiplication
- Mean calculation
- Standard deviation
- Correlation analysis

## Dataset

The project uses `organizations.csv` as a real CSV dataset for statistical analysis.

The numerical columns analyzed are:

- Index
- Founded
- Number of employees


## Project Output

=== Array Fundamentals ===


-1D array: [10 20 30 40 50]
1D shape: (5,)

-2D array:
[[1 2 3]
 [4 5 6]]
 
2D shape: (2, 3)

-3D array:
[[[1 2]
  [3 4]]

 [[5 6]
  [7 8]]]
  
3D shape: (2, 2, 2)

=== Array Operations ===

Broadcasting (+5): [15 25 35 45 55]

Vectorised multiplication (*2): [ 20  40  60  80 100]

Vectorised squaring: [ 100  400  900 1600 2500]

Matrix multiplication:

[[19 22]

 [43 50]]

=== Dataset Statistics ===

Columns:

['Index', 'Founded', 'Number of employees']

Mean:

[  50.5  1995.41 4964.86]

Standard deviation:

[  29.01149198   15.74422774 2850.85979949]

Correlation:

[[ 1.         -0.19592172 -0.155571  ]

 [-0.19592172  1.          0.08412164]
 
 [-0.155571    0.08412164  1.        ]]

NumPy fundamentals completed successfully.


## Project Structure

```text
W1D1 Python for ML NumPy Fundamentals/
├── data/
│   └── organizations.csv
├── tests/
├── .venv/
├── numpy_fundamentals.py
├── README.md
└── requirements.txt
