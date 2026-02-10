# Single-day Hourly Attention Dynamics on TikTok Ban News

This project explores how news attention around the query **"TikTok ban"** evolves over time within a single period, using articles fetched from the News API.

## What this project does

- Fetches news articles about "TikTok ban" from the News API using pagination.
- Loads the articles into a pandas DataFrame.
- Parses and converts the `publishedAt` field to datetime.
- Aggregates articles by date to see how attention changes over time.
- Provides a starting point for simple time-based analysis and visualization.

## Technologies used

- Python
- pandas, numpy
- matplotlib
- requests

## Notebook

All the analysis is contained in the Jupyter notebook:

- `Single_day-_hourly_attention_dynamics.ipynb`

Open it in Jupyter, VS Code, or Google Colab to run the cells step by step.

## How to run it

1. Clone the repository.
2. Create and activate a virtual environment (optional but recommended).
3. Install the required packages, for example:

   ```bash
   pip install pandas numpy matplotlib requests python-dotenv
