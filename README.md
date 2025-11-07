# Movie Reviews Classification - Project 3

## Overview

This project implements and compares multiple machine learning algorithms for binary sentiment classification of IMDB movie reviews. The goal is to classify reviews as either positive or negative using various classification techniques and evaluate their performance.

## Dataset

- **Source**: IMDB Movie Reviews Dataset
- **Total Samples**: 49,998 reviews
- **Training Set**: 24,999 reviews (50% positive, 50% negative)
- **Testing Set**: 24,999 reviews (50% positive, 50% negative)
- **Features**: 1,000 most frequent words (one-hot encoded)
- **Labels**: Binary classification (0 = negative, 1 = positive)

## Models Evaluated

The project compares four different machine learning algorithms:

1. **K-Nearest Neighbors (KNN)**
2. **Multinomial Naive Bayes**
3. **Random Forest**
4. **Gradient Boosting**

## Methodology

- **Cross-Validation**: 4-fold cross-validation for hyperparameter tuning
- **Normalization Methods**: Tested 4 different normalization approaches (StandardScaler, MinMaxScaler, MaxAbsScaler, and None)
- **Total Configurations**: 246 model configurations tested
- **Evaluation Metrics**: Accuracy, generalization gap, training time

## Results Summary

### Model Performance

| Model | CV Accuracy | Test Accuracy | Generalization Gap | Training Time |
|-------|------------|---------------|-------------------|---------------|
| **Gradient Boosting** | 0.8470 (±0.0062) | **0.8486** | -0.0016 | 95.29s |
| **Naive Bayes** | 0.8324 (±0.0061) | 0.8323 | 0.0000 | **0.34s** |
| **Random Forest** | 0.8286 (±0.0068) | 0.8314 | -0.0027 | 6.59s |
| **KNN** | 0.6377 (±0.0159) | 0.6420 | -0.0043 | 5.85s |

### Best Model: **Naive Bayes**

- **Test Accuracy**: 0.8323
- **Composite Score**: 0.928
- **Training Time**: 0.34 seconds (fastest)
- **Best Hyperparameters**: Alpha = 5.0
- **Best Normalization**: None

### Key Findings

1. **Accuracy Ranking**: Gradient Boosting achieved the highest accuracy (0.8486), followed by Naive Bayes (0.8323)
2. **Normalization Impact**: None of the models benefited from normalization - raw features performed best
3. **Generalization**: All models showed excellent generalization with minimal overfitting
4. **Computational Efficiency**: Naive Bayes was the fastest, while Gradient Boosting was the slowest

## Project Structure

```
Project_3_Ahnaf/
├── notebooks/
│   ├── hw3_analysis.ipynb          # Main analysis notebook
│   ├── best_model_config.json      # Best model configuration
│   ├── final_summary_report.txt    # Detailed results summary
│   ├── model_comparison_results.csv # Comparison results
│   ├── model_comparison_summary.csv # Summary statistics
│   ├── *_detailed_results.csv      # Detailed results for each model
│   ├── *.png                       # Visualization plots
│   └── [Large files - kept locally]
│       ├── *.pkl                   # Trained model files
│       ├── X_train.csv             # Training features
│       ├── X_test.csv              # Testing features
│       ├── y_train.csv             # Training labels
│       └── y_test.csv              # Testing labels
└── README.md
```

## Visualizations

The project includes several visualizations:
- Class distribution
- Model performance comparison
- ROC curves
- Confusion matrices
- Feature importance
- Hyperparameter sensitivity analysis
- Normalization impact
- Misclassification analysis
- Best model selection

## Running the Project

1. Ensure you have the required dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn
   ```

2. Place your data files (`X_train.csv`, `X_test.csv`, `y_train.csv`, `y_test.csv`) in the `notebooks/` directory

3. Open and run `notebooks/hw3_analysis.ipynb` in Jupyter Notebook or JupyterLab

## Note on Large Files

Large files (model files `.pkl` and data files `.csv`) are kept locally and are not pushed to GitHub due to file size limitations:
- Model files: `*.pkl` (ranging from 32KB to 191MB)
- Data files: `X_train.csv`, `X_test.csv` (95MB each)

These files are excluded via `.gitignore` but remain available locally for running the analysis.

## Recommendations

- **For Production Deployment**: Use Naive Bayes with no normalization (best balance of accuracy and speed)
- **For Real-time Applications**: Naive Bayes is recommended for its speed (0.34s training time)
- **For Maximum Accuracy**: Gradient Boosting achieved the highest test accuracy (0.8486)
- **For Interpretability**: Random Forest and Gradient Boosting provide feature importance insights

## Author

Ahnaf Labib

## Course

CSC 496 - Introduction to Machine Learning

