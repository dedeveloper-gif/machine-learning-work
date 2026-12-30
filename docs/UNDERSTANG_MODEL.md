# Understand Your Own Model (Section 3.9)

RUGWIRO HIRWA ALDO AMI TRESOR
L5SODA

This document proves I understand every decision in my Logistic Regression model. My teacher may ask these questions during defence — here are my answers in my own words.

## 1. What is the difference between training data and testing data?

Training data is the part of the dataset the model learns from. Testing data is a separate part the model never sees during training, used to check whether the model generalises to unseen students. If we tested on training data, we could not know whether the model actually learned or just memorised.

## 2. Why did you use 80% training / 20% testing?

80/20 is the standard starting split: enough data for training without wasting too much. Because we have only 150 rows, using a smaller test set (20% = 30 rows) keeps enough data to train while still giving us an unseen sample to evaluate.

## 3. Why `stratify=y`?

Stratification keeps the Pass/Fail proportion the same in both sets. Without it, by chance one set could be mostly Pass and the other mostly Fail, giving misleading results.

## 4. What is `random_state=42`?

It fixes the random seed so the split is the same every time. Reproducibility is important: anyone running my notebook will get the same result.

## 5. Why did you choose Logistic Regression?

- Simple and explainable — the teacher can ask how it works.
- Fast to train on small data.
- Outputs a probability (useful for real decisions).
- A good baseline for binary classification (Pass/Fail).
- Section 3.6 lists it as "a good first baseline".

## 6. What does `fit()` do?

`fit()` tells the model to learn from the training data. Logistic Regression learns a coefficient (weight) for each feature, plus an intercept, using an optimisation algorithm (gradient descent or a solver). The learned weights produce the probabilities.

## 7. What does `predict()` do?

`predict()` uses the learned weights on new data and returns a class label (0 = Fail, 1 = Pass) for each row, by comparing the model's probability to 0.5.

## 8. How do you interpret the coefficients?

The coefficient of a feature shows how strongly it pushes toward Pass (positive) or Fail (negative). In our model, `attendance_rate` and `previous_score` have the largest positive coefficients, meaning the model relies on them most. This matches the visualizations.

## 9. What is accuracy, and why is it not enough?

Accuracy = correct predictions / total predictions. It is not enough because a model that always predicts the majority class can still be 80% accurate while being useless. Precision and recall expose that problem.

## 10. What does the confusion matrix show?

It shows four numbers: true positives (Pass predicted Pass), true negatives (Fail predicted Fail), false positives (Fail predicted Pass), and false negatives (Pass predicted Fail). The diagonal cells are correct predictions; the off-diagonal cells are errors.

## 11. What is the difference between precision and recall?

- **Precision** focuses on the quality of positive predictions: of predicted Pass, how many are right?
- **Recall** focuses on coverage of the positive class: of actual Pass, how many did we catch?

## 12. Which error is worse in our context?

In our context, a **false positive** (a failing student predicted as Pass) is worse because that student would not receive extra support. A false negative (passing student predicted as Fail) just gives a strong student extra attention — less harmful.

## 13. What are the limits of your model?

Synthetic small dataset, only one algorithm tested, no cross-validation, strong correlation in features, no fairness analysis across parent-education groups. I wrote these limits in `docs/REPORT.md` Section 8.

## 14. What would you do to improve it?

- Collect real anonymised data (with permission).
- Try Decision Tree, KNN, Random Forest and compare results.
- Use k-fold cross-validation.
- Add features like health, distance to school, family situation.
- Run a fairness check by subgroup.