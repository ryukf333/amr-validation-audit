# How much does the validation split matter?
**An audit of an E. coli ampicillin resistance classification study**  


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

## Evidence and limits

- Of 1,936 metadata rows, 1,095 lacked an AMP outcome. The 629 resistant and 212 susceptible observations may represent a selected subset.
- The original split check reported zero overlap in MLST labels. Five unknown types shared a placeholder. Group separation alone cannot establish biological independence.
- Only XGBoost had repeated split results. Model selection procedures differed, so the table cannot establish a definitive winner.
- The audit reproduces aggregate statistics, not model training. It provides no external validation or evidence for clinical use.

