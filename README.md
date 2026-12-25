# AdmissionIQ | Which leads should a sales team call first?

**At the same limit of 597 leads, the random forest ranked 473 historical buyers in the shortlist, compared with 459 for logistic regression.** The comparison measures ranking quality on historical records. Whether changing call order increases sales needs a live experiment.

[View the executed notebook](AdmissionIQ.ipynb) · [Compare the models](reports/comparison.csv) · [Explore the segments](reports/segments.csv)

## What a sales manager could do

With capacity for about a third of enquiries, try the highest-ranked leads first. Keep follow-up options open for the remaining groups. The cold group still contained 75 buyers. Honour all phone and email opt-outs.

| Forest segment | Leads | Historical buyers | Conversion |
|---|---:|---:|---:|
| Hot | 636 | 489 | 76.89% |
| Warm | 422 | 148 | 35.07% |
| Cold | 790 | 75 | 9.49% |
| All test leads | 1,848 | 712 | 38.53% |

## How the decision was made

- Split 9,240 X Education enquiries into 7,392 training and 1,848 test records. Excluded identifiers, sales status tags and staff assessments.
- Compared a 13-input logistic pipeline with a 10-input forest. The original five-fold search tested 30 forest configurations. The notebook reuses the winning settings to avoid repeating 150 fits.
- Chose the highest recall at 80% or better precision on pooled training-fold predictions. On the test split the forest achieved 0.8630 ROC-AUC, 68.68% recall and 76.89% precision. **The 80% precision target did not hold on the test set.**
- Used the frozen forest cutoff of about 0.4874 for high priority and an illustrative threshold of 0.25 for warm leads. The equal-capacity comparison above is a separate ranking analysis.

## Reproduce

1. Obtain Leads.csv from the [X Education case study repository](https://github.com/nive2530/Customer-Segmentation-Lead-Scoring-System-for-Predicting-Lead-Conversion-Using-Logistic-Regression). Place it beside the notebook or upload it to a fresh Colab session.
2. In a Python 3.11 or 3.12 notebook environment, install dependencies with `%pip install -r requirements.txt` and restart the kernel if needed. Upload requirements.txt too if using Colab.
3. Run the notebook in order. It writes only aggregate CSV reports. The raw data and trained model are excluded.

## Limits and next test

The dataset lacks timestamps to establish whether all web activity and profile fields were available before the first call. Some sources also share one CRM entry method. Earlier development included full-data exploration and inspection of the holdout. Validate on a later cohort with features frozen at enquiry time. Then compare two calling policies at equal capacity in a randomised pilot.
