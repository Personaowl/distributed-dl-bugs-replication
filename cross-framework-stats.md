# Cross-framework contingency tables and pairwise test results

## Sample sizes

| Dimension | DeepSpeed | Megatron-LM | Colossal-AI | Included (all frameworks) | Excluded (all frameworks) |
| --- | ---: | ---: | ---: | ---: | ---: |
| Symptoms | 496 | 48 | 305 | 849 | 0 |
| Root causes | 453 | 44 | 289 | 786 | 63 |
| Fix patterns | 355 | 26 | 232 | 613 | 236 |

## Statistical measures

| Measure | Definition or setting |
| --- | --- |
| Counts | Category counts are based on [issue-analysis.xlsx](issue-analysis.xlsx), with blank labels treated as unknown. |
| Pairwise sample | Symptom and root-cause comparisons use issues with an identifiable label in the relevant dimension. Fix-pattern comparisons require both labels to be identifiable. Categories with zero observations in both frameworks are omitted. n₁ and n₂ follow the order in the framework pair. K is the number of retained categories. |
| Expected frequency (E) | Row total × column total / pair total. The denominator for the percentage of cells with E < 5 is 2K. |
| Pearson χ² | Uncorrected Pearson statistic. The asymptotic test uses K − 1 degrees of freedom when min E ≥ 1 and at most 20% of cells have E < 5. |
| Monte Carlo (MC) | Fixed row and column totals, with Pearson χ² as the statistic. B = 100,000 draws per sparse table. b counts draws with χ² at least as large as observed. Raw p = (b + 1)/(B + 1). |
| Simulation settings | NumPy 2.1.3, PCG64, master seed 20261124. Category columns are sorted alphabetically before sampling the first framework row from the multivariate hypergeometric distribution. The seed sequence is [master seed, stage (1–5), dimension (0–2 in sample-size table order), pair (1–3 in display order)]. |
| BY-adjusted p | Benjamini–Yekutieli adjustment across all 43 testable comparisons. Bold values are below 0.05. |
| Cramér’s V | √(χ²/N) for a 2 × K table, with N = n₁ + n₂. |
| NA | No known fix pattern for Megatron-LM at the inference stage. The two affected comparisons are excluded from BY adjustment. |

| Planned | Asymptotic Pearson | Monte Carlo | Not testable | BY-adjusted p < 0.05 | BY-adjusted p ≥ 0.05 |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 45 | 4 | 39 | 2 | 8 | 35 |

## Stage 1. Package Build & Import

### Symptoms

| Category | DeepSpeed | Megatron-LM | Colossal-AI | Total |
| --- | ---: | ---: | ---: | ---: |
| 1.1 Installation & Build Failure | 94 | 5 | 40 | 139 |
| 1.2 Import & API Usage Error | 20 | 5 | 37 | 62 |
| 1.3 Package & Resource Acquisition Failure | 4 | 1 | 4 | 9 |
| **Total** | 118 | 11 | 81 | 210 |

### Root causes

| Category | DeepSpeed | Megatron-LM | Colossal-AI | Total |
| --- | ---: | ---: | ---: | ---: |
| Mismatched version/compatibility | 41 | 1 | 41 | 83 |
| Deficient build environment | 28 | 1 | 9 | 38 |
| Gapped component/dependency | 15 | 4 | 12 | 31 |
| Misconfigured environment/path | 17 | 3 | 10 | 30 |
| Temporary/operational disruption | 3 | 1 | 3 | 7 |
| Flawed framework/API | 4 | 0 | 1 | 5 |
| Unknown | 10 | 1 | 5 | 16 |
| **Total** | 118 | 11 | 81 | 210 |

### Fix patterns

| Category | DeepSpeed | Megatron-LM | Colossal-AI | Total |
| --- | ---: | ---: | ---: | ---: |
| Configure environment and launch settings | 20 | 2 | 5 | 27 |
| Manage versions and dependencies | 80 | 7 | 54 | 141 |
| Tune distributed APIs, communication, and features | 1 | 0 | 3 | 4 |
| Maintain network and hardware infrastructure | 0 | 0 | 0 | 0 |
| Optimize memory, model, and data resources | 0 | 0 | 0 | 0 |
| Revise code, logic, and serving behavior | 0 | 0 | 0 | 0 |
| **Total** | 101 | 9 | 62 | 172 |

### Expected-frequency checks

| Dimension | Framework pair | n₁ | n₂ | K | Min E | Cells with E < 1 | Cells with E < 5 | % with E < 5 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Symptom | DeepSpeed / Megatron-LM | 118 | 11 | 3 | 0.4264 | 1 | 3 | 50.0% |
| Symptom | DeepSpeed / Colossal-AI | 118 | 81 | 3 | 3.2563 | 0 | 2 | 33.3% |
| Symptom | Megatron-LM / Colossal-AI | 11 | 81 | 3 | 0.5978 | 1 | 2 | 33.3% |
| Root cause | DeepSpeed / Megatron-LM | 108 | 10 | 6 | 0.3390 | 2 | 8 | 66.7% |
| Root cause | DeepSpeed / Colossal-AI | 108 | 76 | 6 | 2.0652 | 0 | 4 | 33.3% |
| Root cause | Megatron-LM / Colossal-AI | 10 | 76 | 6 | 0.1163 | 3 | 8 | 66.7% |
| Fix pattern | DeepSpeed / Megatron-LM | 101 | 9 | 3 | 0.0818 | 2 | 3 | 50.0% |
| Fix pattern | DeepSpeed / Colossal-AI | 101 | 62 | 3 | 1.5215 | 0 | 2 | 33.3% |
| Fix pattern | Megatron-LM / Colossal-AI | 9 | 62 | 3 | 0.3803 | 2 | 3 | 50.0% |

### Pairwise tests

| Dimension | Framework pair | Method | χ² | MC b | Raw p | BY-adjusted p | Cramér’s V |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| Symptom | DeepSpeed / Megatron-LM | MC | 6.59667 | 7130 | 0.071309287 | 0.95274271 | 0.2261 |
| Symptom | DeepSpeed / Colossal-AI | MC | 20.66641 | 1 | 1.99998e-05 | **0.00093524035** | 0.3223 |
| Symptom | Megatron-LM / Colossal-AI | MC | 0.33795 | 100000 | 1 | 1 | 0.0606 |
| Root cause | DeepSpeed / Megatron-LM | MC | 9.70735 | 10884 | 0.10884891 | 1 | 0.2868 |
| Root cause | DeepSpeed / Colossal-AI | MC | 8.39356 | 13409 | 0.13409866 | 1 | 0.2136 |
| Root cause | Megatron-LM / Colossal-AI | MC | 8.79079 | 16526 | 0.16526835 | 1 | 0.3197 |
| Fix pattern | DeepSpeed / Megatron-LM | MC | 0.11545 | 100000 | 1 | 1 | 0.0324 |
| Fix pattern | DeepSpeed / Colossal-AI | MC | 6.06043 | 5720 | 0.057209428 | 0.82315539 | 0.1928 |
| Fix pattern | Megatron-LM / Colossal-AI | MC | 2.11272 | 36701 | 0.36701633 | 1 | 0.1725 |

## Stage 2. Communication Setup

### Symptoms

| Category | DeepSpeed | Megatron-LM | Colossal-AI | Total |
| --- | ---: | ---: | ---: | ---: |
| 2.1 Initialization & Launch Setup Failure | 37 | 1 | 33 | 71 |
| 2.2 Connection & Timeout Error | 3 | 0 | 3 | 6 |
| 2.3 Configuration Error | 1 | 0 | 1 | 2 |
| **Total** | 41 | 1 | 37 | 79 |

### Root causes

| Category | DeepSpeed | Megatron-LM | Colossal-AI | Total |
| --- | ---: | ---: | ---: | ---: |
| Flawed launcher and environment configuration | 22 | 1 | 14 | 37 |
| Mismatched software and dependency compatibility | 5 | 0 | 10 | 15 |
| Incompatible network/system configuration | 4 | 0 | 8 | 12 |
| Inadequate understanding and documentation gap | 5 | 0 | 5 | 10 |
| Unknown | 5 | 0 | 0 | 5 |
| **Total** | 41 | 1 | 37 | 79 |

### Fix patterns

| Category | DeepSpeed | Megatron-LM | Colossal-AI | Total |
| --- | ---: | ---: | ---: | ---: |
| Configure environment and launch settings | 22 | 1 | 12 | 35 |
| Manage versions and dependencies | 2 | 0 | 3 | 5 |
| Tune distributed APIs, communication, and features | 4 | 0 | 9 | 13 |
| Maintain network and hardware infrastructure | 6 | 0 | 4 | 10 |
| Optimize memory, model, and data resources | 0 | 0 | 0 | 0 |
| Revise code, logic, and serving behavior | 0 | 0 | 0 | 0 |
| **Total** | 34 | 1 | 28 | 63 |

### Expected-frequency checks

| Dimension | Framework pair | n₁ | n₂ | K | Min E | Cells with E < 1 | Cells with E < 5 | % with E < 5 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Symptom | DeepSpeed / Megatron-LM | 41 | 1 | 3 | 0.0238 | 4 | 5 | 83.3% |
| Symptom | DeepSpeed / Colossal-AI | 41 | 37 | 3 | 0.9487 | 1 | 4 | 66.7% |
| Symptom | Megatron-LM / Colossal-AI | 1 | 37 | 3 | 0.0263 | 4 | 5 | 83.3% |
| Root cause | DeepSpeed / Megatron-LM | 36 | 1 | 4 | 0.1081 | 4 | 7 | 87.5% |
| Root cause | DeepSpeed / Colossal-AI | 36 | 37 | 4 | 4.9315 | 0 | 1 | 12.5% |
| Root cause | Megatron-LM / Colossal-AI | 1 | 37 | 4 | 0.1316 | 4 | 5 | 62.5% |
| Fix pattern | DeepSpeed / Megatron-LM | 34 | 1 | 4 | 0.0571 | 4 | 6 | 75.0% |
| Fix pattern | DeepSpeed / Colossal-AI | 34 | 28 | 4 | 2.2581 | 0 | 3 | 37.5% |
| Fix pattern | Megatron-LM / Colossal-AI | 1 | 28 | 4 | 0.1034 | 4 | 6 | 75.0% |

### Pairwise tests

| Dimension | Framework pair | Method | χ² | MC b | Raw p | BY-adjusted p | Cramér’s V |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| Symptom | DeepSpeed / Megatron-LM | MC | 0.10783 | 100000 | 1 | 1 | 0.0507 |
| Symptom | DeepSpeed / Colossal-AI | MC | 0.02351 | 100000 | 1 | 1 | 0.0174 |
| Symptom | Megatron-LM / Colossal-AI | MC | 0.12083 | 100000 | 1 | 1 | 0.0564 |
| Root cause | DeepSpeed / Megatron-LM | MC | 0.62560 | 100000 | 1 | 1 | 0.1300 |
| Root cause | DeepSpeed / Colossal-AI | Asymptotic Pearson | 4.76497 | — | 0.18983838 | 1 | 0.2555 |
| Root cause | Megatron-LM / Colossal-AI | MC | 1.57477 | 100000 | 1 | 1 | 0.2036 |
| Fix pattern | DeepSpeed / Megatron-LM | MC | 0.53708 | 100000 | 1 | 1 | 0.1239 |
| Fix pattern | DeepSpeed / Colossal-AI | MC | 4.92978 | 19056 | 0.19056809 | 1 | 0.2820 |
| Fix pattern | Megatron-LM / Colossal-AI | MC | 1.27473 | 100000 | 1 | 1 | 0.2097 |

## Stage 3. Data & Model Preparation

### Symptoms

| Category | DeepSpeed | Megatron-LM | Colossal-AI | Total |
| --- | ---: | ---: | ---: | ---: |
| 3.1 Data/Model Loading Failure | 7 | 5 | 15 | 27 |
| 3.2 API & Configuration Error | 3 | 1 | 6 | 10 |
| 3.3 Data/Model Inconsistency & Mismatch | 3 | 0 | 4 | 7 |
| 3.4 Memory & Performance Anomaly | 2 | 1 | 1 | 4 |
| 3.5 General Runtime & Behavioral Error | 1 | 1 | 1 | 3 |
| **Total** | 16 | 8 | 27 | 51 |

### Root causes

| Category | DeepSpeed | Megatron-LM | Colossal-AI | Total |
| --- | ---: | ---: | ---: | ---: |
| Incorrect API usage and preparation configuration | 8 | 3 | 11 | 22 |
| Misconfigured data-model vocab, paths, and ZeRO initialization | 1 | 5 | 4 | 10 |
| Misaligned parameter, tensor, and model structure | 5 | 0 | 3 | 8 |
| Incompatible dependency/framework feature | 1 | 0 | 6 | 7 |
| Unknown | 1 | 0 | 3 | 4 |
| **Total** | 16 | 8 | 27 | 51 |

### Fix patterns

| Category | DeepSpeed | Megatron-LM | Colossal-AI | Total |
| --- | ---: | ---: | ---: | ---: |
| Configure environment and launch settings | 0 | 0 | 0 | 0 |
| Manage versions and dependencies | 1 | 0 | 3 | 4 |
| Tune distributed APIs, communication, and features | 7 | 0 | 8 | 15 |
| Maintain network and hardware infrastructure | 1 | 5 | 1 | 7 |
| Optimize memory, model, and data resources | 0 | 0 | 0 | 0 |
| Revise code, logic, and serving behavior | 0 | 0 | 3 | 3 |
| **Total** | 9 | 5 | 15 | 29 |

### Expected-frequency checks

| Dimension | Framework pair | n₁ | n₂ | K | Min E | Cells with E < 1 | Cells with E < 5 | % with E < 5 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Symptom | DeepSpeed / Megatron-LM | 16 | 8 | 5 | 0.6667 | 1 | 9 | 90.0% |
| Symptom | DeepSpeed / Colossal-AI | 16 | 27 | 5 | 0.7442 | 1 | 7 | 70.0% |
| Symptom | Megatron-LM / Colossal-AI | 8 | 27 | 5 | 0.4571 | 3 | 8 | 80.0% |
| Root cause | DeepSpeed / Megatron-LM | 15 | 8 | 4 | 0.3478 | 2 | 7 | 87.5% |
| Root cause | DeepSpeed / Colossal-AI | 15 | 24 | 4 | 1.9231 | 0 | 6 | 75.0% |
| Root cause | Megatron-LM / Colossal-AI | 8 | 24 | 4 | 0.7500 | 1 | 6 | 75.0% |
| Fix pattern | DeepSpeed / Megatron-LM | 9 | 5 | 3 | 0.3571 | 2 | 6 | 100.0% |
| Fix pattern | DeepSpeed / Colossal-AI | 9 | 15 | 4 | 0.7500 | 1 | 6 | 75.0% |
| Fix pattern | Megatron-LM / Colossal-AI | 5 | 15 | 4 | 0.7500 | 2 | 7 | 87.5% |

### Pairwise tests

| Dimension | Framework pair | Method | χ² | MC b | Raw p | BY-adjusted p | Cramér’s V |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| Symptom | DeepSpeed / Megatron-LM | MC | 2.25000 | 84600 | 0.84600154 | 1 | 0.3062 |
| Symptom | DeepSpeed / Colossal-AI | MC | 1.68136 | 86189 | 0.86189138 | 1 | 0.1977 |
| Symptom | Megatron-LM / Colossal-AI | MC | 3.20023 | 55087 | 0.55087449 | 1 | 0.3024 |
| Root cause | DeepSpeed / Megatron-LM | MC | 9.70821 | 1055 | 0.010559894 | 0.19752276 | 0.6497 |
| Root cause | DeepSpeed / Colossal-AI | MC | 4.50828 | 23215 | 0.23215768 | 1 | 0.3400 |
| Root cause | Megatron-LM / Colossal-AI | MC | 7.57672 | 4853 | 0.048539515 | 0.75660944 | 0.4866 |
| Fix pattern | DeepSpeed / Megatron-LM | MC | 10.37037 | 321 | 0.0032199678 | 0.066921643 | 0.8607 |
| Fix pattern | DeepSpeed / Colossal-AI | MC | 2.73778 | 47272 | 0.47272527 | 1 | 0.3377 |
| Fix pattern | Megatron-LM / Colossal-AI | MC | 15.55556 | 73 | 0.0007399926 | **0.017301946** | 0.8819 |

## Stage 4. Training & Evaluation

### Symptoms

| Category | DeepSpeed | Megatron-LM | Colossal-AI | Total |
| --- | ---: | ---: | ---: | ---: |
| 4.1 Unexpected Performance | 54 | 8 | 31 | 93 |
| 4.2 Memory & Offload Issue | 68 | 0 | 15 | 83 |
| 4.3 Runtime Error | 19 | 1 | 27 | 47 |
| 4.4 Training Execution Error | 17 | 2 | 27 | 46 |
| 4.5 Component & Functionality Failure | 19 | 0 | 9 | 28 |
| 4.6 Parameter/Tensor Mismatch | 12 | 2 | 12 | 26 |
| 4.7 Communication Error | 9 | 4 | 9 | 22 |
| 4.8 Unexpected Termination | 12 | 0 | 9 | 21 |
| 4.9 Resource & Setup Issue | 14 | 1 | 2 | 17 |
| 4.10 Checkpoint & State Failure | 7 | 6 | 3 | 16 |
| 4.11 Hang & Stall | 11 | 1 | 3 | 15 |
| 4.12 Incompatibility Issue | 4 | 2 | 3 | 9 |
| **Total** | 246 | 27 | 150 | 423 |

### Root causes

| Category | DeepSpeed | Megatron-LM | Colossal-AI | Total |
| --- | ---: | ---: | ---: | ---: |
| Misconfigured system/tool settings | 65 | 7 | 36 | 108 |
| Incompatible component interaction | 54 | 2 | 24 | 80 |
| Problematic numerical stability/algorithmic implementation | 15 | 9 | 25 | 49 |
| Flawed code implementation and kernel error | 22 | 0 | 25 | 47 |
| Constrained resource and inefficient utilization | 32 | 1 | 3 | 36 |
| Misaligned data, model and training graph | 20 | 2 | 10 | 32 |
| Disrupted distributed communication (NCCL/inter-process/network) | 16 | 2 | 11 | 29 |
| Limited framework design and optimization | 0 | 0 | 8 | 8 |
| Network/System configuration incompatibility | 0 | 1 | 0 | 1 |
| Unknown | 22 | 3 | 8 | 33 |
| **Total** | 246 | 27 | 150 | 423 |

### Fix patterns

| Category | DeepSpeed | Megatron-LM | Colossal-AI | Total |
| --- | ---: | ---: | ---: | ---: |
| Configure environment and launch settings | 0 | 0 | 0 | 0 |
| Manage versions and dependencies | 45 | 3 | 19 | 67 |
| Tune distributed APIs, communication, and features | 93 | 6 | 56 | 155 |
| Maintain network and hardware infrastructure | 5 | 0 | 5 | 10 |
| Optimize memory, model, and data resources | 24 | 0 | 5 | 29 |
| Revise code, logic, and serving behavior | 12 | 2 | 38 | 52 |
| **Total** | 179 | 11 | 123 | 313 |

### Expected-frequency checks

| Dimension | Framework pair | n₁ | n₂ | K | Min E | Cells with E < 1 | Cells with E < 5 | % with E < 5 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Symptom | DeepSpeed / Megatron-LM | 246 | 27 | 12 | 0.5934 | 1 | 10 | 41.7% |
| Symptom | DeepSpeed / Colossal-AI | 246 | 150 | 12 | 2.6515 | 0 | 3 | 12.5% |
| Symptom | Megatron-LM / Colossal-AI | 27 | 150 | 12 | 0.4576 | 3 | 14 | 58.3% |
| Root cause | DeepSpeed / Megatron-LM | 224 | 24 | 8 | 0.0968 | 2 | 7 | 43.8% |
| Root cause | DeepSpeed / Colossal-AI | 224 | 142 | 8 | 3.1038 | 0 | 2 | 12.5% |
| Root cause | Megatron-LM / Colossal-AI | 24 | 142 | 9 | 0.1446 | 3 | 10 | 55.6% |
| Fix pattern | DeepSpeed / Megatron-LM | 179 | 11 | 5 | 0.2895 | 2 | 5 | 50.0% |
| Fix pattern | DeepSpeed / Colossal-AI | 179 | 123 | 5 | 4.0728 | 0 | 1 | 10.0% |
| Fix pattern | Megatron-LM / Colossal-AI | 11 | 123 | 5 | 0.4104 | 2 | 6 | 60.0% |

### Pairwise tests

| Dimension | Framework pair | Method | χ² | MC b | Raw p | BY-adjusted p | Cramér’s V |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| Symptom | DeepSpeed / Megatron-LM | MC | 41.79589 | 13 | 0.0001399986 | **0.004364455** | 0.3913 |
| Symptom | DeepSpeed / Colossal-AI | Asymptotic Pearson | 42.25585 | — | 1.462589e-05 | **0.00091192395** | 0.3267 |
| Symptom | Megatron-LM / Colossal-AI | MC | 35.55140 | 58 | 0.0005899941 | **0.01576548** | 0.4482 |
| Root cause | DeepSpeed / Megatron-LM | MC | 37.05281 | 5 | 5.99994e-05 | **0.0022445768** | 0.3865 |
| Root cause | DeepSpeed / Colossal-AI | Asymptotic Pearson | 42.61186 | — | 3.9635538e-07 | **3.7069125e-05** | 0.3412 |
| Root cause | Megatron-LM / Colossal-AI | MC | 16.95470 | 3488 | 0.034889651 | 0.59328247 | 0.3196 |
| Fix pattern | DeepSpeed / Megatron-LM | MC | 3.66699 | 40093 | 0.40093599 | 1 | 0.1389 |
| Fix pattern | DeepSpeed / Colossal-AI | Asymptotic Pearson | 36.59281 | — | 2.1849826e-07 | **3.7069125e-05** | 0.3481 |
| Fix pattern | Megatron-LM / Colossal-AI | MC | 2.47842 | 58652 | 0.58652413 | 1 | 0.1360 |

## Stage 5. Inference

### Symptoms

| Category | DeepSpeed | Megatron-LM | Colossal-AI | Total |
| --- | ---: | ---: | ---: | ---: |
| 5.1 Execution Failure | 26 | 1 | 5 | 32 |
| 5.2 Memory Issue | 13 | 0 | 0 | 13 |
| 5.3 Inference Output Inconsistency | 8 | 0 | 2 | 10 |
| 5.4 Performance Anomaly | 8 | 0 | 0 | 8 |
| 5.5 Model Loading Issue | 4 | 0 | 1 | 5 |
| 5.6 Compilation Failure | 5 | 0 | 0 | 5 |
| 5.7 Device & Hardware Compatibility | 4 | 0 | 0 | 4 |
| 5.8 Tensor/Parameter Mismatch | 3 | 0 | 0 | 3 |
| 5.9 Functional Correctness Issue | 2 | 0 | 1 | 3 |
| 5.10 Deployment Issue | 2 | 0 | 0 | 2 |
| 5.11 Import Error | 0 | 0 | 1 | 1 |
| **Total** | 75 | 1 | 10 | 86 |

### Root causes

| Category | DeepSpeed | Megatron-LM | Colossal-AI | Total |
| --- | ---: | ---: | ---: | ---: |
| Misconfigured resource and distributed setting | 18 | 0 | 1 | 19 |
| Faulty inference logic and framework limitation | 12 | 0 | 4 | 16 |
| Mismatched dependency/hardware | 13 | 0 | 2 | 15 |
| Misused framework API/interface | 12 | 1 | 1 | 14 |
| Inherent framework/model incompatibility | 10 | 0 | 1 | 11 |
| Flawed model loading and parallel optimization | 5 | 0 | 1 | 6 |
| Unknown | 5 | 0 | 0 | 5 |
| **Total** | 75 | 1 | 10 | 86 |

### Fix patterns

| Category | DeepSpeed | Megatron-LM | Colossal-AI | Total |
| --- | ---: | ---: | ---: | ---: |
| Configure environment and launch settings | 3 | 0 | 0 | 3 |
| Manage versions and dependencies | 10 | 0 | 1 | 11 |
| Tune distributed APIs, communication, and features | 9 | 0 | 1 | 10 |
| Maintain network and hardware infrastructure | 0 | 0 | 0 | 0 |
| Optimize memory, model, and data resources | 5 | 0 | 0 | 5 |
| Revise code, logic, and serving behavior | 5 | 0 | 2 | 7 |
| **Total** | 32 | 0 | 4 | 36 |

### Expected-frequency checks

| Dimension | Framework pair | n₁ | n₂ | K | Min E | Cells with E < 1 | Cells with E < 5 | % with E < 5 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Symptom | DeepSpeed / Megatron-LM | 75 | 1 | 10 | 0.0263 | 10 | 16 | 80.0% |
| Symptom | DeepSpeed / Colossal-AI | 75 | 10 | 11 | 0.1176 | 9 | 18 | 81.8% |
| Symptom | Megatron-LM / Colossal-AI | 1 | 10 | 5 | 0.0909 | 8 | 9 | 90.0% |
| Root cause | DeepSpeed / Megatron-LM | 70 | 1 | 6 | 0.0704 | 6 | 7 | 58.3% |
| Root cause | DeepSpeed / Colossal-AI | 70 | 10 | 6 | 0.7500 | 1 | 6 | 50.0% |
| Root cause | Megatron-LM / Colossal-AI | 1 | 10 | 6 | 0.0909 | 9 | 12 | 100.0% |
| Fix pattern | DeepSpeed / Megatron-LM | 32 | 0 | 5 | NA | NA | NA | NA |
| Fix pattern | DeepSpeed / Colossal-AI | 32 | 4 | 5 | 0.3333 | 3 | 7 | 70.0% |
| Fix pattern | Megatron-LM / Colossal-AI | 0 | 4 | 3 | NA | NA | NA | NA |

### Pairwise tests

| Dimension | Framework pair | Method | χ² | MC b | Raw p | BY-adjusted p | Cramér’s V |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| Symptom | DeepSpeed / Megatron-LM | MC | 1.83901 | 100000 | 1 | 1 | 0.1556 |
| Symptom | DeepSpeed / Colossal-AI | MC | 15.05993 | 14863 | 0.14863851 | 1 | 0.4209 |
| Symptom | Megatron-LM / Colossal-AI | MC | 0.91667 | 100000 | 1 | 1 | 0.2887 |
| Root cause | DeepSpeed / Megatron-LM | MC | 4.52527 | 74925 | 0.74925251 | 1 | 0.2525 |
| Root cause | DeepSpeed / Colossal-AI | MC | 3.69186 | 62908 | 0.62908371 | 1 | 0.2148 |
| Root cause | Megatron-LM / Colossal-AI | MC | 4.95000 | 63513 | 0.63513365 | 1 | 0.6708 |
| Fix pattern | DeepSpeed / Megatron-LM | NA | NA | NA | NA | NA | NA |
| Fix pattern | DeepSpeed / Colossal-AI | MC | 3.21867 | 59293 | 0.59293407 | 1 | 0.2990 |
| Fix pattern | Megatron-LM / Colossal-AI | NA | NA | NA | NA | NA | NA |
