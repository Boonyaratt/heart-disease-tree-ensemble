# Heart disease tree ensemble

How should two tree models combine their probabilities when missing a positive case carries more weight?

Super AI Engineer · [Explore the notebook](notebooks/main.ipynb)

## Choosing the blend and threshold

On five stratified folds, the selected blend used 35% XGBoost and 65% Random Forest. At threshold 0.390 it reached **OOF F2 0.5267** (cell 33). This experiment uses the separately linked Heart Disease Prediction competition.

## How it works

I worked on the separate Heart Disease Prediction challenge. Its tabular training records include a history-of-heart-disease-or-attack target used to compare two tree models across folds.

XGBoost boosts successive trees while Random Forest averages independently fitted trees. The notebook combines their held-out probabilities, searches blend weights and selects a threshold for the positive class.

```mermaid
flowchart TD
    n0["Stratified training folds"]
    n1["XGBoost"]
    n2["Random Forest"]
    n3["Weighted OOF probability"]
    n4["Select F2 threshold"]
    n5["Heart disease class"]
    n0 --> n1
    n0 --> n2
    n1 --> n3
    n2 --> n3
    n3 --> n4
    n4 --> n5
```

## Challenge brief

This Heart Disease Prediction competition has its own train.csv, test.csv and sample_submission.csv. Kaggle scores the submitted classes with F2. The 0.5267 below comes from the notebook’s held-out fold predictions on this challenge.

For each test record the two tree models first produce scores. The notebook combines them and applies a threshold to obtain the class for the submission. Changing that threshold trades missed positives against false alarms even if the underlying ranking stays fixed.

- [Kaggle challenge brief](https://www.kaggle.com/competitions/super-ai-engineer-ss-6-heart-disease-prediction) · [Kaggle data files](https://www.kaggle.com/competitions/super-ai-engineer-ss-6-heart-disease-prediction/data)

## Run the project

Extract the competition train and test files to the notebook’s configured directory. Run preprocessing and both fold loops before the blend and threshold search.

[Main notebook](notebooks/main.ipynb)

Archived source: `K_Fold_Heart_dicease_classification_final.ipynb`. Cell numbers refer to the saved notebook order.
