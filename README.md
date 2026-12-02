# dataset-audit-agent
An AI agent that checks CSV datasets for train–test overlap, missing values, and class distribution.

# Dataset Audit Agent

A Python agent built with the OpenAI Agents SDK. It answers audit questions in Arabic and calls pandas tools to check CSV datasets before model evaluation.

## What it checks

- Sample IDs shared by the training and test sets
- Missing values in each column
- Class counts and percentages in each dataset

## Run in Google Colab

1. [Open the notebook in Colab](https://colab.research.google.com/github/khalid2423/dataset-audit-agent/blob/main/dataset_audit_agent.ipynb).
2. In Colab **Secrets**, add your OpenAI API key as `OPENAI_API_KEY` and enable **Notebook access**. The agent calls require OpenAI API credits.
3. Run the notebook cells from top to bottom. The notebook generates its own synthetic CSV files.

## Demo results

| Check | Result |
| --- | --- |
| Train–test overlap | 5 shared IDs (101–105) |
| Missing values | 1 missing `attendance` value in training and 0 in testing |
| Class distribution | 5 of 8 training records and 4 of 7 test records have `passed = 1` |
| No-overlap test | The agent selected `test_clean.csv` and reported 0 shared IDs |
