# Data Cleaning and Exploratory Data Analysis (EDA)

This project demonstrates how to clean a dataset, normalize numeric values, and perform exploratory data analysis (EDA) using Python.  

## Steps Performed

### 1. Import Libraries
- **pandas**: For loading and cleaning data  
- **numpy**: For numerical operations  
- **matplotlib** & **seaborn**: For visualization  
- **scikit-learn (MinMaxScaler)**: For normalization of numeric features  

### 2. Load Dataset
- Loads the dataset from `/content/archive.csv`.

### 3. Data Cleaning
- **Remove Missing Values**: Drops rows with `NaN` values.  
- **Remove Duplicates**: Ensures only unique rows remain.  
- **Type Conversion**:
  - Converts `Year` to integer (if present).  
  - Converts object columns to string format.  
- **Rename Columns**: Short names are given for readability in plots.  
  - `February Average Temperature` → `FAT`  
  - `February Average Temperature (Northeast)` → `FATNE`  
  - `February Average Temperature (Midwest)` → `FATMW`  
  - `February Average Temperature (Pennsylvania)` → `FATPA`  
  - `March Average Temperature` → `MAT`  
  - `March Average Temperature (Northeast)` → `MATNE`  
  - `March Average Temperature (Midwest)` → `MATMW`  
  - `March Average Temperature (Pennsylvania)` → `MATPA`  
- **Normalization**: Numeric columns are scaled to `[0, 1]` using Min-Max normalization.

### 4. Save Cleaned Data
- The cleaned dataset is saved as `/content/cleaned_data.csv`.

### 5. Exploratory Data Analysis (EDA)
- **Correlation Heatmap**: Shows correlations between numeric features.  
- **Histograms**: Distribution of numeric features.  
- **Categorical Plots**: Count plot for the first categorical variable.  
- **Pairplot**: Visualizes pairwise relationships among numeric features.  

## Requirements
Install the required Python libraries before running the script:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
