# Sales Analysis
This project analyzes AAL’s apparel sales across Australia in the fourth quarter of 2020. The goal is to identify the states generating the highest and lowest revenues, examine demographic and time-of-day purchasing patterns, and provide actionable insights that support the Sales & Marketing team in making informed expansion and marketing decisions.

## Introduction
AAL, founded in 2000, is a leading apparel brand in Australia serving customers of all ages. With strong growth and an eye toward expansion, the company tasked its Sales & Marketing (S&M) department with identifying top-performing regions, underperforming areas, and opportunities for improvement.

This notebook applies **data wrangling, descriptive analysis, visualization, hypothesis testing, and periodic reporting** to uncover state-wise, demographic, and time-based sales performance.

## Project Structure

#### `AAL_Sales_Analysis.ipynb`
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/15NpPqlfNiUKUr9DdnfaTljO36oqv8nB1?usp=sharing)

[View on GitHub](https://github.com/angelatyk/sales-analysis/blob/main/Sales_Analysis.ipynb)

Key highlights:

- Cleaned and preprocessed AAL’s Q4 2020 sales dataset, including handling categorical inconsistencies and optimizing data types.
- Normalized Sales and Units and identified a fixed price per Unit.
- Conducted descriptive statistical analysis to uncover **outliers and distribution patterns** in Sales and Units.
- Compared state-level performance and confirmed VIC significantly outperformed WA using **hypothesis testing**.
- Generated **weekly, monthly, and quarterly sales summaries** to track trends over time.
- **Visualized** sales performance across states, demographic groups, and time-of-day, revealing peak periods and underperforming segments.
- Provided actionable recommendations to guide expansion, marketing, and demographic targeting strategies.

**Tech:** Python, Pandas, NumPy, Matplotlib, Seaborn, SciPy, scikit-learn (MinMaxScaler for normalization) 

## Dataset
- **AAL’s Q4 2020 sales Dataset** – Includes features such as State, Group (Kids, Women, Men, Seniors), Sales, Unit, Date, and Time-of-Day  
- Source: [Link to dataset](https://github.com/angelatyk/sales-analysis/blob/main/data/AusApparalSales4thQrt2020.csv)  
- You can download the data, upload it as-is to the notebook, and run the code without additional setup.

## Author
[@angelatyk](https://www.github.com/angelatyk)
