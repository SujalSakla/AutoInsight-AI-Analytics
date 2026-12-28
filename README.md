# AutoInsight

AutoInsight is a data analysis project built in Python. Instead of manually cleaning every uploaded dataset and creating charts one by one, the application runs a cleaning and EDA pipeline and displays the results in Streamlit.

## Workflow

Upload a CSV or Excel file in the dashboard. The pipeline then:

1. Detects missing values, standardizes columns and infers data types.
2. Filters ID and constant columns, and checks formula relationships in numeric data.
3. Calculates summary statistics, prepares chart specifications and creates visualizations.
4. Generates an analysis report and lets the user explore the results through the dashboard.

The chart values are calculated from the processed data using Python. An optional language-model integration helps interpret the results and suggest chart changes. There is also a rule-based local mode.

## Run the application

Python 3.11 is recommended.

```bash
git clone https://github.com/SujalSakla/AutoInsight-AI-Analytics.git
cd AutoInsight-AI-Analytics
python -m pip install -r requirements.txt
```

Copy `.env.example` to `.env`. The example uses `LLM7_API_KEY=offline`, so you can use the local mode without an AI API key. For the external model, configure your own key, `LLM_BASE_URL` and `LLM_MODEL_NAME`.

```bash
streamlit run auto_insight_dashboard.py
```

Open the link printed in the terminal and upload a dataset.

### Run the pipelines without the dashboard

Clean and profile your data:

```bash
python auto_data_pipeline.py --input path/to/dataset.csv --output-dir pipeline_output
```

Generate the HTML report:

```bash
python auto_report_pipeline.py --input pipeline_output/cleaned_visualization_data.csv --output-dir pipeline_output
```

The intermediate datasets and generated reports are written to `pipeline_output/`, which is excluded from Git.

## Main files

| File | Purpose |
|---|---|
| `auto_data_pipeline.py` | Cleaning, EDA and data integrity checks |
| `auto_report_pipeline.py` | Matplotlib/Seaborn charts and HTML reports |
| `auto_insight_dashboard.py` | Streamlit UI, chart controls and optional AI integration |
| `auto_data_pipeline_v3.py` | Previous pipeline version |
| `tests/test_auto_insight.py` | Pipeline tests |
| `Dockerfile` | Container setup |

Main tools: Python, Pandas, NumPy, SciPy, Matplotlib, Seaborn, ECharts and Streamlit. The optional AI integration uses an OpenAI-compatible API.

## Testing

```bash
python -m unittest discover -s tests -v
```

The included tests cover missing-value normalization, identifier filtering and report generation.

## Data privacy

The local rule-based mode does not require an LLM API key. If you enable an external model, the request can include column names, category values, summary statistics, chart information and chat messages. Use non-sensitive data unless the provider is approved for it. The ECharts library is loaded from a CDN.

This is the Streamlit version of the collaborative AutoInsight project, maintained by Sujal Sakla.
