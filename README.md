# GIDEON Research Initiative

Official research repository of the GIDEON Research Initiative — mathematical theorems, formal proofs, computational verification, and reproducible scientific discoveries.

**Author:** Daniel L. Hartzog

## Publications

This repository is the public companion to the GIDEON research series. The archived manuscripts are referenced through their Zenodo records.

| Paper | Title | Zenodo |
|---|---|---|
| I | Minimizing Peak Resource Requirements under Precedence Constraints: Positive Ideals, Planar Graphs, and Approximation Limits | [Record 25027738](https://zenodo.org/records/25027738) |
| II | Exact Directed Pathwidth Preservation under Degree Reduction and Its Correspondence with Positive Resource Scheduling | [Record 25037309](https://zenodo.org/records/25037309) |
| III | Flow-Certified Workflow Promotion, Canonical Library Closure, and Executable Dominance Envelopes | [Record 25037817](https://zenodo.org/records/25037817) |
| IV | Linear-Time Precedence-Bottleneck Factorization, Window Skip-Peeling, Bounded-Window Dynamic Programming, and Counterexample-Guided Certified Multi-Resource Scheduling | [Record 25040987](https://zenodo.org/records/25040987) |

## Research program

The papers investigate resource requirements under precedence constraints, directed graph width, certified workflow transformations, and exact or bounded-window scheduling. They develop mathematical foundations for resource-aware computation.

The manuscripts are preprints. Publication in an archive does not imply peer review or independent certification of novelty. Theorems should be read with their stated assumptions and scope.

## Reproducibility

Available now:

- [Publication manifest](papers/manifest.json): four archived manuscript versions and public record links.
- [Paper IV v1.6 LaTeX manuscript](papers/IV/GIDEON_Paper_IV_v1_6.tex): author-authorized archived source, verified by exact text readback against the Drive source; equivalence to the public Zenodo file has not been independently established.
- [Paper IV supplemental subset-DP reference experiment](experiments/paper_iv/README.md): deterministic comparison against exhaustive enumeration on 500 synthetic cases, with zero observed disagreements.

The original frozen benchmark package and the exact published PDF files are not yet mirrored here. Public archival metadata, redistribution permissions and byte-level identity remain to be verified. The supplemental experiment is not a reproduction of the original benchmark results.

This repository does not contain the proprietary GIDEON application.

## Citation

Please cite the relevant Zenodo manuscript when referring to mathematical results. For this repository, see [CITATION.cff](CITATION.cff). A separate repository-release DOI will be added once Zenodo integration and release archival have been verified.

## Corrections and contributions

Please identify the paper, version, theorem or section, and a reproducible example or proof detail when reporting a possible error. Substantive corrections should be documented rather than silently replacing archived results.

## Licensing

No repository-wide license has been selected. Individual publications remain subject to the licenses stated in their respective archives.
