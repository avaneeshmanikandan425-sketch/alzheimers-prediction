# Predicting Alzheimer's Disease Diagnosis

**Big Data at Berkeley, Advanced Machine Learning Bootcamp (Fall 2026), Group 6**
Team: Ojas Linge, Devaj Vohra, Avaneesh Manikandan

## Research question
Can demographic, clinical, and lifestyle factors be used to predict an Alzheimer's diagnosis, and which kind of factor matters most?

## What we did
1. **Cleaned the data:** checked for missing values and duplicate rows, and removed columns with no medical meaning (like patient ID).
2. **Grouped the features:** sorted 31 patient characteristics into groups (demographic, lifestyle, medical history, and more) to test which group matters most.
3. **Explored the data:** about 35% of the patients have Alzheimer's, so a model that always guesses "no" would already be about 65% accurate. Because of this, we judged our models by recall and F1 score, not only accuracy.
4. **Built models:** k-nearest neighbors (testing many values of k) and logistic regression, using a 70/30 train/test split and standardized features.

## How to run
Open `Advanced_Machine_Learning_Bootcamp_Showcase.ipynb` in Google Colab or Jupyter and run the cells from top to bottom.

## Tools
Python, pandas, NumPy, scikit-learn, matplotlib, seaborn
