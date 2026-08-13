# Airbnb Price Category Prediction

An end-to-end supervised machine learning project that predicts whether an Airbnb listing belongs to the **high-price** or **low-price** category using listing characteristics.

This project was completed as part of the **Break Through Tech AI Program**, where I designed, trained, tuned, and evaluated multiple machine learning models while following the complete machine learning lifecycle.

---

## Project Overview

The objective of this project is to classify Airbnb listings into **high-price** or **low-price** categories based on property, host, location, and review information.

The project includes:

- Exploratory Data Analysis (EDA)
- Data Cleaning & Preprocessing
- Feature Engineering
- Decision Tree Classification
- Hyperparameter Tuning with GridSearchCV
- Neural Network Classification using TensorFlow/Keras
- Model Evaluation and Comparison

---

## Dataset

The dataset contains **28,022 Airbnb listings from New York City** and includes features describing:

- Property characteristics
- Host information
- Review scores
- Availability
- Neighborhood
- Room type

Target variable:

**price_category**

- High
- Low

---

The dataset is moderately imbalanced, with significantly more low-priced listings than high-priced listings.

### Class Distribution

![Class Distribution](images/class_distribution.png)

### Review Scores by Price Category

![Review Scores by Price Category](images/review_scores_by_price.png)

## Technologies

- Python
- Pandas
- NumPy
- Scikit-learn
- TensorFlow / Keras
- Matplotlib
- Seaborn

---

## Machine Learning Pipeline

1. Load and inspect the dataset
2. Perform exploratory data analysis
3. Clean and preprocess the data
4. Engineer features
5. Train a Decision Tree classifier
6. Tune hyperparameters using GridSearchCV
7. Train a Neural Network
8. Evaluate both models
9. Compare model performance

---

## Results

| Model | Accuracy | F1 Score |
|--------|---------:|---------:|
| Decision Tree | **79.29%** | **66.57%** |
| Neural Network | **83.19%** | **65.82%** |

### Key Findings

- The Neural Network achieved the highest overall accuracy.
- The Decision Tree achieved a slightly higher F1 score.
- Hyperparameter tuning significantly improved Decision Tree performance.
- The Decision Tree provided much greater interpretability through feature importance.


---

## Feature Importance

The Decision Tree identified the following features as the strongest predictors:

- accommodates
- room_type_Private room
- neighbourhood_group_cleansed_Manhattan
- review_scores_location
- host_total_listings_count

---

## Neural Network

A feedforward neural network was trained using TensorFlow/Keras.

The architecture included three hidden layers:

64 neurons with ReLU activation
32 neurons with ReLU activation
16 neurons with ReLU activation
Sigmoid output layer for binary classification

The network achieved higher accuracy than the Decision Tree, but its validation loss increased during later training epochs while training loss continued to decrease.

This indicates slight overfitting and suggests that regularization techniques could improve generalization.

---


---
Model Comparison

Although the Neural Network achieved higher overall accuracy, the Decision Tree produced a slightly better F1 score and was significantly easier to interpret.

For this problem, the Decision Tree offers a strong balance between predictive performance and interpretability.

Its feature importance scores make it easier to explain which listing characteristics influence price-category predictions, which can be valuable in a real-world decision-support system.

---

## Future Improvements

Possible future work includes:

- Early stopping to reduce neural network overfitting
- Dropout or other regularization techniques
- Additional feature engineering
- Natural Language Processing using listing descriptions
- Random Forest and XGBoost comparisons
- Improved handling of class imbalance

---

## Repository Structure

```
airbnb-price-prediction/
│
├── data/
│   └── airbnbListingsData.csv
│
├── images/
│   ├── class_distribution.png
│   ├── feature_importance.png
│   └── review_scores_by_price.png
│
├── notebooks/
│   └── Airbnb_Price_Prediction.ipynb
│
├── requirements.txt
│
└── README.md
```

---

## Running the Project

```bash
pip install -r requirements.txt
```

Open the notebook:

```
notebooks/Airbnb_Price_Prediction.ipynb
```

The notebook expects the dataset at :
data/airbnbListingsData.csv

Run all cells from top to bottom.

---

## Author

**Ethan Grinage**

Computer Science @ University at Albany

Break Through Tech AI Fellow