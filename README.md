# Mathematical Methods in Engineering

**Course Code:** 25872  
**Institution:** Sharif University of Technology  
**Instructor:** Dr. Pilaram  
**Student:** Navid Najafi (402102602)

## Overview

This repository contains computational implementations for core mathematical methods used in engineering applications. The project demonstrates practical applications of linear algebra, numerical analysis, and mathematical modeling through two comprehensive assignments.

## Project Structure

```
├── CH1/                    # Linear Algebra & Numerical Methods
│   ├── FINAL1.ipynb       # Assignment 1 implementation
│   ├── IRIS.csv           # Dataset for analysis
│   ├── circuit.png        # Circuit diagram reference
│   └── pic1.png           # Supporting visualization
│
└── CH2/                    # Regression & Image Processing
    ├── CH2_final.ipynb    # Assignment 2 implementation
    ├── sample1.bmp        # Image processing samples
    └── sample2.bmp
```

## Technical Implementation

### Chapter 1: Linear Systems & Circuit Analysis
- **Gaussian Elimination** - Custom implementation for solving linear systems
- **Gauss-Jordan Elimination** - Reduced row echelon form computation
- **Matrix Inversion** - From-scratch inverse calculation using row operations
- **LDU Decomposition** - Lower-diagonal-upper factorization with pivot handling
- **Circuit Analysis** - Kirchhoff's law application using conductance matrices

### Chapter 2: Regression & Mathematical Modeling
- **Linear Regression** - Least squares implementation with statistical validation
- **Performance Metrics** - MSE and R² score computation
- **Data Visualization** - Scatter plots with fitted regression lines
- **Mathematical Modeling** - Real-world data analysis and interpretation

## Key Features

- **Pure Implementation** - All algorithms built from scratch without library dependencies
- **Educational Focus** - Clear, documented code for learning mathematical concepts
- **Engineering Applications** - Real-world problems including electrical circuit analysis
- **Performance Analysis** - Statistical validation and error measurement

## Dependencies

```python
numpy>=1.20.0
matplotlib>=3.3.0
pandas>=1.3.0
scipy>=1.7.0
```

## Usage

Each notebook is self-contained and can be executed independently:

```bash
jupyter notebook CH1/FINAL1.ipynb
jupyter notebook CH2/CH2_final.ipynb
```

## Academic Context

This work represents practical applications of mathematical methods in engineering contexts, emphasizing computational implementation over theoretical derivation. The assignments bridge the gap between mathematical theory and engineering practice.

---

*Developed as part of the Mathematical Methods in Engineering curriculum at Sharif University of Technology*