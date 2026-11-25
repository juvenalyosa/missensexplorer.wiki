# Understanding the results

Each result is one variant on one transcript. It has:

- a **prediction** (a label such as *Likely damaging*);
- an **effect score** from 0 to 1;
- an **explanation**: why the call was made;
- the evidence behind it: predictor scores, physico-chemistry, protein context, ClinVar, gnomAD
  and ACMG computational criteria.

> Worked examples of every kind of result, with real variants, are in
> [Kinds of variants](Examples-Variant-Types).

> **Research use only.** A prediction is computational evidence. It is not a diagnosis, and it does
> not replace review by a specialist.

## How a variant is called

The variant's consequence decides which rule applies:

```mermaid
flowchart TD
    A[Consequence from Ensembl VEP] --> B{Truncating?<br/>stop gained, frameshift,<br/>canonical splice, start lost}
    B -- yes --> LOF[Loss of function]
    B -- no --> C{Missense?}
    C -- yes --> M[Missense model<br/>AlphaMissense · REVEL · CADD · popEVE]
    C -- no --> D{In-frame indel<br/>or stop lost?}
    D -- yes --> I[CADD ≥ 25.3 → likely damaging<br/>otherwise protein-altering]
    D -- no --> S[SpliceAI<br/>≥ 0.5 likely splice-altering<br/>≥ 0.2 possible splice effect]
    M --> F{gnomAD grpmax ≥ 5%?}
    I --> F
    F -- yes, and not a BA1 exception --> B2[Likely benign<br/>common in population]
    F -- no --> OUT[Prediction]
```

### Prediction labels

| Label | Class (filter and colour) | When |
|---|---|---|
| **Loss of function** (truncating / canonical splice site / start codon lost) | ▲ Damaging | stop-gained, frameshift, splice donor/acceptor, start-lost |
| **Likely damaging** | ▲ Damaging | missense with model score ≥ 0.76 |
| **Uncertain (intermediate scores)** | ◆ Uncertain | model score between 0.30 and 0.76, predictors agree |
| **Uncertain (conflicting predictors)** | ◆ Uncertain | model score between 0.30 and 0.76, predictors disagree |
| **Likely benign** | ● Benign / silent | missense with model score ≤ 0.30 |
| **Likely benign (common in population)** | ● Benign / silent | the frequency rule (see below) |
| **Protein-altering in-frame (likely damaging)** | ▲ Damaging | in-frame insertion/deletion or stop-lost with CADD ≥ 25.3 |
| **Protein-altering in-frame** | ◆ Uncertain | the same with a lower CADD score, or no score |
| **Likely splice-altering** | ▲ Damaging | SpliceAI ≥ 0.5 (synonymous, splice-region, intronic…) |
| **Possible splice effect** | ◆ Uncertain | SpliceAI 0.2–0.5 |
| **Silent (no amino-acid change)** | ● Benign / silent | synonymous, without a splice signal |
| **Splice region (no strong splice signal)** | ◆ Uncertain | near a splice site, SpliceAI < 0.2 |
| **… (limited evidence: SIFT/PolyPhen only)** | as the label | neither AlphaMissense nor REVEL has a score (see below) |
| **Not assessed** | Not assessed | non-coding variants, or no scores at all |

### Effect score

`effect_score` is a number from 0 (benign) to 1 (damaging) that lets you sort and compare results.

| Variant | Effect score |
|---|---|
| missense | the **model score** |
| truncating | 1.0 |
| splice-altering | the SpliceAI score |
| in-frame with CADD ≥ 25.3 | 0.75 |
| in-frame, other | 0.25 (0.5 without a CADD score) |
| silent | 0.0 |

## The missense model

For a missense variant, a logistic regression combines four predictor scores into a **model
score**:

```
z = 0.0255 + 1.161·AlphaMissense′ + 1.661·REVEL′ + 0.897·CADD′ − 0.576·popEVE′
model score = 1 / (1 + e^(−z))
```

Each `′` is the score standardised with the training data's mean and spread. A missing score is
replaced by the training median, so it pushes neither way. popEVE has a negative weight because a
more negative popEVE means more deleterious.

| Model score | Label |
|---|---|
| ≥ 0.76 | Likely damaging |
| 0.30 – 0.76 | Uncertain |
| ≤ 0.30 | Likely benign |

The model was trained on 9,218 expert-reviewed ClinVar variants, enriched in rare benign variants
(the hard cases), with every gene of the benchmark held out. [Model and validation](Model-and-Validation)
has the details and the accuracy.

**Read the score as a ranking, not a probability.** 0.99 means "looks like the pathogenic
variants the model learned from". It is not a 99% chance of disease, which also depends on the
gene, the disease and how the variant was found.

### Why: the contributions

Each predictor's term in `z` is its **contribution**, in log-odds. The contributions add up, so
you can see what decided the call. The prediction basis says, for example:

```
model score 0.99 (REVEL +2.3, AlphaMissense +1.5, CADD +0.7); 4 damaging / 0 benign predictors
```

The desktop app draws them as the *Why* chart: bars to the right push towards damaging, bars to
the left towards benign. When the predictors disagree, the chart shows which ones pulled each
way.

### When the model cannot be used

The model needs AlphaMissense or REVEL. Without both (for example with local VEP without plugins),
a weighted vote of CADD and EVE decides; SIFT and PolyPhen-2 vote only when nothing better
exists. The label then ends in *(limited evidence: SIFT/PolyPhen only)* or *(single predictor)*.
Treat such calls with caution.

## The frequency rule (BA1)

A variant that is common in the population is very unlikely to cause a rare disease. So a damaging
or uncertain call becomes **Likely benign (common in population)** when the variant reaches **5%**
in a gnomAD genetic ancestry group (ACMG criterion BA1). The protein-level call is kept in
`prediction_basis`.

- **grpmax** is the highest frequency among gnomAD's African/African American, Admixed American,
  East Asian, non-Finnish European and South Asian groups. Bottlenecked groups (Finnish, Ashkenazi
  Jewish…) are left out, as in gnomAD.
- **Exceptions.** The nine variants on ClinGen's BA1 exception list (Ghosh et al., 2018), such as
  HFE C282Y and H63D, GJB2 V37I and BTD D444H, are common but pathogenic. They are never called
  benign for being common.
- **Changing the cut-off.** Desktop app: *Options → Frequency*. Command line: `--common-af 0.01`
  (1%, BS1) or `--common-af 0` (off). A 1% cut-off removes more benign variants but also mislabels
  pathogenic variants of recessive and founder conditions; that is why the default is 5%.

`population_frequency` describes the frequency in words:

| Text | Meaning |
|---|---|
| `common: BA1 (grpmax 6.2%)` | ≥ 5%: stand-alone evidence for benign |
| `frequent: BS1 candidate (grpmax 1.4%)` | ≥ 1%: strong evidence for benign *if* that is too common for the disease |
| `frequent, but on the ClinGen BA1 exception list` | common but known pathogenic |
| `rare (grpmax 0.002%)` | present but below 1% |
| `absent from gnomAD v4` | gnomAD confirms it does not have the variant |
| `no gnomAD frequency in Ensembl's data (not checked in gnomAD)` | the direct gnomAD check was turned off |

Ensembl gives no gnomAD frequency to many rare variants (above all singletons), so MissensExplorer
asks gnomAD directly about those. `--no-gnomad-check` skips this step, which is faster but leaves
their frequency unknown and PM2 unassessed.

## Score with frequency

`score_with_frequency` (desktop app: column *With frequency*) combines the model score with the
gnomAD frequency. It is meant for **ranking the variants of one sample**: it brings rare variants
with high model scores to the top.

```
z = −6.937 + 0.855·logit(model score) − 1.822·log10(gnomAD grpmax + 10⁻⁶)
```

- On the held-out benchmark it reaches the AUC of MetaRNN, the best tool in the comparison
  (0.996 on all variants, 0.983 on rare ones).
- It is **not a probability and not a call**. A variant absent from gnomAD scores high even with a
  modest model score (0.98 at model score 0.5). Do not compare it with the 0.76 / 0.30 cut-offs.
- It is **not ACMG evidence**: frequency already counts through BA1, BS1 and PM2.

## ACMG computational evidence

MissensExplorer computes the ACMG/AMP criteria that need only computational and database
evidence. `acmg_codes` lists the criteria met, with their points under the Bayesian points
system (Tavtigian et al.): for example `PP3_Strong +4, PM5 +2`.

> These codes are **one input** of an ACMG classification, not a classification. Segregation,
> de novo status, functional studies, phenotype and case data are missing, and some criteria have
> gene-specific rules from ClinGen expert panels.

### PP3 / BP4: computational prediction

ClinGen recommends taking PP3/BP4 from **one** calibrated score. By default MissensExplorer uses
its model score, with thresholds calibrated by ClinGen's method (Pejaver et al., 2022) on the same
ClinVar data that set REVEL's thresholds:

| Evidence | Points | Model score |
|---|---|---|
| PP3_Strong | +4 | ≥ 0.985 |
| PP3_Moderate | +3 | ≥ 0.975 |
| PP3_Moderate | +2 | ≥ 0.941 |
| PP3_Supporting | +1 | ≥ 0.816 |
| BP4_Supporting | −1 | ≤ 0.271 |
| BP4_Moderate | −2 | ≤ 0.105 |
| BP4_Moderate | −3 | ≤ 0.017 |
| BP4_Strong | −4 | ≤ 0.005 |

The calibration is this project's, not one published by ClinGen. To use ClinGen's published REVEL
thresholds instead, choose *Options → PP3/BP4 → REVEL (ClinGen thresholds)* or `--acmg-source revel`:

| Evidence | Points | REVEL | AlphaMissense (when REVEL is missing) |
|---|---|---|---|
| PP3_Strong | +4 | ≥ 0.932 | ≥ 0.990 |
| PP3_Moderate | +3 | ≥ 0.879 | ≥ 0.972 |
| PP3_Moderate | +2 | ≥ 0.773 | ≥ 0.906 |
| PP3_Supporting | +1 | ≥ 0.644 | ≥ 0.792 |
| BP4_Supporting | −1 | ≤ 0.290 | ≤ 0.169 |
| BP4_Moderate | −2 | ≤ 0.183 | ≤ 0.099 |
| BP4_Moderate | −3 | ≤ 0.052 | ≤ 0.070 |
| BP4_Strong | −4 | ≤ 0.016 | — |

PP3/BP4 is given only to variants that are missense on the reported transcript. `acmg_pp3_bp4`
shows the band and the score, for example `PP3_Strong (model 0.994)`, and `acmg_points` its points.

### PS1 and PM5: pathogenic variants at the same residue

MissensExplorer searches ClinVar for reviewed pathogenic and likely pathogenic missense variants at
the same codon (germline, ≥ 1 star, no conflicts, same MANE Select transcript and residue):

| Reference variant in ClinVar | Pathogenic | Only likely pathogenic |
|---|---|---|
| **same** amino-acid change, by another nucleotide change | PS1 (+4) | PS1_Moderate (+2) |
| **another** missense change at the residue | PM5 (+2) | PM5_Supporting (+1) |

Only the stronger of the two is given. Neither is given when SpliceAI ≥ 0.2, because the variant
may then act through splicing. `acmg_ps1_pm5` names the reference variants with their stars and
ClinVar IDs. Check yourself whether a reference variant was classified independently of PS1/PM5.

### PM2: absent from population databases

**PM2_Supporting (+1)**, as ClinGen recommends since 2020, is given only when gnomAD itself
confirms that the variant is absent at a position where at least half of its exome samples have
20 or more reads. Other cases:

- *not applicable*: the position is poorly covered, so absence means little;
- *depends on the disease*: the variant is present. Compare its frequency with the disease's
  maximum credible allele frequency; the tool does not know the disease.

### BA1 and BS1

See [the frequency rule](#the-frequency-rule-ba1) above. BA1 appears in `acmg_codes` as
`BA1 (stand-alone benign)`.

## Other variant types

- **Truncating variants.** `nmd` estimates nonsense-mediated decay with the usual rule of thumb:
  likely when the premature stop is upstream of the last exon; escape likely in the last exon or
  in single-exon genes; uncertain in the penultimate exon. `mutant_protein` says how much of the
  protein is lost, for example *truncated at residue 213: 181 of 393 residues lost (46%)*.
- **In-frame insertions and deletions** are judged by CADD (≥ 25.3 likely damaging).
- **Splicing.** For synonymous, splice-region and intronic variants SpliceAI decides: ≥ 0.5 likely
  splice-altering, ≥ 0.2 possible. A missense variant with SpliceAI ≥ 0.2 keeps its missense call,
  with a note that it may also affect splicing.

## Tumour variants

The prediction answers whether a change damages the protein, which is the question for inherited
disease. Whether a tumour variant *drives* the cancer is a different question. Turn on
**Somatic oncogenicity** for the ClinGen/CGC/VICC points and CIViC's clinical evidence: see
[Somatic oncogenicity](Somatic-Oncogenicity).

## ClinVar is shown, never used

The prediction never uses ClinVar. ClinVar's classification of the exact allele is shown next to
it (`clinvar`, with review status and stars), so you can compare them. When they disagree, look
at the review stars, the conditions and the date. Conflicting ClinVar entries are common for
well-studied variants. For example BRAF V600E is *Oncogenic* (somatic) but has conflicting
germline classifications.

## Reading the evidence

### Predictors

| Predictor | Range | Thresholds shown | Higher means |
|---|---|---|---|
| AlphaMissense | 0–1 | 0.34 / 0.564 (benign / pathogenic) | more pathogenic |
| REVEL | 0–1 | 0.290 / 0.644 (ClinGen BP4 / PP3 supporting) | more pathogenic |
| CADD (PHRED) | 0–~50 | 22.7 / 25.3 | more deleterious |
| EVE | 0–1 | 0.5 | more pathogenic |
| popEVE | negative | — | *more negative* = more deleterious |
| SIFT | 0–1 | 0.05 | *lower* = more deleterious |
| PolyPhen-2 | 0–1 | 0.446 / 0.908 (possibly / probably damaging) | more damaging |
| SpliceAI | 0–1 | 0.2 / 0.5 | more likely to alter splicing |

### Physico-chemistry

| Measure | Meaning |
|---|---|
| **Grantham distance** | chemical difference between the two amino acids: conservative (0–50), moderately conservative (51–100), moderately radical (101–150), radical (> 150) |
| **BLOSUM62** | how often the substitution is seen in related proteins; negative = rare |
| **Δ hydropathy** | change in the Kyte–Doolittle hydropathy; a large shift in a buried residue is often damaging |
| **Δ volume** · **Δ charge** | change in side-chain volume (Å³) and charge |

### AlphaFold confidence (pLDDT)

| pLDDT | Meaning |
|---|---|
| ≥ 90 | very high: the local structure is reliable |
| 70–90 | confident |
| 50–70 | low |
| < 50 | very low: probably disordered |

A damaging-looking change in a disordered region deserves a second look: many predictors are less
reliable there.

## Column reference

All 89 columns are in the CSV, JSON and *All columns* Excel sheet.

| Group | Columns |
|---|---|
| Input | `input`, `source`, `sample`, `zygosity`, `genotype`, `carriers` |
| Protein change | `gene`, `protein_change`, `hgvsp`, `hgvsc`, `consequence`, `impact` |
| Prediction | `prediction`, `effect_score`, `score_with_frequency`, `prediction_basis` |
| ACMG | `acmg_codes`, `acmg_pp3_bp4`, `acmg_points`, `acmg_ps1_pm5`, `acmg_pm2`, `population_frequency` |
| Predictors | `alphamissense`, `alphamissense_class`, `revel`, `cadd_phred`, `eve`, `eve_class`, `popeve`, `sift`, `sift_score`, `polyphen`, `polyphen_score`, `spliceai_max`, `spliceai_effect` |
| Physico-chemistry | `grantham`, `grantham_class`, `blosum62`, `hydropathy_change`, `volume_change`, `charge_change`, `aa_class_change`, `physchem_notes` |
| Protein | `protein_name`, `uniprot`, `protein_position`, `protein_length`, `ref_aa`, `alt_aa`, `protein_window`, `mutant_protein`, `protein_features`, `key_site`, `uniprot_variants_here`, `uniprot_mutagenesis_here`, `plddt`, `plddt_class`, `alphafold_model`, `protein_function` |
| Clinical | `clinvar`, `clinvar_review`, `clinvar_stars`, `clinvar_conditions`, `clinvar_oncogenicity`, `clinvar_ids`, `cosmic`, `pubmed_count`, `pubmed_ids` |
| Population | `gnomad_af`, `gnomad_popmax_af` (grpmax), `rsid` |
| Genomic | `chrom`, `pos`, `ref`, `alt`, `assembly`, `variant_class` |
| Transcript | `transcript`, `mane_select`, `canonical`, `protein_id`, `exon`, `intron`, `codons`, `cds_position`, `nmd` |
| VCF | `vcf_id`, `vcf_filter` |
| Notes | `notes`: anything that limits the result, for example a service that did not answer |
