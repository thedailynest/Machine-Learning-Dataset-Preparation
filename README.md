# Machine Learning Dataset Preparation – Titanic

## Project objective
Prepare a dataset for machine learning by performing exploratory data analysis, handling missing values, encoding categorical variables, and preparing features for model training.

## Dataset
Titanic passenger dataset (CSV):  
https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv

Target: `Survived` (0 = No, 1 = Yes)

## Work completed
1. Loaded and inspected the dataset.
2. Performed exploratory data analysis with summary statistics and plots.
3. Identified missing values.
4. Imputed numerical values with the median and categorical values with the most frequent category.
5. Encoded categorical variables with one-hot encoding.
6. Scaled numerical features.
7. Created `FamilySize` and `IsAlone` features.
8. Split the data into training and testing sets.
9. Trained a baseline Random Forest classifier to verify the prepared data.

## Run the notebook
Recommended: Python 3.10+ and Jupyter Notebook / Google Colab.

Install dependencies:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

Open `Titanic_ML_Dataset_Preparation.ipynb` and run all cells. An internet connection is required to download the CSV dataset.

## Files
- `Titanic_ML_Dataset_Preparation.ipynb` – complete project notebook
- `README.md` – project description and run instructions
- `requirements.txt` – Python dependencies
