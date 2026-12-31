# Customer Segmentation using RFM Analysis and K-Means

Groups retail customers by buying behaviour using RFM (Recency, Frequency,
Monetary) analysis and K-Means clustering, with an interactive Streamlit dashboard.

## Features
- Data cleaning and exploratory analysis
- RFM values for 4,312 customers
- Log transformation, standard scaling and K-Means (k = 3)
- Dashboard with sales charts, RFM distributions and segment views
- Segment check for a new customer

## Segments
| Segment | Behaviour |
|---|---|
| Best | Recent, frequent, high spending |
| Regular | Average buyers |
| Inactive | Not purchased recently, low spending |

## Dataset
Online Retail II (UCI Machine Learning Repository), 2009–2010 sheet.
The data file is not included in this repository.

## Run the app
```
pip install -r requirements.txt
streamlit run app.py
```
Then upload the dataset (.xlsx or .csv) in the sidebar.

## Tools
Python, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn, Plotly, Streamlit

<img width="1917" height="912" alt="image" src="https://github.com/user-attachments/assets/dbe37f14-989f-4ba7-9387-f764cc4ced33" />

