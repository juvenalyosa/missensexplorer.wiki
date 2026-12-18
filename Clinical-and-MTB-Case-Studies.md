# Clinical & Molecular Tumor Board Case Studies

This page walks through **six real experiments** run with **MissensExplorer 2.6.1** that demonstrate why generic missense annotators fail on common clinical edge cases — and how to read MissensExplorer's output step by step.

Every command below is reproducible verbatim in the CLI, Python API, web app, or desktop app.

---

## Case 1 — Molecular Tumor Board (MTB) solid-tumour panel

**Goal:** Interpret five classic oncology variants simultaneously — including a **single-codon MNV** (`BRAF V600K`), a **CHIP-confounded hotspot** (`KRAS G12D`), an **EGFR kinase driver** (`L858R`), and a **tumour suppressor hotspot with CIViC functional evidence** (`TP53 R175H`).

```bash
missensexplorer \
  "BRAF V600E" \
  "NM_004333.6:c.1798_1799delinsAA" \
  "KRAS G12D" \
  "EGFR L858R" \
  "TP53 R175H" \
  --somatic --apply-vcep --structure-3d
```

![Desktop results workspace for the 5-variant MTB panel](images/gui-results-v26.png)

### Live output (MissensExplorer 2.6.1)

| Variant | Protein change | Prediction (score) | ACMG (`--apply-vcep`) | Somatic class (pts) | Somatic codes | 3D structure (`--structure-3d`) |
|---|---|---|---|---|---|---|
| `BRAF V600E` | `V600E` | Likely damaging (`0.99`) | `PP3_Supporting +1, PM5 +2` | **Likely oncogenic** (`+6`) | `OS3 +4, OP1 +1, OP4 +1` | Partially buried (15 contacts ≤ 10 Å); **7.1 Å from Binding site (463–471)** |
| `c.1798_1799delinsAA` | `V600K` (MNV) | Likely damaging (`1.00`, single predictor) | `PM5 +2, PM2_Supporting +1` | VUS (`+5`) | `OS3 +4, OP4 +1` | Partially buried (15 contacts ≤ 10 Å); **7.1 Å from Binding site (463–471)** |
| `KRAS G12D` | `G12D` | Likely damaging (`0.99`) | `PP3_Supporting +1, PM5 +2` | VUS (`+5`) *(see CHIP note!)* | `OS3 +4, OP1 +1` | Buried core (18 contacts ≤ 10 Å); **3.8 Å from Binding site (13)** |
| `EGFR L858R` | `L858R` | Likely damaging (`1.00`) | `PP3_Strong +4, PM2_Supporting +1` | **Likely oncogenic** (`+6`) | `OS3 +4, OP1 +1, OP4 +1` | Partially buried (15 contacts ≤ 10 Å); **5.8 Å from Active site: Proton acceptor (837)** |
| `TP53 R175H` | `R175H` | Likely damaging (`0.98`) | `PP3_Moderate +2, PM5 +2` | **Oncogenic** (`+10`) | `OS3 +4, OS2 +4, OP1 +1, OP4 +1` | Buried core (20 contacts ≤ 10 Å); **4.3 Å from Binding site (238)** |

### How to interpret this in an MTB
- **`BRAF V600K` (2-bp MNV):** Single-nucleotide pipelines fail to look up MNVs in ClinVar or hotspot tables. MissensExplorer resolves the 2-bp substitution directly to `V600K`, recovers `OS3 +4` (897 tumours at V600, 24 with K in cancerhotspots.org), `PM5 +2`, and `OP4 +1`, while explicitly flagging that REVEL/AlphaMissense are absent for MNVs (`single predictor`).
- **`KRAS G12D` (CHIP caution):** Present at `1.3e-5` in gnomAD v4 (just above the `1e-5` OP4 threshold), so automated points stay at `+5` (`VUS`). Instead of silently dropping OP4, MissensExplorer prints an explicit **clonal haematopoiesis (CHIP) caution**: *"OP4 not applied (gnomAD frequency 1.3e-05 >= 1e-5); in a recurrent hotspot or CHIP gene, check whether low-level gnomAD presence reflects clonal haematopoiesis (CHIP)"*. Clicking **Open 3D structure** immediately shows Gly12 buried 3.8 Å from the GTP-binding pocket and 7.3 Å from the *Effector region* (with UniProt mutagenesis data).
- **`EGFR L858R` & `TP53 R175H`:** In *TP53*, CIViC supplies preclinical functional evidence (`OS2 +4`, Dominant Negative, 3 stars, PMID 10519380), bringing the automated total directly to **Oncogenic (+10)** — while `--apply-vcep` simultaneously caps germline PP3 at `PP3_Moderate (+2)` per the TP53 VCEP specification.

---

## Case 2 — Why generic ACMG thresholds over-classify VUS (Generic vs. `--apply-vcep`)

**Goal:** Compare generic calibrated PP3/BP4 strength against ClinGen expert-panel specifications on well-known cancer-predisposition variants.

```bash
# Generic calibrated thresholds (v2.5 default)
missensexplorer "TP53 R175H" "BRCA1:c.5096G>A"

# Executable ClinGen VCEP mode (v2.6)
missensexplorer "TP53 R175H" "BRCA1:c.5096G>A" --apply-vcep
```

| Variant | Generic PP3/BP4 | With `--apply-vcep` | Why it matters |
|---|---|---|---|
| `TP53 R175H` (`model 0.983`) | `PP3_Moderate+` (`+3`) | **`PP3_Moderate` (`+2`; capped by TP53 VCEP)** | TP53 VCEP v2.4 caps computational PP3 at Moderate; generic calibration adds +1 extra point |
| `BRCA1 R1699Q` (`c.5096G>A`, `model 0.968`) | `PP3_Moderate` (`+2`) | **`PP3_Supporting` (`+1`; capped by ENIGMA BRCA1/2 VCEP)** | ENIGMA restricts missense computational PP3 to Supporting |

Across all **6,310 classifications from 48 ClinGen expert panels (eRepo)**, `--apply-vcep` lifts exact signed-point PP3/BP4 concordance from **23.6% → 78.3%** (weighted $\kappa$: 0.314 → 0.760) and cuts spurious `VUS → LP` shifts by **85%** (425 → 65).

---

## Case 3 — Splicing-safety rescue on "benign-looking" missense variants

**Goal:** Show how protein-only missense predictors can dangerously misclassify splice-disrupting pathogenic variants as `Likely benign` — and how MissensExplorer 2.6 prevents it.

```bash
missensexplorer "11:108272852 G>A" --apply-vcep
# NM_000051.3(ATM):c.3284G>A (p.Arg1095Lys) — ClinGen HBOP VCEP: Likely Pathogenic
```

| Field | MissensExplorer 2.6 output |
|---|---|
| **Protein-level model score** | `0.20` (`REVEL 0.23`, `AlphaMissense 0.25` → protein-level call: `Likely benign`) |
| **SpliceAI max** | **`0.84`** (strong splice disruption) |
| **Final prediction** | **`Likely splice-altering`** *(protein-level call preserved in `prediction_basis`)* |
| **ACMG PP3/BP4** | `none (model 0.195; BP4_Supporting withheld: SpliceAI 0.84 does not rule out a splicing effect)` |

**Other real ClinGen eRepo rescues:** `BRCA2 c.9052A>G (p.Ser3018Gly)` (ENIGMA **Pathogenic**, model `0.16`, SpliceAI `0.83`), `CDH1 c.1679C>G (p.Thr560Arg)` (CDH1 VCEP **Pathogenic**, model `0.12`, SpliceAI `0.98`). Overall, this safeguard rescues **14 P/LP variants in ClinGen eRepo** and **6 pathogenic variants in held-out ClinVar**.

---

## Case 4 — Same-codon phasing alerts & germline exon-level PVS1 guidance

**Goal:** Detect two co-occurring SNVs altering the same codon in one sample (`BRAF c.1798G>A` + `c.1799T>A`) and evaluate a germline canonical splice-site variant (`BRCA1:c.5152+1G>A`) with exon-structure NMD / reading-frame analysis.

```bash
missensexplorer "NM_004333.6:c.1798G>A" "NM_004333.6:c.1799T>A" "BRCA1:c.5152+1G>A"
```

### Live output highlights
- **`BRAF c.1798G>A` (`V600M`) & `c.1799T>A` (`V600E`):** Both rows automatically carry the warning:
  > ⚠ `another variant alters this same codon (c.1799T>A): check phasing (an in-cis MNV can change the amino acid or rescue a stop/frameshift)`
  In *cis*, these two SNVs produce **`BRAF V600K`** (`c.1798_1799delinsAA`), not `V600M` + `V600E`!
- **`BRCA1:c.5152+1G>A` (canonical splice site):** Instead of blindly awarding full PVS1 (+8), MissensExplorer fetches Ensembl exon coordinates and determines:
  - **`prediction_basis`:** `skipping exon 17 removes 1% of CDS in frame (<= 10%: check cryptic splice sites and critical domains)`
  - **`acmg_notes`:** **`PVS1_Moderate (+2 candidate if LoF is a disease mechanism for BRCA1): skipping exon 17 removes 1% of CDS in frame (check domains and cryptic splice sites)`** — matching the Abou Tayoun et al. (2018) ClinGen PVS1 decision tree.

---

## Case 5 — Secondary clinical isoforms (`--mane-plus-clinical`)

Some genes encode two clinically distinct proteins on overlapping transcripts — most famously ***CDKN2A*** (`p16INK4a` on MANE Select vs. `p14ARF` on MANE Plus Clinical). A pipeline that collapses to one transcript per gene drops the alternate reading frame.

```bash
missensexplorer "chr9:21971120 G>A" --mane-plus-clinical
```

With `--mane-plus-clinical` (or **Options → MANE Plus Clinical** in the desktop/web UI), MissensExplorer retains both MANE Select and MANE Plus Clinical transcripts whenever a variant affects both, badges each transcript clearly in the UI (`MANE Select` / `MANE Plus Clinical`), and runs isoform-specific ClinVar PS1/PM5 and somatic OS1/OM4 searches.

---

## Case 6 — Commercial-safe open-licence mode (`--open-licence`)

**Goal:** Run the same cancer variants in a hospital or commercial diagnostic setting **without** non-commercial predictor licences (REVEL, CADD, SpliceAI).

```bash
missensexplorer "BRAF V600E" "TP53 R175H" "KRAS G12D" --open-licence
```

| Variant | Prediction (score) | Basis (open-licence only) | ACMG PP3/BP4 (Bergquist et al. 2025) |
|---|---|---|---|
| `BRAF V600E` | Likely damaging (`0.99`) | `open-licence AlphaMissense 0.99, popEVE -4.38` | `PP3_Strong (AlphaMissense 0.993)` |
| `TP53 R175H` | Likely damaging (`0.99`) | `open-licence AlphaMissense 0.99, popEVE -3.66` | `PP3_Moderate+ (AlphaMissense 0.986)` |
| `KRAS G12D` | Likely damaging (`1.00`) | `open-licence AlphaMissense 1.00, popEVE -5.16` | `PP3_Strong (AlphaMissense 0.998)` |

Across our benchmarks, `--open-licence` achieves **AUC 0.964** on held-out ClinVar (rare **0.953**, specificity **88.2%**) and **Spearman 0.453** on ProteinGym DMS (ahead of REVEL `0.419` and MetaRNN `0.431`), while keeping every predictor CC BY 4.0 / open-licence compliant.
