# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Turing College Data Science Fundamentals course repository (Module 1, Sprint 1). It contains a single Jupyter notebook (`Demo_subproject.ipynb`) intended to run in Google Colab or Jupyter. The notebook covers EDA using Pandas on two FiveThirtyEight datasets: NBA ELO data and US Births 2000–2014.

## Running the Notebook

The notebook is designed for **Google Colab** or **Jupyter Notebook**. To run locally:

```bash
pip install jupyter pandas numpy matplotlib
jupyter notebook Demo_subproject.ipynb
```

To open in Google Colab, use the badge link at the top of the notebook or go to colab.research.google.com and select the GitHub tab.

## Data Sources

Both datasets are fetched at runtime from remote URLs — there are no local data files to commit:

- NBA ELO: `https://raw.githubusercontent.com/fivethirtyeight/data/master/nba-elo/nbaallelo.csv`
- US Births: `https://raw.githubusercontent.com/fivethirtyeight/data/master/births/US_births_2000-2014_SSA.csv`

## Correctness Checks

The notebook uses inline `assert` statements and `numpy.testing.assert_array_almost_equal` for verifying exercise answers (e.g., checking computed means, medians, quantiles). These run as part of normal cell execution — there is no separate test runner.

## Requirements

`requirements.txt` was generated with `pip freeze` inside Google Colab and reflects the full Colab environment (hundreds of packages). It is not meant to be installed wholesale for local development; install only what is needed (`pandas`, `numpy`, `matplotlib`).
