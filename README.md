# Customer Shopping Trends — Exploratory Analysis, Hypothesis Testing & kNN

An end-to-end analysis of **3,900 customer purchase records**, from exploratory analysis through a bootstrap hypothesis test to a k-nearest-neighbours classifier.

Data analysis course project · Team project (I did most of the analysis and modelling) · Grade: **95/100**

**Stack:** Python · pandas · NumPy · Matplotlib · Seaborn · scikit-learn · Jupyter

## What's inside

**1. Exploratory data analysis**
- Distributions of gender, product category, purchase amount, season and subscription status.
- Relationships between gender and product category, and between season and average spend.
- Findings: the data is mostly fashion purchases (clothing, accessories, footwear), there is no strong seasonal peak in demand, and there are about twice as many male as female customers.

**2. Hypothesis test: do men and women spend different amounts?**
- Bootstrap test with **5,000 resamples** of the difference in mean purchase amount.
- The observed difference is $0.71, with a 95% confidence interval of [−0.89, 2.23].
- The interval contains 0, so we **fail to reject H₀**: there is no significant difference in spend by gender.

**3. Classification: predicting subscription status with kNN**
- Categorical features were one-hot encoded and all features were standardised, since kNN is distance-based.
- *k* was chosen with **5-fold cross-validation** (best *k* = 134).
- The test accuracy is about **71.7%**. This is slightly **below the 73% you get by always predicting "not subscribed"**. The honest conclusion is that these demographic and behavioural features carry little signal about subscription. Next steps would be to compare against the majority-class baseline from the start, report precision and recall rather than accuracy alone, and try class weighting or other models.

## Run it

1. Download the public **Customer Shopping Trends** dataset from Kaggle and save it as `shopping_trends.csv` next to the notebook. The dataset is not included in this repo.
2. Install the libraries and open the notebook:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook shopping_trends_analysis.ipynb
```

The notebook is saved with its outputs, so every chart and result also shows directly on GitHub.
