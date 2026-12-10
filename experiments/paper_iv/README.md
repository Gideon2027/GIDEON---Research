# Paper IV: supplemental exact subset-DP check

Run from the repository root with Node.js (no dependencies):

```sh
node experiments/paper_iv/check_subset_dp.js
```

The script implements the single-window peak recurrence in Paper IV, Theorem 6, and compares it with exhaustive enumeration of legal job orders. It uses deterministic synthetic integer weights, two or three resource coordinates, precedence DAGs, independently generated retention arcs (including cycles), legal prefix windows, and fixed secondary capacity limits. It includes empty windows and infeasible instances. The sample is not a statistical population estimate.

Observed results: 500 cases, 339 feasible and 161 infeasible, 478 partial windows, 217 cases with at least one retention two-cycle, zero discrepancies.

This is a newly authored supplemental reference experiment, not the original frozen C++20/Python implementation, ONNX or CP-SAT comparison, rational-weight validation, or a complete test of the bottleneck factorization and complexity guarantees. See [results.json](results.json). The reported JavaScript functions were executed before commit, and the source was read back exactly.

Paper IV: https://zenodo.org/records/25040987
