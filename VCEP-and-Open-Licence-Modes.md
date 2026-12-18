# Executable ClinGen VCEP & Commercial-Safe Open-Licence Modes

MissensExplorer 2.6 introduces two workflow modes that directly address the two biggest barriers to using open-source variant interpreters in clinical and hospital pipelines: **gene-specific ClinGen VCEP concordance** and **commercial licensing compliance**.

---

## 1. Executable ClinGen VCEP mode (`--apply-vcep`)

### Why it is needed
ClinGen Variant Curation Expert Panels (VCEPs) customise ACMG/AMP rules for their genes — most panels cap PP3 at Supporting or Moderate, several prohibit PP3/BP4 for missense variants altogether (*PALB2*, *APC*, *VHL*, *CDH1*, *DDC*, SCID and brain-malformation panels), and many define disease-specific PM2 and BA1 frequency thresholds. Using generic genome-wide calibrated PP3/BP4 strengths on these genes causes frequent over-classification of VUS.

### What `--apply-vcep` does
- Executes the encoded **PP3/BP4, PM2 and non-FAF BA1 rules** of the **10 largest ClinGen VCEPs** (35 genes, 55% of ClinGen Evidence Repository classifications).
- Enforces **CSpec missense exclusions and maximum PP3/BP4 strength caps** across all **138 covered genes** (127 released specifications).
- Honours VCEP **BA1 exclusion lists** (*RYR1*, *NEB*, *ACTA1*) and ClinGen's BA1 exception list.

### Validated impact on all 6,310 ClinGen eRepo classifications (48 panels)

| Metric | Generic v2.5 | `--apply-vcep` (v2.6) | Improvement |
|---|---|---|---|
| Exact signed-point PP3/BP4 agreement (`n = 5,656`) | 23.6% | **78.3%** | **+54.7 pp** |
| Linear-weighted Cohen's $\kappa$ | 0.314 | **0.760** | **+0.446** |
| Exact strength where panel met PP3 (`n = 3,098`) | 16.9% | **81.7%** | **+64.8 pp** |
| PP3 positive / negative agreement | 89.6% / 78.0% | **93.0% / 89.4%** | +3.4 / +11.4 pp |
| BP4 positive / negative agreement | 76.7% / 81.2% | **88.6% / 90.1%** | +11.9 / +8.9 pp |
| PM2 positive agreement | 48.3% | **71.7%** | +23.4 pp |
| BA1 positive / negative agreement | 21.2% / 100.0% | **32.3% / 99.4%** | +11.1 pp |
| Spurious `VUS → LP` shifts (`n = 5,925` rebuilt) | 425 | **65** | **−85%** |
| Spurious `VUS → LB` shifts (`n = 5,925` rebuilt) | 309 | **60** | **−81%** |

Enable it via `--apply-vcep` (CLI), `PredictOptions(apply_vcep=True)` (Python), or **Options → Apply ClinGen VCEP rules** (Desktop / Web).

---

## 2. Commercial-safe open-licence mode (`--open-licence`)

### Why it is needed
Several widely used predictors — **REVEL, CADD, and SpliceAI** — carry **non-commercial-only** terms from their providers. Hospital diagnostic laboratories and commercial biotech teams cannot legally rely on those scores without paid provider licences.

### What `--open-licence` does
- Omits REVEL, CADD, and SpliceAI completely from VEP queries.
- Scores missense variants using **AlphaMissense (CC BY 4.0)** and **EVE/popEVE** only.
- Assigns ACMG PP3/BP4 using ClinGen's published AlphaMissense calibration (Bergquist et al., 2025) and withholds BP4 with an explicit note to assess splicing separately.
- Auto-locks the PP3/BP4 source selector to `AlphaMissense` in both the Desktop and Web UIs.

### Validated accuracy across independent benchmarks

| Benchmark | Full model (academic) | `--open-licence` (CC BY 4.0) | REVEL (non-commercial) |
|---|---|---|---|
| Held-out ClinVar AUC (all, `n = 1,972`) | 0.985 | **0.964** (specificity 88.2%) | 0.981 |
| Held-out ClinVar AUC (rare < 0.1%, `n = 1,163`) | 0.974 | **0.953** (specificity 84.9%) | 0.970 |
| ClinGen eRepo AUC (P/LP vs. B/LB) | 0.961 | **0.934** | 0.953 |
| ProteinGym v1.3 DMS Spearman (61 proteins, 27,012 variants) | 0.462 | **0.453** | 0.419 |

Reproduce every number offline with `python benchmarks/validate_v26_modes.py` (results in `benchmarks/results/v26_modes_validation.md`).
