# SGD Monte Carlo Project

## Overview

This project demonstrates the implementation of **Stochastic Gradient Descent (SGD)** and **Monte Carlo methods** in R. It focuses on parameter estimation using SGD for Gamma distribution likelihood functions and includes examples of the Robbins-Monro algorithm for optimization.

## Project Description

The project contains R Markdown implementations of:

1. **SGD for Gamma Distribution Parameter Estimation** (`main.rmd`)
   - Implements likelihood and negative log-likelihood functions for Gamma distribution
   - Uses stochastic gradient descent to estimate shape (alpha) and rate (beta) parameters
   - Visualizes the optimization process over iterations

2. **Monte Carlo Methods Examples** (`example_in_class.rmd`)
   - Demonstrates SGD for linear least squares regression
   - Implements the Robbins-Monro algorithm for stochastic optimization
   - Shows Ruppert-Polyak averaging for improved convergence

## Prerequisites

- R (version 4.4 or higher recommended)
- Required R packages:
  - `ggplot2` (for visualization)

## Setup

### Using VS Code Dev Container

This project includes a dev container configuration for easy setup:

1. Open the project in VS Code
2. When prompted, click "Reopen in Container"
3. The container will automatically set up R 4.4 environment

### Manual Setup

1. Install R from [CRAN](https://cran.r-project.org/)
2. Install required packages:
   ```r
   install.packages("ggplot2")
   ```

## Usage

### Running the Main SGD Analysis

Open `main.rmd` in RStudio or an R-enabled editor and run the chunks sequentially, or knit the document:

```r
# In R console
rmarkdown::render("main.rmd")
```

This will:
- Generate sample data from a Gamma distribution
- Apply SGD to estimate parameters
- Create visualizations of the optimization process

### Running the Example Exercises

Open `example_in_class.rmd` to see:
- Linear regression with SGD
- Robbins-Monro algorithm implementation
- Various Monte Carlo optimization techniques

## Project Structure

```
.
├── main.rmd                    # Main SGD implementation for Gamma distribution
├── main.html                   # Rendered output of main.rmd
├── example_in_class.rmd        # Class examples and exercises
├── SGD Monte Carlo Project.pdf # Project documentation
├── .devcontainer/              # VS Code dev container configuration
└── .github/                    # GitHub configuration
```

## Key Algorithms

### Stochastic Gradient Descent (SGD)

The project implements SGD with:
- Mini-batch sampling for gradient estimation
- Adjustable learning rate
- Parameter history tracking for visualization

### Robbins-Monro Algorithm

Demonstrates stochastic approximation for finding roots of expected values:
- Adaptive step sizes
- Ruppert-Polyak averaging for stability

## Author

Furkan Kaya (2024-07-01)

## Context

This project was developed as part of a Monte Carlo Methods course (Exercise 6, SS 2024). It demonstrates practical applications of stochastic optimization techniques for statistical parameter estimation.

## Output

The R Markdown files generate:
- Parameter estimation results
- Convergence plots
- Comparative visualizations of optimization paths

## License

This is an educational project for demonstrating Monte Carlo and SGD methods.
