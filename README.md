# personal-loan-classification
Machine learning classification project to predict personal loan acceptance for AllLife Bank using customer demographic and financial behavior data.
# AllLife Bank Personal Loan Prediction

## Project Overview
AllLife Bank is a fast-growing retail bank looking to increase its personal loan portfolio by converting existing liability customers into borrowers. The goal of this project is to build a machine learning classification model that predicts which existing customers are most likely to accept a personal loan offer.

This solution helps the marketing team run more targeted campaigns, improve conversion rates, reduce wasted marketing spend, and increase profitability.

## Business Problem
AllLife Bank has a large base of deposit customers but relatively fewer borrowing customers. A previous pilot campaign achieved a 9% conversion rate, showing potential for growth. To improve campaign efficiency, the bank needs a predictive model that can identify customers with a high probability of accepting a personal loan.

## Objective
Build a predictive classification model to:
- Identify key factors influencing personal loan acceptance
- Segment high-potential customers
- Improve marketing conversion efficiency
- Support business growth through better targeting

## Dataset Information
The dataset contains **5,000 customer records** and **14 variables**. The target variable is:

- `Personal_Loan`: Whether the customer accepted the loan offer
  - `0` = No
  - `1` = Yes

### Features
- `ID`: Customer ID
- `Age`: Age in completed years
- `Experience`: Years of professional experience
- `Income`: Annual income (in thousand dollars)
- `ZIPCode`: Home ZIP code
- `Family`: Family size
- `CCAvg`: Average monthly credit card spending (in thousand dollars)
- `Education`: Education level
- `Mortgage`: Mortgage value (in thousand dollars)
- `Securities_Account`: Has securities account or not
- `CD_Account`: Has certificate of deposit account or not
- `Online`: Uses internet banking or not
- `CreditCard`: Uses credit card from another bank or not

## Key Data Insights
Some important findings from exploratory data analysis:

- The target class is imbalanced: only about **9.6%** of customers accepted the personal loan.
- `Income`, `CCAvg`, and `CD_Account` are strong predictors of loan acceptance.
- `Education`, `Family`, and `Mortgage` show moderate influence.
- `Age`, `Experience`, `Online`, `Securities_Account`, and `CreditCard` have relatively weak predictive impact.
- `Experience` contained invalid negative values, which were replaced using the median of valid experience values.
- `ID` and `ZIPCode` were dropped because they do not add meaningful predictive value.

## Data Preprocessing
The following preprocessing steps were performed:
- Removed `ID` and `ZIPCode`
- Replaced negative values in `Experience` with median valid experience
- Retained outliers in `Income`, `CCAvg`, and `Mortgage` because they likely represent real customer behavior
- One-hot encoded `Education`
- Split data into training and test sets (70:30)

## Model Building
Three decision tree variations were compared:
1. Decision Tree (default sklearn)
2. Decision Tree (pre-pruning)
3. Decision Tree (post-pruning)

## Model Evaluation Metrics
Since missing potential loan customers is costly for the bank, **Recall** was treated as an important metric. Precision and F1-score were also considered to maintain a balance between finding true positives and avoiding unnecessary targeting.

### Test Set Performance

| Model | Accuracy | Recall | Precision | F1 Score |
|------|----------|--------|-----------|----------|
| Decision Tree (Default) | 0.9867 | 0.9128 | 0.9510 | 0.9315 |
| Decision Tree (Pre-Pruning) | 0.7793 | 1.0000 | 0.3104 | 0.4738 |
| Decision Tree (Post-Pruning) | 0.9793 | 0.8591 | 0.9275 | 0.8920 |

## Final Model Selection
The **default Decision Tree** was selected as the final model.

Although it overfits on training data, it performs very strongly on unseen test data and offers the best balance of:
- High recall
- High precision
- Strong F1-score

This makes it effective for identifying likely loan customers while controlling unnecessary campaign spend.

## Business Insights
- **High-income customers** are significantly more likely to accept personal loans.
- Customers with **higher credit card spending (`CCAvg`)** show strong loan interest.
- Customers with a **CD account** are highly likely to convert.
- **Education level** and **family size** have moderate influence.
- Behavioral and financial strength matter more than basic demographic attributes.

## Recommendations
- Prioritize customers with high `Income` and high `CCAvg`
- Create focused campaigns for `CD_Account` holders
- Personalize offers for customers with higher education and larger families
- Use model scores to improve marketing ROI
- Continuously retrain and monitor the model with new data
- Enrich future models with transaction history and additional product relationship data

## Tech Stack
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## How to Run
1. Clone the repository
2. Install dependencies
3. Open the notebook
4. Run all cells in sequence

```bash
pip install -r requirements.txt
```

## Project Outcome
This project demonstrates how machine learning can support business decision-making by identifying customers most likely to accept a personal loan, enabling more effective and efficient marketing strategies.

*Note: This project is based on a case study provided by Great Learning. Implementation and analysis are my own.*
