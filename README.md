# 🚗 Automobile Dataset — Data Cleaning, Feature Engineering, Group Analysis & Visualization

## 📌 Project Overview

This project focuses on data cleaning, feature engineering, group-wise analysis, and data visualization using the **Automobile Dataset** (`Automobile_data.csv`).

The main objective is to handle missing values, create new categorical features, analyze insurance risk (`symboling`) and normalized losses across different vehicle categories, visualize the results, and export the cleaned dataset.

## 📂 Dataset Summary

- **Dataset:** `Automobile_data.csv`
- **Notebook:** `Task12.ipynb`
- **Missing Value Marker:** `?`
- **Output File:** `Cleaned_Automobile_Data.csv`

### 🔑 Key Columns

| Feature | Description |
|---|---|
| `symboling` | Insurance risk rating |
| `normalized-losses` | Average loss payment per insured vehicle year |
| `make` | Car manufacturer |
| `body-style` | Body type of the car |
| `engine-location` | Engine location (front/rear) |

## 🛠️ Data Cleaning & Feature Engineering

The following operations were performed in `Task12.ipynb`:

### 1. Data Inspection
- Displayed the first and last five rows using `head()` and `tail()`.
- Checked dataset dimensions using `shape`.
- Examined column names and data types using `info()`.

### 2. Missing Value Handling
- Replaced `?` with `NaN`.
- Calculated missing value counts and percentages for each column.
- Converted `normalized-losses` into a numeric data type.
- Filled missing values using the median of each `body-style` group.
- Used the overall median to fill any remaining missing values.

### 3. Risk Category (`risk_category`)

Created a new column based on the `symboling` values.

| Symboling Value | Risk Category |
|---|---|
| >= 2 | High Risk |
| 0 to 1 | Medium Risk |
| < 0 | Low Risk |

### 4. Vehicle Type (`vehicle_type`)

Created a new column based on the `body-style` column.

- Sedan → Passenger Vehicle
- Hatchback → Passenger Vehicle
- Wagon → Passenger Vehicle
- Other body styles → Other Vehicle

### 5. Export Cleaned Dataset

The cleaned dataset, including the newly engineered features, was exported as:

`Cleaned_Automobile_Data.csv`

## 📊 Group-wise Analysis

### 1. Summary by Body Style

Grouped the dataset by `body-style` and calculated:

- Total number of vehicles.
- Average normalized losses.
- Average symboling value.

### 2. Summary by Engine Location

Grouped the dataset by `engine-location` and calculated:

- Total number of vehicles.
- Average normalized losses.
- Average symboling value.

## 📈 Data Visualization

The following visualizations were created using Matplotlib and Seaborn.

### 1. Number of Vehicles by Body Style

<img width="695" height="521" alt="download" src="https://github.com/user-attachments/assets/f9367e78-2066-446c-93c4-0ead0a677e7b" />

### 2. Average Normalized Losses by Body Style

<img width="695" height="521" alt="download" src="https://github.com/user-attachments/assets/e9109b28-f85b-4fe6-af56-aa5a108618ab" />

### 3. Vehicle Distribution by Engine Location

<img width="540" height="470" alt="download" src="https://github.com/user-attachments/assets/d527ffdd-452a-4d1e-9c44-d1a4a0e1484e" />


### 4. Risk Rating Distribution by Body Style

<img width="689" height="521" alt="download" src="https://github.com/user-attachments/assets/37cac26d-1b77-42eb-abe4-b0299b809760" />


## 🔍 Key Insights

- The count plot helps identify the most common vehicle body styles.
- The average normalized losses plot compares insurance-related losses across body styles.
- The engine location plot shows the distribution of front-engine and rear-engine vehicles.
- The box plot helps understand the variation in insurance risk ratings across body styles.
- Feature engineering makes it easier to categorize vehicles based on risk and vehicle type.

## 🚀 How to Run the Notebook

1. Clone this repository or download the project files.
2. Open `Task12.ipynb` using Google Colab or Jupyter Notebook.
3. Upload `Automobile_data.csv` to the working directory.
4. Install the required libraries if they are not already installed:

```bash
pip install pandas numpy matplotlib seaborn
```

5. Run all notebook cells in order.
6. The cleaned dataset will be generated as `Cleaned_Automobile_Data.csv`.

## 📁 Project Files

| File Name | Description |
|---|---|
| `Task12.ipynb` | Jupyter Notebook containing data cleaning, feature engineering, analysis, and visualizations |
| `Automobile_data.csv` | Original dataset |
| `Cleaned_Automobile_Data.csv` | Final cleaned dataset with engineered features |

## 🧰 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook / Google Colab

## ✅ Conclusion

This project demonstrates the complete process of data preprocessing, missing value handling, feature engineering, group-wise analysis, and visualization using Python.

The final cleaned dataset provides a better structure for analyzing automobile characteristics, insurance risk ratings, and normalized losses.
