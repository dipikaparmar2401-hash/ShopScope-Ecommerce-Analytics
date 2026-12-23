# Olist E-Commerce Analytics Dashboard

An interactive e-commerce analytics dashboard built using Python, Pandas, Plotly, and Streamlit to analyze sales performance, customer behavior, delivery operations, payment trends, and customer satisfaction.

<p align="center">
  <a href="https://olist-e-commerce-analytics-dashboard-baw7zwqgma9wqvarerwh2x.streamlit.app/">
    <img src="https://img.shields.io/badge/Live_Dashboard-Open_App-blue?style=for-the-badge" alt="Live Dashboard">
  </a>
  &nbsp;
  <a href="https://github.com/wd369018/Olist-E-Commerce-Analytics-Dashboard">
    <img src="https://img.shields.io/badge/GitHub-View_Repository-black?style=for-the-badge&logo=github" alt="GitHub Repository">
  </a>
</p>

## Overview

This project transforms Brazilian e-commerce data into meaningful business insights through interactive visualizations, key performance indicators (KPIs), and analytical reports.

## Features

- **Executive Overview:** Overall business performance and key metrics.
- **Sales Analytics:** Revenue trends, order volume, and sales performance.
- **Customer Analytics:** Customer distribution and purchasing behavior.
- **Delivery Operations:** Delivery performance and delays.
- **Customer Satisfaction:** Review scores and customer feedback.
- **Payments & Products:** Payment methods and product category analysis.
- **Data Quality:** Missing values, duplicates, and data quality checks.

## Technology Stack

- Python
- Pandas
- Plotly
- Streamlit
- CSV datasets

## Dataset

The project uses the Brazilian E-Commerce Public Dataset by Olist, available on Kaggle.

Dataset: [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

The dataset includes customer, order, product, seller, payment, review, and geolocation information.

## Installation and Usage

**1. Clone the repository**

```bash
git clone https://github.com/wd369018/Olist-E-Commerce-Analytics-Dashboard.git
```

**2. Navigate to the project directory**

```bash
cd Olist-E-Commerce-Analytics-Dashboard
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Run the application**

```bash
python -m streamlit run app.py
```

## Streamlit Community Cloud

Set the app's Python version to 3.12 in Streamlit Community Cloud's Advanced settings; the runtime version is an app setting and cannot be selected by `requirements.txt`. The project pins Streamlit 1.56.0 to retain its Tornado-based default server. Streamlit 1.57 changed the default to Starlette, associated with the previous ASGI response-order failure, so keep this pin until the newer server is verified with the Cloud deployment.

## Skills Demonstrated

- Data cleaning and preprocessing
- Exploratory data analysis
- Business KPI development
- Data visualization
- Customer and sales analytics
- Interactive dashboard development
- Data quality validation

## Author

**Dipika Parmar**

BCA Student | Data Analytics
Enthusiast

[GitHub Profile](https://github.com/dipikaparmar2401-hash)
