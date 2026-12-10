# Titanic Dataset – Data Preprocessing and Cleaning

## 📌 Project Overview

This project focuses on performing data preprocessing and cleaning on the Titanic dataset using Python. The main objective is to transform raw, inconsistent data into a clean and structured dataset suitable for further data analysis and machine learning applications.

The preprocessing workflow includes data exploration, handling missing values, categorical encoding, feature scaling, outlier detection, and outlier treatment.

## 🛠️ Technologies and Libraries Used

- **Python** – Programming language
- **Pandas** – Data manipulation and preprocessing
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical data visualization
- **Scikit-learn** – Feature encoding and scaling

## 📂 Dataset

**Dataset Name:** Titanic Dataset  
**File Name:** `titanic_dataset.csv`

The dataset contains passenger-related information, including:
- PassengerId
- Survived
- Pclass
- Name
- Sex
- Age
- SibSp
- Parch
- Ticket
- Fare
- Cabin
- Embarked

## 🔍 Data Preprocessing Workflow

### 1. Importing Libraries and Loading the Dataset

Imported the required Python libraries and loaded the Titanic CSV file using Pandas.

```python
import pandas as pd

df = pd.read_csv("titanic_dataset.csv")
```

### 2. Initial Data Exploration

Performed initial data exploration to understand the dataset's structure and contents.

- `df.head()` – Displayed the first five rows of the dataset.
- `df.info()` – Examined column names, data types, and non-null values.

This step helped identify missing values and understand the overall structure of the dataset.

### 3. Handling Missing Values

Missing values were handled separately based on numerical and categorical data types.

**Numerical Columns:**
- Identified numerical columns with `int64` and `float64` data types.
- Filled missing values using the **Median Imputation** technique.
- Median was selected because it is less sensitive to extreme values compared to the mean.

**Categorical Columns:**
- Identified categorical columns containing missing values.
- Replaced missing categorical values with `"Unknown"`.

This ensured that missing values were addressed before applying further preprocessing techniques.

### 4. Categorical Data Encoding

Applied **One-Hot Encoding** to convert categorical variables into numerical representations.

- Converted categorical features into binary columns.
- Represented different categories using 0 and 1.
- Made categorical information suitable for machine learning algorithms.

The encoded dataset was stored in a separate DataFrame named `df_encoded`.

### 5. Feature Scaling Using StandardScaler

Applied `StandardScaler` from Scikit-learn to standardize the numerical features.

Standardization transforms numerical values so that they have approximately:

- Mean = 0
- Standard Deviation = 1

The numerical columns remaining after categorical encoding were selected and transformed using:

```python
from sklearn.preprocessing import StandardScaler

scaler = StandardScaler()

df_encoded[numerical_columns] = scaler.fit_transform(
    df_encoded[numerical_columns]
)
```

This step helped bring numerical features to a comparable scale.

### 6. Verifying the Preprocessed Dataset

Used `df.info()` and `df_encoded.info()` to examine the dataset after preprocessing.

The original DataFrame remained unchanged because the encoded and transformed data was stored separately in `df_encoded`.

The updated DataFrame was checked to verify:
- Updated data types.
- Encoded categorical features.
- Standardized numerical features.
- Overall dataset structure.

### 7. Outlier Detection Using Box Plots

Used Matplotlib and Seaborn to visualize outliers across numerical features.

```python
import matplotlib.pyplot as plt
import seaborn as sns
```

Created box plots for numerical columns such as:

- Survived
- PassengerId
- Pclass
- Age
- SibSp
- Parch
- Fare

Box plots helped identify extreme observations and understand the distribution of numerical variables.

### 8. Outlier Treatment and Data Cleaning

After detecting outliers through box plot visualization, performed outlier treatment to clean the dataset.

The objective was to reduce the impact of extreme values and improve the quality of the dataset for subsequent analysis and machine learning tasks.

## 🎯 Key Learning Outcomes

Through this project, I gained practical experience in:

- Loading and exploring datasets using Pandas.
- Identifying missing values and understanding data types.
- Applying median imputation to numerical features.
- Handling missing categorical values.
- Performing One-Hot Encoding.
- Standardizing numerical features using StandardScaler.
- Visualizing outliers using Seaborn box plots.
- Performing data cleaning and preprocessing.
- Understanding the importance of data quality before building machine learning models.

## 🚀 Conclusion

This project provided hands-on experience with the fundamental steps of data preprocessing using Python.

Starting with a raw Titanic dataset, I explored the data, handled missing values, encoded categorical variables, standardized numerical features, detected outliers, and performed data cleaning.

The project strengthened my understanding of the data preprocessing pipeline and its importance in preparing datasets for reliable data analysis and machine learning applications.

---

**Project Status:** Data Preprocessing and Cleaning Completed
