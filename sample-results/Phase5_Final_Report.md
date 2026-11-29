# Phase 5 — Final Statistical Analysis and Reporting

## Study scope

Three-class inference of matched-support transversal logical Pauli gates
X_L, Y_L, and Z_L from 60 binary detector features.

Two independent BernoulliNB classifiers were evaluated:
one for Z-basis records and one for X-basis records.

## Consolidated results

| Basis | Accuracy | Macro-F1 | Macro-AUC | Repeated Accuracy | Repeated AUC | p(Accuracy) | Holm-adjusted p (Accuracy) | p(AUC) | Holm-adjusted p (AUC) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Z-basis | 0.3375 | 0.3139 | 0.4983 | 0.3311 | 0.4959 | 0.3846 | 1.0000 | 0.5694 | 1.0000 |
| X-basis | 0.3242 | 0.3035 | 0.5037 | 0.3376 | 0.5057 | 0.7732 | 1.0000 | 0.3576 | 1.0000 |

## Interpretation

Across both measurement bases, BernoulliNB did not show a clear
predictive advantage over the balanced chance accuracy of 1/3
or the multiclass chance ROC-AUC of 0.5.

The result remained close to chance across 30 repeated stratified
holdout splits. The one-sided label permutation tests did not show
above-null performance.

These findings provide no evidence that BernoulliNB can infer
the logical Pauli identity from detector records under the
tested matched-support setup and noise model.

## Limitations

1. The result does not prove exact equality of the three
   class-conditional detector-record distributions.
2. It does not establish that every possible classifier would fail.
3. Assignment errors were disabled in the tested noise setup.
4. Repeated holdout splits overlap and are descriptive stability checks,
   not independent experiments.
5. No explicit sampling seed was recorded; the exact sampled data
   matrices are preserved separately in the NPZ archive.

## Statistical reference levels

- Balanced three-class chance accuracy: 0.3333
- Multiclass chance ROC-AUC: 0.5000
- Macro-F1: no universal fixed chance threshold

## Multiple-testing note

The four permutation p-values are reported both unadjusted
and with Holm correction across the four tested endpoints.

No result provides evidence of above-null classification performance.