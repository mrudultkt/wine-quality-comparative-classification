# Wine Quality Comparative Classification

A comparative Machine Learning project that predicts wine quality using two datasets (Red Wine and White Wine) and compares the performance of Logistic Regression and Random Forest classifiers.

## Project Overview

This project focuses on multi-class classification using wine quality datasets. The objective is to build predictive models, evaluate their performance, and compare:

- Red Wine vs White Wine datasets
- Logistic Regression vs Random Forest
- Class-wise prediction performance

The project follows a fair experimental setup by using identical preprocessing steps, train-test split settings, and evaluation metrics across both datasets.

## Objectives

- Explore and inspect both wine datasets
- Perform data quality checks
- Analyze class distribution
- Prepare data using a stratified train-test split
- Build multi-class classification models
- Compare model performance using consistent metrics
- Identify difficult quality classes
- Summarize findings with technical insights

## Dataset

The project uses two publicly available wine quality datasets:

- `winequality-red.csv`
- `winequality-white.csv`

Each record represents one wine sample with laboratory-measured chemical properties.

**Target variable:** `quality` (multi-class classification)

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Machine Learning Models

- **Logistic Regression** — baseline model using `StandardScaler` and `LogisticRegression(max_iter=5000)`
- **Random Forest Classifier** — tree-based model using 300 estimators and `random_state=42`

## Experimental Setup

- **Features (X):** all columns except `quality`
- **Target (y):** `quality`
- **Test size:** 20%
- **random_state:** 42
- **Stratified split:** `stratify=y`

Stratification preserves a similar class distribution in the training and test sets, making the comparison between models and datasets more consistent.

## Evaluation Metrics

- Accuracy
- Macro F1-Score
- Classification Report
- Confusion Matrix
- Class-wise precision and recall

## Final Results

| Dataset | Model               | Accuracy | Macro F1 |
|---------|---------------------|----------|----------|
| Red     | Logistic Regression | 0.5906   | 0.2776   |
| Red     | Random Forest        | 0.6875   | 0.4119   |
| White   | Logistic Regression | 0.5490   | 0.2367   |
| White   | Random Forest        | 0.6714   | 0.4218   |

## Key Findings

- Random Forest outperformed Logistic Regression on both datasets in accuracy and Macro F1-score.
- Red Wine achieved the highest accuracy overall with Random Forest (0.6875).
- White Wine achieved the highest Macro F1-score overall with Random Forest (0.4218).
- Random Forest improved substantially over Logistic Regression, especially for underrepresented quality classes.
- Quality class 3 was the hardest class: recall was 0.00 for both datasets and both models.
- Low-frequency classes are difficult to predict because they have very few examples compared with dominant quality classes.
- Accuracy alone does not fully describe multi-class performance; Macro F1 is important because it gives equal importance to each class.

## Final Conclusion

The Red Wine dataset was slightly easier to predict overall when accuracy is used, while the White Wine dataset achieved a slightly higher Macro F1-score with Random Forest. Random Forest was the better overall model because it consistently outperformed Logistic Regression on both datasets and both main metrics. The lower-frequency quality classes were the most confusing, with quality 3 having zero recall in both datasets for both models. This indicates that the models struggled to learn patterns for classes with very limited training examples. The confusion matrices also show substantial overlap between neighboring quality levels, particularly around qualities 5, 6, and 7. A useful next improvement would be to address class imbalance using `class_weight='balanced'`, followed by hyperparameter tuning if further optimization is required.


## Repository Structure

```
Wine-Quality-Comparative-Classification/
├── winequality-red.csv
├── winequality-white.csv
├── <notebook file name>.ipynb
└── README.md
```

## How to Run

1. **Clone the repository**
```bash
   git clone https://github.com/mrudultkt/wine-quality-comparative-classification.git
   cd wine-quality-comparative-classification
```

2. **Install the required dependencies**
```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

3. **Launch Jupyter Notebook**
```bash
   jupyter notebook
```

4. **Open the notebook**

   Open the ipynb file from the Jupyter interface.

5. **Run all cells**

   Use **Cell → Run All** (or run cells sequentially from top to bottom) to reproduce the full comparative study — data loading, EDA, preprocessing, model training, evaluation, and final conclusions.

**Note:** Ensure `winequality-red.csv` and `winequality-white.csv` are in the same directory as the notebook before running, since the notebook loads them using relative paths.