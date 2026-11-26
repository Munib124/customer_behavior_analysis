# customer_behavior_analysis
Data Analytics project showcasing customer behavior analysis using python, sql and power Bi

Customer Shopping Behavior Analysis

📌 Overview

This project is an end-to-end data analytics workflow that takes raw customer shopping data and transforms it into actionable business insights. It demonstrates proficiency in Python for data preparation, SQL for querying, and business intelligence tools for visualization and reporting.

The goal is to analyze customer purchasing patterns, identify key segments, and present findings through an interactive dashboard and a concise executive presentation.

📊 Dataset

Source: customer_shopping_behavior.csv
Description: The dataset contains transactional records of customer purchases, including demographic information, product categories, purchase amounts, and payment methods.
Key Fields: Customer ID, Age, Gender, Category, Purchase Amount, Date

🛠️ Tools & Technologies

Category	Tools Used
Programming	Python (Pandas, NumPy, Matplotlib, Seaborn)
Database	PostgreSQL, pgAdmin
Visualization	Power BI (Dashboard & Reports)
Presentation	Gamma (AI-powered presentation)
Environment	JupyterLab (virtual environment)

🚀 Project Steps

1. Data Loading & Exploratory Data Analysis (EDA)

Loaded the CSV dataset into a Jupyter Notebook using Pandas.
Performed initial data inspection (head(), info(), describe()) to understand structure and data types.
Visualized distributions and relationships using Matplotlib and Seaborn to uncover initial patterns.

2. Data Cleaning

Handled missing values and duplicate records.
Standardized data formats (e.g., date parsing, category labeling).
Created derived columns (e.g., Age Group, Purchase Month) to enrich the dataset for analysis.

3. SQL Analysis (PostgreSQL)

Loaded the cleaned dataset into a local PostgreSQL database.
Executed SQL queries to answer specific business questions, such as:

Top-selling product categories by revenue.
Customer segmentation by age and gender.
Monthly sales trends and average order value.

4. Power BI Dashboard

Connected Power BI to the PostgreSQL database.
Built an interactive dashboard featuring:

KPI Cards: Total Revenue, Total Customers, Average Purchase Value.
Bar Charts: Sales by Category.
Line Chart: Revenue Trend over Time.
Slicers: Filter by Gender and Age Group.

5. Reporting & Presentation

Compiled key findings into a structured report.
Designed a professional slide deck using Gamma to communicate insights to stakeholders, focusing on data-driven recommendations.

📈 Results & Key Insights

Top Category: [Insert Top Category] generated the highest revenue, accounting for [X]% of total sales.
Customer Behavior: [Insert Key Insight, e.g., "Customers aged 25-34 are the most frequent buyers."]
Trend: Sales peaked in [Month/Season], suggesting a seasonal opportunity.
Recommendation: [Insert 1-2 actionable recommendations based on your findings.]

⚙️ How to Run This Project

Prerequisites

Python 3.x installed
PostgreSQL installed and running
Power BI Desktop (for dashboard viewing)
Steps

Clone the repository:

bash
git clone <your-repo-link>
cd <project-folder>
Set up the Python environment:

bash
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
Run the Jupyter Notebook:

bash
jupyter lab
Open analysis.ipynb and run the cells to reproduce the EDA and cleaning steps.
Set up the Database:

Create a database in PostgreSQL (e.g., shopping_db).
Update the connection string in the notebook/script with your credentials.
Run the provided SQL scripts (if any) or use the notebook to load data.
Open the Dashboard:

Open the .pbix file in Power BI Desktop.
Update the data source settings to point to your local PostgreSQL instance.
