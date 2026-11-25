# Model and validation

This page summarises how the missense model was built and how well it works. The full model card
is [`docs/model.md`](https://github.com/juvenalyosa/missensexplorer/blob/main/docs/model.md), and
the comparison with other tools is
[`docs/comparison.md`](https://github.com/juvenalyosa/missensexplorer/blob/main/docs/comparison.md).
Every number here can be reproduced with the scripts in `benchmarks/`.

## The model

A logistic regression over four predictor scores:

```
z = 0.0255 + 1.161·AlphaMissense′ + 1.661·REVEL′ + 0.897·CADD′ − 0.576·popEVE′
model score = 1 / (1 + e^(−z))          ≥ 0.76 likely damaging · ≤ 0.30 likely benign
```

- **Training data:** 9,218 germline missense variants from ClinVar with ≥ 2 review stars, from
  3,263 genes, at most 8 per gene and class. All pathogenic variants (4,609), all *rare* benign
  variants (1,826), and 2,783 common benign variants to balance the classes.
- **Why enriched in rare benign variants.** They are the hard cases, and the ones that matter: most
  rare missense variants in a patient are benign, while common variants are handled by the
  frequency rule. In a plain ClinVar sample only 12% of the benign variants are rare, so a model
  trained on it learns "benign" mostly from common variants.
- **Held out:** every gene of the benchmark (1,198 genes) was excluded from training.
- **Cut-offs:** chosen by 5-fold cross-validation split by gene, on the training genes only.
- **Why these four predictors:** adding EVE, SIFT and PolyPhen-2 did not improve the
  cross-validated AUC, and their overlapping coefficients took the "wrong" sign, which would make
  the explanations misleading. Other inputs were tested one at a time against a rule fixed in
  advance, and none qualified: gene constraint (LOEUF, missense o/e), PrimateAI, phyloP, ESM1b,
  AlphaFold pLDDT, UniProt functional sites, Grantham, BLOSUM62 and SpliceAI
  (`benchmarks/feature_tests.py`).

## Accuracy on genes the model never saw

1,972 expert-reviewed ClinVar missense variants from 1,181 genes:

| | All variants | Rare variants (gnomAD < 0.1%) |
|---|---|---|
| AUC | **0.985** | **0.974** |
| Pathogenic called *damaging* | 91.4% | 91.6% |
| Benign called *benign* | 88.4% | 79.4% |
| Pathogenic called *benign* | 2.4% | 2.3% |
| Benign called *damaging* | 3.2% | 6.0% |
| Decisive calls that are right | 97.0% | 96.8% |

92.7% of the variants get a decisive call (damaging or benign); the rest are *uncertain*.

## Compared with other predictors

The same held-out variants, scored by 31 other tools (from dbNSFP):

| AUC | All | Rare (< 0.1%) | New since 2023 |
|---|---|---|---|
| MetaRNN (uses allele frequency) | 0.996 | 0.983 | 0.983 |
| ClinPred (uses allele frequency) | 0.993 | 0.973 | 0.971 |
| BayesDel with AF (uses allele frequency) | 0.992 | 0.972 | 0.969 |
| MutationTaster2021 | 0.992 | 0.974 | 0.972 |
| **MissensExplorer 2.3** | **0.985** | **0.974** | **0.971** |
| REVEL | 0.982 | 0.972 | 0.966 |
| AlphaMissense | 0.964 | 0.953 | 0.957 |
| CADD | 0.923 | 0.885 | 0.890 |

- **Best of the tools that leave out allele frequency**, which is what ClinGen asks of a PP3/BP4
  score so that frequency is not counted twice.
- The tools ahead of it use allele frequency as an input. MissensExplorer's **score with
  frequency** reaches the same AUC as MetaRNN: 0.996 on all variants, 0.983 on rare ones.

## Checked on laboratory data

Deep mutational scanning measures in the laboratory how each substitution affects a protein. On
13,408 such variants from 61 human proteins ([ProteinGym](https://proteingym.org)), with no ClinVar
labels involved:

| Spearman correlation with the measured loss of function | |
|---|---|
| **MissensExplorer 2.3** | **0.469** |
| popEVE | 0.460 |
| AlphaMissense | 0.458 |
| MetaRNN | 0.438 |
| REVEL | 0.425 |
| CADD | 0.344 |

The tools that rely on allele frequency (MetaRNN, ClinPred) fall behind here, while MissensExplorer
stays first.

## ACMG PP3/BP4 calibration

The PP3/BP4 thresholds of the model score were set with ClinGen's method (Pejaver et al., 2022), on
the same ClinVar data that set REVEL's published thresholds. A port of the authors' code reproduces
REVEL's thresholds to within 0.002. On ClinVar's 2020 test set every evidence band reaches the
likelihood ratio its strength requires.

At the same strength of evidence, the model gives **PP3_Strong to 46%** of the pathogenic variants
(REVEL: 28%) and **BP4 to 76%** of the benign ones (REVEL: 66%). The thresholds are in
[Understanding the results](Understanding-the-Results#pp3--bp4-computational-prediction).

The automated PS1/PM5 and PM2 criteria were also checked on the held-out benchmark. Each clears
the likelihood ratio its strength needs, so their strengths are kept at the published ones.

## Limitations

- **ClinVar labels on both sides.** The model is trained and tested on ClinVar, and some predictors
  (REVEL, AlphaMissense's thresholds) were themselves built with disease-variant databases. The
  absolute figures are therefore optimistic; the comparison between methods is the robust part.
  The laboratory check does not depend on ClinVar.
- **Well-studied genes** are over-represented among reviewed ClinVar variants.
- **Germline missense variants only.** The model is not trained for somatic or cancer variants.
  For tumour variants, see [Somatic oncogenicity](Somatic-Oncogenicity): the EGFR and TP53
  validations show where the model helps (tumour suppressors) and where it does not (activating
  oncogenes).
  Other consequences keep their own rules (loss of function, SpliceAI, CADD for in-frame changes).
- **Not a probability.** The score ranks variants; it is not the chance that a variant causes
  disease in a given patient.
- **A predictor update needs a retrain.** If Ensembl changes a predictor's version, the model must
  be retrained and the benchmark rerun. Each run records the model version and its training date.

## Reproducing the numbers

```bash
pip install -e ".[benchmark]"
python benchmarks/train_model.py            # retrain the model (benchmark genes held out)
python benchmarks/clinvar_benchmark.py      # held-out ClinVar benchmark
python benchmarks/compare_tools.py          # the same benchmark, 31 other predictors
python benchmarks/validate_proteingym.py    # deep mutational scanning data
python benchmarks/calibrate_acmg.py         # PP3/BP4 thresholds (ClinGen method)
python benchmarks/acmg_criteria.py          # how informative PS1, PM5 and PM2 are
python benchmarks/train_frequency_score.py  # the score with frequency
```

The scripts fetch data from the public services and cache it, so a first run takes hours.
