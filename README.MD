
# Fuel Efficiency Analysis in R (`mtcars`)

## Overview
This repository contains a reproducible R data analysis project exploring fuel efficiency (`mpg`), horsepower (`hp`), and cylinder count (`cyl`) using R's built-in `mtcars` dataset. It demonstrates clean data transformation, summary statistics, and clear documentation standards for GitHub.

## Repository Structure
- `README.md` — Project overview, setup instructions, and usage guide.
- `mtcars_analysis.Rmd` — R Markdown documentation detailing the R script's purpose, inputs, and outputs.
- `Reflection.md` — Reflection on AI-assisted documentation, verification, and ethical use.

## Installation
Ensure you have **R (version 4.2 or higher)** installed. Install the required packages from the `tidyverse` ecosystem in your R console:

```r
install.packages(c("dplyr", "ggplot2"))
```

## Example Code
Load the dataset, calculate average miles per gallon by cylinder group, and generate a scatter plot:

```r
library(dplyr)
library(ggplot2)

# Summarize average MPG by cylinder count
mpg_summary <- mtcars %>%
  group_by(cyl) %>%
  summarise(
    mean_mpg = round(mean(mpg), 2),
    mean_hp = round(mean(hp), 2),
    count = n()
  )

print(mpg_summary)

# Visualize MPG vs. Horsepower
ggplot(mtcars, aes(x = hp, y = mpg, color = factor(cyl))) +
  geom_point(size = 3) +
  labs(
    title = "Fuel Efficiency vs. Horsepower",
    x = "Horsepower (hp)",
    y = "Miles Per Gallon (mpg)",
    color = "Cylinders"
  ) +
  theme_minimal()
```

## License
This project is licensed under the MIT License — feel free to use and adapt for educational purposes.

## AI Assistance Disclosure
- **AI Tool(s) Used:** Gemini (December 2026)
- **Main Prompts Given:**
  1. "Here's a summary of my R project: This R project analyzes fuel efficiency (MPG) and engine characteristics using R's built-in mtcars dataset. The main script (analyze_mtcars.R) cleans and summarizes data using dplyr and visualizes MPG vs. horsepower using ggplot2. Generate a professional README.md file using Markdown."
  2. "Add sections for Installation, Example Code, and License. Keep tone concise and professional."
  3. "Review the Markdown for syntax errors and suggest 2 improvements for clarity."
- **Changes Made After Reviewing Outputs:** Formatted R code blocks with `r` syntax highlighting, added a Repository Structure section for clarity, verified all Markdown headers and lists using GitHub preview, and checked the R code manually.
