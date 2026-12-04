# Replication package

Replication materials for *A Comprehensive Study of Bugs in Modern Distributed Deep Learning Systems*. The annotated dataset contains 849 GitHub issues from DeepSpeed (496), Megatron-LM (48), and Colossal-AI (305).

## Files

| File | Contents |
| --- | --- |
| [`data-collection.xlsx`](data-collection.xlsx) | GitHub issue records collected before manual screening. |
| [`issue-analysis.xlsx`](issue-analysis.xlsx) | Final issue labels for symptoms, root causes, and fix patterns, with open durations and comment counts. |
| [`issue-analysis-kappa.xlsx`](issue-analysis-kappa.xlsx) | Paired annotations for Cohen's κ. Columns ending in `(2)` hold the second set of labels. |
| [`cohen-kappa.xlsx`](cohen-kappa.xlsx) | Cohen's κ for the five validation rounds, the pooled validation set, and the full dataset. |
| [`cross-framework-stats.md`](cross-framework-stats.md) | Contingency tables by stage, expected-frequency checks, pairwise tests, adjusted p-values, and Cramér's V. |

## Cross-framework comparisons

Use the `Symptom` column in `issue-analysis.xlsx` to group issues by stage and symptom category. Remove the `(xiugai)` prefix when reading stage labels. The tables group `General Runtime & Behavioral Errors` under `General Runtime & Behavioral Error`.

The pairwise tests use all 849 issues for symptoms, 786 with a known root cause for root causes, and 613 with both a known root cause and a known fix pattern for fix patterns. The [statistical settings](cross-framework-stats.md#statistical-measures) describe the tests and their parameters.

## Inter-rater agreement

Read the paired annotations in workbook order (DeepSpeed, Megatron-LM, Colossal-AI), counting rows with an issue URL. Trim and collapse whitespace in the labels before calculating Cohen's κ. The validation set covers issues 425–849 in five consecutive rounds of 85 issues. Calculate each pooled value from all paired labels in its partition.
