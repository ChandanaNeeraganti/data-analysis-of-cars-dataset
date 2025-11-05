🚗 Cars Dataset Analysis using Python (Pandas, Matplotlib & Seaborn)
📘 Project Overview

This project explores and analyzes the Cars Dataset to uncover insights about car pricing, performance, and fuel efficiency using Python.
The analysis was performed in Google Colab using Pandas, NumPy, Matplotlib, and Seaborn for data cleaning, exploration, and visualization.

🎯 Objectives

The main goals of this project were:

To analyze average car prices by brand

To find the relationship between engine power and mileage

To explore car type preferences among vehicles

To demonstrate data analysis workflow using Python

🧩 Dataset Information

Dataset Name: Cars Dataset
Rows: 432
Columns: 15

Column Name	Description
Make	Car manufacturer/brand
Model	Specific model name
Type	Vehicle category (SUV, Sedan, etc.)
Origin	Region (Asia, Europe, USA)
DriveTrain	Type of drive (Front, Rear, All)
MSRP	Manufacturer’s Suggested Retail Price
Invoice	Dealer invoice price
EngineSize	Engine size in liters
Cylinders	Number of cylinders
Horsepower	Engine horsepower
MPG_City	City mileage
MPG_Highway	Highway mileage
Weight	Car weight
Wheelbase	Wheelbase length
Length	Car length
🧹 Data Cleaning Steps

Removed unwanted symbols ($) from price columns.

Converted columns like MSRP and Invoice into numeric types.

Checked and handled missing or duplicate data.

Verified data types and standardized column names.

📊 Exploratory Data Analysis (EDA)
1️⃣ Average Price by Car Brand
avg_price = df.groupby('Make')['MSRP'].mean().sort_values(ascending=False)
avg_price.head(10)


Insight:
Luxury brands like Mercedes-Benz, BMW, and Jaguar have higher average prices, while Hyundai and Kia are more affordable.

2️⃣ Mileage vs Engine Power Correlation
correlation = df['Horsepower'].corr(df['MPG_Highway'])
print("Correlation:", correlation)


Insight:
A negative correlation was observed — as horsepower increases, highway mileage decreases.

3️⃣ Most Popular car Types

car types vs no. of cars

Insight:
sedan type cars are more than other type cars.

📈 Visualizations

Bar chart: Average car price by brand

Scatter plot: Horsepower vs Highway mileage

Histogram: Engine size distribution

Example:

import seaborn as sns
import matplotlib.pyplot as plt

sns.scatterplot(x='Horsepower', y='MPG_Highway', data=df)
plt.title('Mileage vs Engine Power')
plt.show()

🧰 Tools & Libraries

Python

Pandas

Matplotlib

Seaborn

Google Colab

💡 Key Insights

High-end brands have a significantly higher price range.

More powerful engines (higher horsepower) usually reduce fuel efficience

sedan type cars are mostly manufactured

🚀 How to Run This Project

Clone this repository

git clone https://github.com/yourusername/cars-dataset-analysis.git
cd cars-dataset-analysis


Install dependencies

pip install pandas numpy matplotlib seaborn


Run the notebook in Google Colab or Jupyter Notebook.

📂 Project Structure
cars-dataset-analysis/
│
├── data/
│   └── cars.csv
│
├── notebooks/
│   └── cars_analysis.ipynb
│
├── images/
│   ├── avg_price_chart.png
│   ├── mileage_vs_power.png
│
└── README.md

🧠 Future Improvements

Add regression models for price prediction

Include interactive dashboards using Power BI or Streamlit

Perform brand segmentation analysis
