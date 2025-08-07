# Titanic Survival Prediction

This project predicts passenger survival on the Titanic using machine learning models.

## Dataset

- Source: [Kaggle Titanic Dataset](https://www.kaggle.com/competitions/titanic)
- Features used: Sex, Pclass, Fare, Age, Embarked

## Workflow

1. **Data Cleaning**

   - Dropped columns with many missing values (Cabin)
   - Imputed missing values for Age and Embarked
   - Encoded categorical variables

2. **Feature Selection**

   - Selected features based on correlation with survival

3. **Modeling**
   - Logistic Regression (baseline)
   - Random Forest Classifier (best performance)

## Results

- **Best Model:** Random Forest Classifier
- **Accuracy:** `0.8156` (using primary features: Sex, Pclass, Fare)

## How to Run

1. Install requirements:  
   `pip install pandas numpy matplotlib seaborn scikit-learn`
2. Run the notebook:  
   Open `code.ipynb` in Jupyter or VS Code and run all cells.

## Conclusion

Random Forest Classifier outperformed other models for this dataset. Feature selection and data preprocessing were key to achieving good accuracy.

