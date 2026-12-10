# Cross-validation without data leakage
date: 2026-10
tags: evaluation, pipelines

k-fold cross-validation splits the data into k parts, trains on k−1 and tests on the last, then averages the scores. It gives a steadier estimate than one train/test split.

The classic mistake is **leakage**: scaling, imputing or selecting features on the full dataset before splitting. The fix is to put every preprocessing step inside a pipeline so it is fit only on each training fold.

```python
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import cross_val_score

model = make_pipeline(StandardScaler(), LogisticRegression(max_iter=1000))
scores = cross_val_score(model, X, y, cv=5, scoring="roc_auc")
```

For time series or repeated patients, split by time or by group so the test fold really is unseen.
