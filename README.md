# AutoInsight

AutoInsight is a Python application for exploring tabular datasets. The goal of the project was to reduce the repetitive work involved in data cleaning, exploratory data analysis (EDA), creating charts and preparing reports.

The app has a data processing pipeline, a report generator and a Streamlit dashboard. Users can upload a CSV or Excel file, inspect the cleaned data, review charts and ask questions about the dashboard.

## Features

- Normalizes missing-value markers, infers column types and cleans common text encoding issues.
- Identifies ID and constant columns so they do not distort the analysis.
- Checks relationships between numeric columns and supports reconciliation of detected formulas.
- Generates EDA summaries, visualizations and HTML reports using Pandas, Matplotlib and Seaborn.
- Provides an interactive dashboard with chart controls and optional AI-assisted analysis.
- Supports a local rule-based mode when an external language model is not configured.

## How it works

1. The cleaning pipeline loads and profiles the uploaded data.
2. The pipeline cleans values, checks column types, handles missing values and calculates summary statistics.
3. The chart and report modules use the processed data to create visualizations and findings.
4. The Streamlit interface displays the results and lets the user interact with the dashboard.

The language model is an optional part of the interface. The data processing and chart calculations are performed in Python.

## Tech stack

| Area | Tools |
|---|---|
| Data processing | Python, Pandas, NumPy, SciPy |
| Visualization | Matplotlib, Seaborn, Apache ECharts |
| Dashboard | Streamlit |
| AI integration | OpenAI-compatible API |
| Packaging | Docker, Docker Compose |

## Project structure

```text
AutoInsight-AI-Analytics/
├── auto_data_pipeline.py       # Data cleaning and EDA
├── auto_data_pipeline_v3.py    # Earlier pipeline implementation
├── auto_report_pipeline.py     # HTML report generation
├── auto_insight_dashboard.py   # Streamlit app and chart controls
├── tests/                      # Pipeline tests
├── .streamlit/                 # Streamlit configuration
├── .env.example
├── requirements.txt
├── Dockerfile
└── docker-compose.yml
```

## Run locally

Use Python 3.11 or a compatible version. Clone the repository and install the dependencies:

```bash
git clone https://github.com/SujalSakla/AutoInsight-AI-Analytics.git
cd AutoInsight-AI-Analytics
python -m pip install -r requirements.txt
```

Copy `.env.example` to `.env`. The default setting `LLM7_API_KEY=offline` uses the local analysis mode. To use an external model, enter your own API key and configure `LLM_BASE_URL` and `LLM_MODEL_NAME`.

Start the dashboard:

```bash
streamlit run auto_insight_dashboard.py
```

Open the local URL shown by Streamlit and upload a CSV or Excel file.

To run the cleaning pipeline directly:

```bash
python auto_data_pipeline.py --input path/to/dataset.csv --output-dir pipeline_output
```

To generate a report from the cleaned CSV:

```bash
python auto_report_pipeline.py --input pipeline_output/cleaned_visualization_data.csv --output-dir pipeline_output
```

Run the included tests:

```bash
python -m unittest discover -s tests -v
```

## Data handling

Generated datasets, reports and API keys are kept out of version control. The local mode does not require a language-model API key. If external AI is enabled, requests may include column names, category values, chart statistics and chat messages; do not use sensitive datasets without reviewing the provider's data policies. The dashboard uses Apache ECharts through a CDN.

## Project credits

This is the Streamlit version of the collaborative AutoInsight project. This repository is maintained by Sujal Sakla.
