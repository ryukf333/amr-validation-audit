# How much does the validation split matter?
**An audit of an E. coli ampicillin resistance classification study**  
MD Fuad Al Hasan · Food Engineering & Technology · SUST

A classifier could reach **74.8% accuracy** on these 841 records by assigning every observation to the majority class. That makes accuracy alone a weak way to judge this experiment. I used the saved predictions summarized in confusion matrices to examine class-specific errors and compared random splits with splits grouped by sequence type (MLST).

![Sensitivity and specificity at a fixed threshold](comparison.png)

## What the numbers show

At the original 0.5 cutoff, the two logistic regression runs illustrate why metric choice matters. Accuracy changed by just 1.5 percentage points, while false positives fell from 92 to 15 and false negatives rose from 64 to 128. The second configuration was selected using the evaluation folds, so its results are exploratory.

| Grouped five-fold run | Accuracy | Balanced accuracy | MCC | ROC-AUC¹ |
|---|---:|---:|---:|---:|
| Majority baseline | .748 | .500 | .000² | .500 |
| Logistic regression | .815 | .732 | .488 | .858 |
| Selected logistic regression | .830 | .863 | .647 | .941 |
| Random forest | .820 | .722 | .490 | .868 |
| XGBoost | .882 | .838 | .685 | .936 |

¹ Model AUCs come from saved scores. A single confusion matrix cannot recover a ranking metric. The constant baseline has tied scores.  
² Zero follows the convention for constant predictions with an undefined correlation denominator.

## Does grouping change the conclusion?

For XGBoost, the five grouped runs averaged **0.693 MCC** versus **0.666** for random splits using the displayed scores. The original notebook reports 0.667 before rounding individual scores. Mean ROC-AUC was **0.942** versus **0.937**. These are descriptive differences. All runs reuse the same observations, and a higher grouped score does not establish that grouping improves predictions.

The original grouped split had validation sets of 101, 336, 89, 91 and 224 observations. The largest fold accounts for 40% of the pooled predictions. Pooled MCC and the unweighted mean of fold MCCs therefore answer different questions.

## Run the audit

Open [the annotated notebook](audit.ipynb) for a rendered walkthrough, or run the following from the repository root with Python 3.10 or later.

```bash
python audit.py
python -m unittest -v
```

Both commands use only the Python standard library. To redraw the figure, install the optional dependency and run the plotting script.

```bash
python -m pip install -r requirements.txt
python plot.py
```

## Evidence and limits

- Of 1,936 metadata rows, 1,095 lacked an AMP outcome. The 629 resistant and 212 susceptible observations may represent a selected subset.
- The original split check reported zero overlap in MLST labels. Five unknown types shared a placeholder. Group separation alone cannot establish biological independence.
- Only XGBoost had repeated split results. Model selection procedures differed, so the table cannot establish a definitive winner.
- The audit reproduces aggregate statistics, not model training. It provides no external validation or evidence for clinical use.

[Source notes and data dictionary](SOURCES.md) · [Confusion counts](counts.csv) · [Repeated scores](splits.csv)
