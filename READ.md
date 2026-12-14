# Pune Housing Price Analysis

Predicting the asking price of residential properties in Pune from listing details such as carpet area, locality and number of bathrooms.

## Data

930 property listings scraped from **[add website name and the month you scraped it]**. After cleaning, 925 remain.

These are asking prices from listings, not final sale prices.

## Cleaning

- Converted price text (`Cr`, `Lac`) and area text (`sqft`) to numbers.
- Removed duplicate rows and two extreme outliers (a 21,000 sq ft listing and the highest rate per sq ft).
- Where carpet area was missing but super area was given, estimated carpet area as 72% of super area. This ratio is an assumption.
- Filled other missing categories with `unknown` and missing balcony counts with the median.

## Features

Carpet area, bathrooms, balconies, status, furnishing, transaction type, facing, overlooking, ownership and locality.

Locality is taken from the listing title. Localities with fewer than 8 listings are grouped as `Other`.

`Rate_per_SqFt` is left out because it is calculated from the price, which is what the model predicts.

## Results

5-fold cross-validation:

| Model | R² | Mean absolute error |
|---|---|---|
| Linear regression | 0.73 | ₹45.5 lakh |
| Random forest | 0.72 | ₹42.7 lakh |
| **Gradient boosting** | **0.75** | **₹40.9 lakh** |

Linear regression on a single 80/20 split gives R² 0.76 and a mean absolute error of ₹44.8 lakh.

## Limitations

- The dataset is small.
- The average error is large compared with the median price of ₹1.3 crore.
- Locality names taken from titles are not fully standardised.

## Project structure

```
data/scrapped_data.csv          raw listings
data/cleaned_data.csv           cleaned listings
notebooks/data_cleaning.ipynb   cleaning
notebooks/EDA.ipynb             exploratory analysis
notebooks/model.ipynb           modelling
```

## How to run

```bash
pip install pandas seaborn matplotlib scikit-learn jupyter
jupyter notebook
```

Run `data_cleaning.ipynb`, then `EDA.ipynb` and `model.ipynb`. Update the CSV file paths in the notebooks to match your machine.