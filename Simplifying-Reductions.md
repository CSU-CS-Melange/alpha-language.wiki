_This page needs more info. Please add it!_

This document describes the "Simplifying Reductions" and related transformations.
The seminal work for this is the 2006 "Simplifying Reductions" paper by Gautam and Sanjay (referred to as "GR06" and linked below).

https://dl.acm.org/doi/abs/10.1145/1111037.1111041

## Mapping to Source Code

The table below maps concepts from the GR06 paper to source code.

| Concept                             | Paper Section   | Source Code                                                                                                                                                 |
| ----------------------------------- | --------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Context Domain                      | 3.2.2           | https://github.com/CSU-CS-Melange/alpha-language/blob/main/bundles/alpha.model/src/alpha/model/AlphaInternalStateConstructor.java                           |
| Extended Thick Face Lattice (ETFL)  | 3.1.2, 4.3, 4.4 | https://github.com/CSU-CS-Melange/alpha-language/blob/main/bundles/alpha.model/src/alpha/model/util/FaceLattice.xtend                                       |
| Face (Part of the ETFL)             | 3.1.2, 4.3, 4.4 | https://github.com/CSU-CS-Melange/alpha-language/blob/main/bundles/alpha.model/src/alpha/model/util/Face.xtend                                              |
| Share Space and Reuse Space         | 5.2             | https://github.com/CSU-CS-Melange/alpha-language/blob/main/bundles/alpha.model/src/alpha/model/analysis/reduction/ShareSpaceAnalysis.xtend                  |
| Preprocessing / Normalization (1/3) | 5.1, 6.2        | https://github.com/CSU-CS-Melange/alpha-language/blob/main/bundles/alpha.model/src/alpha/model/transformation/Normalize.xtend                               |
| Preprocessing / Normalization (2/3) | 5.1, 6.2        | https://github.com/CSU-CS-Melange/alpha-language/blob/main/bundles/alpha.model/src/alpha/model/transformation/reduction/NormalizeReduction.xtend            |
| Preprocessing / Normalization (2/3) | 5.1, 6.2        | https://github.com/CSU-CS-Melange/alpha-language/blob/main/bundles/alpha.model/src/alpha/model/transformation/reduction/NormalizeReductionDeep.xtend        |
| Simplification Transformation       | 5.3, 5.4        | https://github.com/CSU-CS-Melange/alpha-language/blob/main/bundles/alpha.model/src/alpha/model/transformation/reduction/SimplifyingReductions.xtend         |
| Recursive Simplification            | 5.3.2, 7        | https://github.com/CSU-CS-Melange/alpha-language/blob/main/bundles/alpha.model/src/alpha/model/transformation/automation/OptimalSimplifyingReductions.xtend |
| Idempotence                         | 5.5.1           | https://github.com/CSU-CS-Melange/alpha-language/blob/main/bundles/alpha.model/src/alpha/model/transformation/reduction/Idempotence.xtend                   |
| Higher Order Operator               | 5.5.2           | https://github.com/CSU-CS-Melange/alpha-language/blob/main/bundles/alpha.model/src/alpha/model/transformation/reduction/HigherOrderOperator.xtend           |
| Same Operator Simplification        | 6.1.1           | https://github.com/CSU-CS-Melange/alpha-language/blob/main/bundles/alpha.model/src/alpha/model/transformation/reduction/SameOperatorSimplification.xtend    |
| Distributivity (1/2)                | 6.1.2           | https://github.com/CSU-CS-Melange/alpha-language/blob/main/bundles/alpha.model/src/alpha/model/transformation/reduction/Distributivity.xtend                |
| Distributivity (2/2)                | 6.1.2           | https://github.com/CSU-CS-Melange/alpha-language/blob/main/bundles/alpha.model/src/alpha/model/transformation/reduction/FactorOutFromReduction.xtend        |
| Reduction Decomposition             | 6.3             | https://github.com/CSU-CS-Melange/alpha-language/blob/main/bundles/alpha.model/src/alpha/model/transformation/reduction/ReductionDecomposition.xtend        |
