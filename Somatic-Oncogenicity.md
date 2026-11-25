# Somatic oncogenicity

MissensExplorer's main prediction asks one question: **does this change damage the protein?** That
is the right question for inherited (germline) disease. In a tumour the question is different:
**does this variant drive the cancer?**

A damaging call does not answer it. A mutation that *switches on* an oncogene, such as EGFR L858R,
and one that *breaks* it both look "damaging". Only the first drives a tumour. The
[EGFR validation](Model-and-Validation) showed this: no predictor ranks EGFR activation better than
chance.

For tumour variants, MissensExplorer can therefore add **oncogenicity points** following the
ClinGen/CGC/VICC standard (Horak et al., *Genet Med* 2022), computed from open data. It also shows
the **clinical evidence** curated in CIViC.

The points are off by default. Turn them on:

| Interface | How |
|---|---|
| Desktop app | Options → **Somatic oncogenicity (tumours)** |
| Web app | sidebar → **Somatic oncogenicity (tumours)** |
| Command line | `missensexplorer "TP53 R175H" "EGFR L858R" --somatic` |
| Python | `predict(text=..., options=PredictOptions(oncogenicity=True))` |

![The somatic switch in the desktop app's options](images/gui-options-somatic.png)

## How the points work

Each criterion of the standard adds points: very strong 8, strong 4, moderate 2, supporting 1.
Benign criteria subtract. The total gives the class:

| Points | 10 or more | 6 to 9 | 0 to 5 | −1 to −6 | −7 or fewer |
|---|---|---|---|---|---|
| Class | **Oncogenic** | **Likely oncogenic** | **VUS** | **Likely benign** | **Benign** |

These are the criteria MissensExplorer computes, and where each one's data come from:

| Criterion | Points | What it means | Source |
|---|---|---|---|
| OVS1 | +8 | null variant (stop, frameshift, splice site) in a loss-of-function gene, unless the transcript escapes decay | IntOGen gene roles |
| OS1 | +4 | the same amino-acid change, by another DNA change, is *Oncogenic* in ClinVar (+2 if only *Likely oncogenic*) | ClinVar |
| OS2 | +4 | functional studies show an oncogenic effect | CIViC (curated, rated ≥ 3 of 5) |
| OS3 / OM3 / OP3 | +4 / +2 / +1 | a tumour hotspot: tumours with a variant at this residue, and with this exact change | cancerhotspots.org |
| OM2 | +2 | in-frame deletion or insertion in a known cancer gene | IntOGen |
| OM4 | +2 | another missense change at the residue is *Oncogenic* in ClinVar, and this one is at least as different | ClinVar |
| OP1 / SBP1 | +1 / −1 | the MissensExplorer model calls it damaging / benign (only in genes that are not activating, see below) | the model |
| OP4 | +1 | absent from gnomAD, or below a frequency of 1 in 100,000 | gnomAD |
| SBS1 / SBVS1 | −4 / −8 | more than 1% / 5% in a gnomAD population | gnomAD |
| SBS2 | −4 | functional studies show no effect | CIViC |

**What the app does not do:**
- It does not search the literature for functional studies outside CIViC.
- It does not judge whether the residue sits in a critical functional domain (OM1).
- It never counts **the variant's own ClinVar classification** as evidence for itself. That
  classification is shown apart, so you see both.

### Why the model only counts in some genes

The model measures damage to the protein. That has opposite meanings by gene:
- **In a tumour suppressor** (TP53, PTEN, BRCA1), breaking the protein *is* what drives cancer, so
  the model's call counts (OP1/SBP1).
- **In an activating oncogene** (EGFR, KRAS, BRAF), a damaging call marks broken proteins as much as
  switched-on ones. In EGFR it pointed the wrong way: with it, the points ranked transformation of
  Ba/F3 cells at 0.42; without it, at 0.56.

The gene's role comes from IntOGen, an open (CC0) compendium of cancer driver genes.

## In the app

![Oncogenicity column in the results table](images/somatic-table.png)

The **Oncogenicity** column gives the class and the points. Hover over a cell to see the criteria.
The details pane has a **Somatic oncogenicity** section, with the class and the criteria. It also
gives ClinVar's classification of this very variant, CIViC's clinical evidence, and the reason for
every criterion:

![TP53 R175H: Oncogenic, 10 points](images/somatic-tp53-r175h.png)

**TP53 R175H: Oncogenic (10 points).**
- **OS3:** the hotspot. 416 tumours have a variant at residue 175, 386 of them R175H.
- **OS2:** CIViC's curated study showing that R175H blocks normal p53 (dominant negative; PMID
  10519380).
- **OP1:** the model calls it damaging, and TP53 is a tumour suppressor.
- **OP4:** very rare in gnomAD.

![EGFR L858R: VUS on the points, clinical evidence level A](images/somatic-egfr-l858r.png)

**EGFR L858R: VUS (5 points), but clinical evidence level A.**
- **What it gets:** the hotspot (OS3) and absence from gnomAD (OP4).
- **What it lacks:** CIViC holds no functional study of L858R, so OS2 cannot apply, and the model
  does not count in an activating gene.
- **What it does have:** 36 CIViC clinical items. The best is level A, sensitivity to erlotinib in
  lung cancer.

ClinVar classifies L858R as *Oncogenic*, shown on its own line. That is the expected result: the
standard needs functional studies to call a variant *Oncogenic*, and a program can only take them
from curated sources.

### Clinical evidence (CIViC)

`clinical_evidence` summarises CIViC's predictive (drug response), diagnostic and prognostic
evidence for the protein change. It gives the best level:

| Level | Meaning |
|---|---|
| A | validated association or in clinical guidelines |
| B | clinical trial or other clinical evidence |
| C | case studies |
| D | preclinical (cell lines, animal models) |
| E | inferential |

It also names the drug, the tumour type and the CIViC evidence ID. This is the other axis of somatic
interpretation (AMP/ASCO/CAP: what the variant means for treatment). It **never adds oncogenicity
points.**

## Validation

The points were ranked against laboratory assays of two genes with opposite roles. The CIViC
studies that cite the assays themselves were left out:

| Gene (role) | Assay | Model alone | Oncogenicity points |
|---|---|---|---|
| EGFR (oncogene) | transformation of 3T3 cells | 0.54 | **0.73** |
| EGFR | transformation of Ba/F3 cells | 0.22 | **0.56** |
| TP53 (tumour suppressor) | yeast transactivation (Kato 2003) | 0.93 | **0.93** |
| TP53 | loss of function in human cells (Giacomelli 2018) | 0.84 | **0.84** |

- **In the oncogene** the points rank far better than the model, because tumour hotspots carry the
  signal.
- **In the tumour suppressor** they rank as well as the model, which is already good.
- **The classes are cautious:**
  - No TP53 variant that works normally in the assay is called oncogenic.
  - Most variants stay *VUS* unless CIViC holds a functional study of them.
  - A *VUS* here means "not enough automatic evidence", not "probably harmless".

Full numbers: [`benchmarks/results/oncogenicity_validation.md`](https://github.com/juvenalyosa/missensexplorer/blob/main/benchmarks/results/oncogenicity_validation.md).

## Data sources and licences

| Source | What | Licence |
|---|---|---|
| [cancerhotspots.org](https://www.cancerhotspots.org) (Chang et al., *Cancer Discov* 2018) | tumour hotspots from about 25,000 tumours | no data licence stated; downloaded when used and cited |
| [IntOGen](https://www.intogen.org) (Martínez-Jiménez et al., *Nat Rev Cancer* 2020) | cancer driver genes and their role | CC0 |
| [CIViC](https://civicdb.org) (Griffith et al., *Nat Genet* 2017) | functional and clinical evidence, curated from the literature | CC0 |
| ClinVar | oncogenicity classifications of other variants at the residue | public domain |

**OncoKB is not used.** Its terms do not allow use in clinical or commercial settings without a
licence.

The hotspot and IntOGen data are cached for 90 days, CIViC and ClinVar for a week.

## Limits

- **Coverage.** CIViC holds few functional studies: 341 in 63 genes. Most variants cannot get OS2
  automatically.
- **Hotspot data.** Hotspots cover common tumour types best, and haematological, rare and paediatric
  cancers less well.
- **Insertions.** Insertions typed as protein changes, such as most EGFR exon 20 insertions, cannot
  be traced to one DNA change. Give the c. change.
- **Not a clinical classification.** The points rank variants and document the evidence. A
  specialist still has to review the literature and the tumour context.
