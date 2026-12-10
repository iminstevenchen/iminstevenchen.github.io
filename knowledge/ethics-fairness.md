# Fairness metrics don't all agree
date: 2026-10
tags: fairness, evaluation

Common definitions of a "fair" classifier:

- **Demographic parity**: each group gets positive predictions at the same rate.
- **Equalized odds**: true-positive and false-positive rates match across groups.
- **Calibration**: a score of 0.7 means a 70% chance in every group.

When base rates differ between groups, these definitions can't all hold at once. So choosing a metric is a value judgment about which errors matter most, and it should be made with the people affected, not just by the modeler.
