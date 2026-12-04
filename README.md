# Replication Package

This repository accompanies *A Comprehensive Study of Bugs in Modern Distributed Deep Learning Systems*. The study analyzes practitioner-facing issues in DeepSpeed, Megatron-LM, and Colossal-AI. The final dataset contains 849 issues, with 496 from DeepSpeed, 48 from Megatron-LM, and 305 from Colossal-AI.

## Files

| File | Contents |
| --- | --- |
| [`data-collection.xlsx`](data-collection.xlsx) | Collected GitHub issue records, including issue URLs, titles, creation timestamps, labels, and comment counts. |
| [`issue-analysis.xlsx`](issue-analysis.xlsx) | Final screened and annotated dataset, with issue-level symptom, root-cause, and fix-pattern labels. The workbook also records issue open duration and comment count. |
| [`issue-analysis-kappa.xlsx`](issue-analysis-kappa.xlsx) | Paired annotations for the inter-rater agreement analysis. The primary and `(2)` columns contain the two sets of labels used for Cohen's kappa. |
| [`cross-framework-stats.md`](cross-framework-stats.md) | Stage-level contingency tables, expected-frequency checks, pairwise test results, Benjamini–Yekutieli-adjusted p-values, and Cramér's V. |

## Reproducing the analyses

1. Use the GitHub issue URL to match records across workbooks. Start with [`issue-analysis.xlsx`](issue-analysis.xlsx) for the final dataset and use `Symptom` to identify each issue's stage and symptom category. Ignore the `(xiugai)` prefix on two symptom entries when reading their stages.
2. To reconstruct the cross-framework comparisons, count categories by framework and stage. Use the 849 issues for symptoms, the 786 issues with a known root-cause label for root causes, and the 613 issues with both a known root cause and a known fix pattern for fix patterns. Treat blank labels and `Unknown` as unidentified. The [statistical settings](cross-framework-stats.md#statistical-measures) document the expected-frequency rule, Monte Carlo draws and seeds, multiple-testing adjustment, and effect-size calculation.
3. For the agreement analysis, use the paired columns in [`issue-analysis-kappa.xlsx`](issue-analysis-kappa.xlsx) for symptoms, root causes, fix patterns, and the distributed-specific or general classification.
