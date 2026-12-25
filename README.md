# Two maxima below the Fibonacci reflection interval

Atsuo Sadahiro · ORCID 0009-0007-0245-0426 · 25 December 2026

This verification archive accompanies the manuscript. The source main.tex matches the separate manuscript archive. Run pdflatex -no-shell-escape main.tex twice to build the article. No external images or bibliography files are needed.

## Reproducing the checks

Use a Linux environment with Bash, GNU coreutils, cmp, GNU sed, GNU g++ with C++17 and __int128 support, Python 3.10+ and SymPy. Keep Python and C++ assertions enabled. The checks use local files and require an executable temporary directory. The development environment used Python 3.12.16, SymPy 1.14.0 and g++ 14.2.0.

Run `bash verify.sh` from this directory. It verifies SHA256SUMS, calls replay.sh to reproduce the main search and local calculations, compares the saved sensitivity results with the main results, and checks all 46 integer thresholds by quadratic-root comparisons. The message U218 PASS refers to the core routine. Wait for UNIT-P6 verification PASS. To recompute the sensitivity search as well, run `bash verify.sh full`. That mode takes longer and compares the new output byte for byte against audit/relaxed.log.

## Interpreting the results

- The guide after Section 16 maps the numbered directories under checks to proof steps. The identifiers track computations, not theorem numbers.
- checks/finite/base.csv contains the order-eight base. checks/finite/audit.log records the four predecessor searches. The 39,282 terminal matrices produce twelve passing matrices and two distinct sets across the four orders.
- QSPACE-UNIT-U217-Checks.csv records local tests. QSPACE-UNIT-U218-Checks.csv combines model values through order 80 with search counts only at orders 10 through 13.
- QSPACE-UNIT-U219-Checks.csv compares counts and reconstructed sets under relaxed pruning. The two implementations share code. The comparison does not assert equality of individual matrices.
- QSPACE-UNIT-U220-Checks.csv compares integer cutoffs with exact ceilings. A zero in the slack column denotes equality.
- audit/source-digests.txt identifies the TeX sources of the four cited companion manuscripts. These earlier archives are not needed to run the checks.

ChatGPT generated most of the arguments, prose and verification code under the author's direction. These computations are internal checks. They do not establish that the analytic reductions cover every case.

## Publication

[Hexagon 2612.07535v1](https://hexagonmath.org/2612.07535v1) · Verification package v1.0.0

© 2026 Atsuo Sadahiro. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit the author, link the license and indicate changes.
