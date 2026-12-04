# data-analysis-IRIS
Small data analysis projects in Python. Each one follows the same workflow: inspect the data, clean it, explore it, test it, and report the result.

## Project 1: Iris species analysis

**Question:** Which measurements best separate the 3 iris species?

**Data:** Iris dataset built into scikit-learn (150 flowers, 4 measurements, 3 species). No download needed.

**Notebook:** `03_iris_analysis.ipynb`

**Steps:**
- Checked shape, missing values and duplicates (one duplicate row found)
- Compared measurements across species with charts
- Tested the difference in petal length with ANOVA
- Trained a logistic regression model and tested it with 5-fold cross-validation

**Result:**
- Petal measurements separate the species better than sepal measurements.
- Cross-validated accuracy: 97.3% (5 folds, range 93.3% to 100% )
**Limits:**
- Only 150 flowers, so each fold has 30 and one error moves the score by about 3 points.
- Iris is an easy, clean dataset. Most models score above 95%, so the accuracy shows the workflow works, not that the model is special.
- Real data is messier.
