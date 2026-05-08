# Autism Prediction using Machine Learning

This project uses machine learning to predict autism spectrum disorder (ASD) based on screening questionnaire data.

## Dataset
- **File**: `train.csv`
- **Samples**: 800 records
- **Features**: 22 features including age, gender, ethnicity, questionnaire scores (A1-A10), etc.
- **Target**: Binary classification (Autism/No Autism)

## Project Structure
- `Autism_Preidiction_using_machine_Learning.ipynb` - Main Jupyter notebook with complete pipeline
- `train.csv` - Training dataset
- `best_model.pkl` - Trained Random Forest model
- `encoders.pkl` - Label encoders for categorical features
- `.gitignore` - Git ignore file

## Pipeline Overview

### 1. **Data Loading & Exploration**
   - Loaded and inspected the autism screening dataset
   - Identified missing values and data types

### 2. **Exploratory Data Analysis (EDA)**
   - Univariate analysis of numerical and categorical features
   - Box plots and histograms to identify outliers
   - Correlation analysis
   - Class distribution analysis

### 3. **Data Preprocessing**
   - Handled missing values in ethnicity and relation columns
   - Replaced outliers using IQR method and median
   - Applied label encoding to categorical features
   - Saved encoders for future predictions

### 4. **Model Training**
   - **Models Used**:
     - Decision Tree Classifier
     - Random Forest Classifier
     - XGBoost Classifier
   
   - **Hyperparameter Tuning**: RandomizedSearchCV with 20 iterations and 5-fold cross-validation
   - **Best Model**: Random Forest Classifier

### 5. **Model Evaluation**
   - **Test Accuracy**: 81.25%
   - **Cross-Validation Accuracy**: 92%
   - **Precision (Autism)**: 58%
   - **Recall (Autism)**: 58%

### 6. **Class Imbalance Handling**
   - Applied SMOTE (Synthetic Minority Oversampling Technique) to balance training data

## Model Performance

| Metric | Value |
|--------|-------|
| Test Accuracy | 81.25% |
| Cross-Validation Accuracy | 92% |
| Precision | 0.88 |
| Recall | 0.88 |
| F1-Score | 0.88 |

## Features Used
- A1_Score to A10_Score (Autism spectrum quotient)
- age
- gender
- ethnicity
- jaundice
- autism (family history)
- country_of_residence
- used_app_before
- result (screening score)
- age_desc
- relation (to the individual being tested)

## Installation

1. Clone the repository:
```bash
git clone https://github.com/ayush-711/Autism-Prediction.git
cd Autism-Prediction
```

2. Create and activate virtual environment:
```bash
python -m venv venv
venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install numpy pandas matplotlib seaborn scikit-learn imbalanced-learn xgboost jupyter
```

4. Run the notebook:
```bash
jupyter notebook Autism_Preidiction_using_machine_Learning.ipynb
```

## Usage

The trained model can be used to make predictions on new data. The notebook includes a predictive system that:
- Loads the trained model and encoders
- Accepts new screening data
- Returns autism prediction (ASD detected or No autism)

## Future Improvements
1. Improve model performance on autism detection (currently 58% recall)
2. Gather more balanced training data
3. Experiment with ensemble methods or deep learning
4. Implement confidence scores for predictions
5. Cross-validate with real-world clinical data

## Author
Ayush Kumar

## License
MIT
