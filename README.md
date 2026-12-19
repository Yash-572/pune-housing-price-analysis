# Pune Housing Price Analysis

This is my first Data Science and Machine Learning project. I built it mainly to get hands-on experience with the Data Science workflow and understand how things like data cleaning, EDA, feature engineering, and model training work in practice.

## About the Project

I worked with a dataset of residential property listings from Pune, Maharashtra, and explored different factors that affect property prices.

The main focus was learning how to work with real-world data rather than building a highly accurate prediction system.

## What I Did

- Collected and explored housing data.
- Cleaned missing values and duplicate records.
- Converted price and area columns into numerical formats.
- Performed Exploratory Data Analysis (EDA).
- Created visualizations using Matplotlib and Seaborn.
- Selected and prepared features for Machine Learning.
- Trained and evaluated regression models.

## Models & Results

I experimented with three regression models using 5-fold cross-validation.

| Model | R² Score | MAE |
|---|---:|---:|
| Linear Regression | 0.73 | ₹45.5 lakh |
| Random Forest | 0.72 | ₹42.7 lakh |
| Gradient Boosting | 0.75 | ₹40.9 lakh |

I also tested Linear Regression with an 80:20 train-test split, which gave an R² score of **0.76** and an MAE of approximately **₹44.8 lakh**.

## Technologies Used

- Python
- Pandas & NumPy
- Matplotlib & Seaborn
- Scikit-learn
- Jupyter Notebook
- Git & GitHub

## Project Structure

```text
pune-housing-price-analysis/
│
├── data/
│   ├── scrapped_data.csv
│   └── cleaned_data.csv
│
├── notebooks/
│   ├── data_cleaning.ipynb
│   ├── EDA.ipynb
│   └── model.ipynb
│
├── README.md
└── .gitignore
```

## What I Learned

This project helped me understand that Machine Learning is not just about training a model. A major part of the work goes into understanding, cleaning, and preparing the data before even starting model training.

Since this was my first project, it gave me a much better understanding of how the different stages of a Data Science project are connected.

**Project Status: Completed**