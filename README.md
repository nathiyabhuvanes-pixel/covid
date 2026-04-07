**COVID-19 Data Analysis & Visualization System (Synthetic Dataset)**


**Project Overview**

During the COVID-19 pandemic, huge amounts of data were generated globally, including information about confirmed cases, deaths, recoveries, and active cases. Analyzing this data helps in understanding how the virus spreads and how different regions are affected.
In this project, instead of relying on real-world datasets, we create a synthetic COVID-19 dataset using the Faker library in Python. This allows us to simulate realistic data and perform analysis without external dependencies.The project focuses on data generation, analysis, and visualization to gain insights into COVID-like trends.

**Objectives**


This project aims to:

● Generate synthetic COVID-19 data using Faker

● Simulate realistic case patterns across multiple countries

● Clean and preprocess the generated dataset

● Perform Exploratory Data Analysis (EDA)

● Analyze trends over time

● Compare country-wise performance

● Study relationships between variables

● Create meaningful visualizations

 **Dataset Details**
 

The dataset is artificially created and represents COVID-19 statistics across different countries and dates.

● Features Included

● Column Name	Description

● Date	Recorded date

● Country	Name of the country

● Confirmed	Total confirmed cases

● Deaths	Total number of deaths

● Recovered	Total recovered cases

● Active	Currently active cases

**Formula Used:**


Active Cases = Confirmed − Deaths − Recovered

**Tools & Technologies**


● Python

● Pandas

● NumPy

● Matplotlib

● Seaborn

● Plotly

● Faker

**Workflow**


1. Data Generation

● Synthetic dataset created using Faker

● Random but realistic values generated

● Multiple countries and timelines included

2. Data Preprocessing

● Converted date format

● Removed duplicates

● Handled missing values

● Ensured correct data types

3. Exploratory Data Analysis

● Calculated totals (cases, deaths, recoveries)

● Checked distributions

● Observed general trends

4. Trend Analysis

● Tracked case growth over time

● Identified peaks and declines

● Compared daily changes

5. Country Comparison
   
● Found most affected countries

● Compared key metrics

● Analyzed variation across regions

6. Relationship Study

● Confirmed vs Deaths

● Confirmed vs Recovered

● Active vs Confirmed

● Correlation analysis

7. Visualization

● Line Charts → Time trends

● Bar Charts → Country comparison

● Pie Charts → Distribution

● Scatter Plots → Relationships

● Heatmaps → Correlation

● Interactive visuals using Plotly

**Key Findings**


● Case numbers vary significantly over time

● Certain countries show consistently higher counts

● Strong correlation between confirmed cases and deaths

● Recovery rates differ across regions

● Active cases depend on recovery and death rates

**Execution Guide**


Install Dependencies

pip install pandas numpy matplotlib seaborn faker plotly

**Run the Project**


You can execute the project in:

● Jupyter Notebook

● Google Colab

● VS Code

**Output File**


covid_synthetic_data.csv

**Project Structure**


COVID-Synthetic-Analysis/
│
├── analysis.py
├── covid_synthetic_data.csv
├── README.md
└── charts/

**Future Scope**


● Develop a dashboard using Plotly Dash

● Use real-world datasets for comparison

● Apply machine learning for predictions

● Deploy as a web-based application

**Final Thoughts**


This project shows how synthetic data can be used effectively to perform analysis and visualization. It is useful for learning data analysis concepts without relying on real datasets.

**Output Screenshots**

<img width="1370" height="762" alt="Screenshot 2026-04-07 095230" src="https://github.com/user-attachments/assets/ffdf0147-981c-4160-a597-2d1b7ec1c1af" />
<img width="1267" height="785" alt="Screenshot 2026-04-07 095305" src="https://github.com/user-attachments/assets/bac8523b-69f1-4155-8bab-fd7ef5e3b4e2" />
<img width="1889" height="889" alt="Screenshot 2026-04-07 095332" src="https://github.com/user-attachments/assets/d88ba70f-8911-4a7b-8ef9-09a5d78c8713" />
<img width="1890" height="865" alt="Screenshot 2026-04-07 095410" src="https://github.com/user-attachments/assets/eac4c9f5-c2e5-4c91-a5a6-757f4bc05dbf" />
<img width="786" height="571" alt="Screenshot 2026-04-07 095440" src="https://github.com/user-attachments/assets/b9056838-d658-40a1-8d82-c64970c65a4d" />






**Credits**


This project is created for academic and learning purposes to explore data analysis, visualization, and synthetic data generation.
