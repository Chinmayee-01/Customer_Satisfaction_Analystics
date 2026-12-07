# Customer Satisfaction Analytics

This project analyzes an airline customer satisfaction dataset in a Jupyter notebook and produces business-ready outputs for reporting and dashboarding.

The workflow covers:

- data loading and cleaning
- exploratory data analysis
- satisfaction analysis by customer segment
- delay impact analysis
- service quality analysis
- export of a cleaned dataset for BI tools
- export of a dashboard image for presentations

## Project Structure

```text
customer_satisfaction_analystics/
|-- archive/
|   |-- train.csv
|   `-- test.csv
|-- CSAT Analytics/
|   |-- csat_analysis.ipynb
|   |-- csat_data.csv
|   `-- csat_dashboard.png
`-- README.md
```

## Tools Used

- Python
- Jupyter Notebook
- pandas
- numpy
- matplotlib
- seaborn

## Key Outputs

- `CSAT Analytics/csat_analysis.ipynb`: main end-to-end analysis notebook
- `CSAT Analytics/csat_data.csv`: cleaned and enriched dataset
- `CSAT Analytics/csat_dashboard.png`: dashboard-style summary image

## Headline Findings

- Overall satisfaction rate: `43.45%`
- Best performing travel class: `Business`
- Weakest delay band for customer experience: `60+ Min`
- Top service improvement opportunities:
  - `online_boarding`
  - `inflight_entertainment`
  - `seat_comfort`

## Dashboard Preview

![Customer Satisfaction Dashboard](CSAT%20Analytics/csat_dashboard.png)

## How To Run

1. Create and activate a virtual environment.
2. Install the required packages:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

3. Start Jupyter from the notebook directory so the relative dataset paths resolve correctly:

```bash
cd "CSAT Analytics"
jupyter notebook
```

4. Open `csat_analysis.ipynb` and run all cells.

## Data Notes

- Raw source files are stored in `archive/train.csv` and `archive/test.csv`.
- The notebook combines both files for analysis instead of building a predictive model.
- During cleaning, the notebook standardizes column names, fills missing arrival delay values, creates segment bands, and derives a composite `service_quality_score`.

## Business Recommendations

- Prioritize improvements in online boarding, inflight entertainment, and seat comfort.
- Reduce operational delays, especially in the `16-60 Min` and `60+ Min` arrival delay bands.
- Preserve the strong premium-class experience while improving `Eco` and `Eco Plus` journeys.
- Reuse `csat_data.csv` in Power BI or Tableau for further dashboarding.
