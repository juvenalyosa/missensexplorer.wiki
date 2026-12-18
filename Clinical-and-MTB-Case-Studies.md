# 20 Real-World Clinical & Molecular Tumor Board Case Studies

This guide walks through **20 real, reproducible examples** executed live with **MissensExplorer 2.6.1**. Together they cover every major clinical, oncological, structural and technical capability of the software — and show **how to interpret each output field** in germline genetics and Molecular Tumor Boards (MTBs).

Every example can be copied directly into the **Desktop app**, **Web app**, **CLI**, or **Python API**.

---

## Quick Index (20 Worked Examples)

| # | Variant / Input | Feature Demonstrated | Key Outcome |
|---|---|---|---|
| **1** | `BRAF V600E` | Oncogene hotspot + VCEP cap + 3D pocket | `Likely oncogenic (+6)`; 7.1 Å from ATP binding site |
| **2** | `NM_004333.6:c.1798_1799delinsAA` | Single-codon 2-bp MNV (`BRAF V600K`) | `OS3 +4` (24 K tumours), `PM5 +2`, `OP4 +1` |
| **3** | `KRAS G12D` | CHIP caution on `OP4` + Detached 3D Studio | Explicit CHIP warning; 3.8 Å from GTP pocket, 7.3 Å from *Effector region* |
| **4** | `EGFR L858R` | Lung cancer driver + 3D active-site distance | `Likely oncogenic (+6)`; 5.8 Å from *Active site: Proton acceptor (837)* |
| **5** | `TP53 R175H` | Somatic `Oncogenic (+10)` with CIViC `OS2` + VCEP cap | `OS3 +4, OS2 +4, OP1 +1, OP4 +1`; germline capped to `PP3_Moderate` |
| **6** | `BRAF D576A` vs. `TP53 C176F` | Somatic UniProt critical-site `OM1 (+2)` & Horak exclusion | `BRAF D576A` earns `OM1 +2` (active site); `TP53 C176F` withholds `OM1` when `OS3` applies |
| **7** | `LDLR:c.662A>G` (`D221G`) | Executable ClinGen VCEP (`--apply-vcep`) full rule set | FH VCEP converts `PP3_Strong` → `PP3_Supporting` and awards `PM2_Moderate (+2)` |
| **8** | `BRCA1:c.5096G>A` (`R1699Q`) | Executable ENIGMA BRCA1/2 VCEP cap | `PP3_Moderate (+2)` → `PP3_Supporting (+1)` |
| **9** | `VHL R167Q` | Executable VHL VCEP cap | `PP3_Strong (+4)` → `PP3_Supporting (+1)` |
| **10** | `HFE C282Y` (`rs1800562`) | ClinGen BA1 exception list + common pathogenic warning | `grpmax 7.1%` NOT called benign; explicit 2★ ClinVar caution |
| **11** | `11:108272852 G>A` (`ATM R1095K`) | Missense splicing-safety rescue #1 (`SpliceAI 0.84`) | Protein score `0.20` rescued → `Likely splice-altering`, `BP4` withheld |
| **12** | `13:32379848 A>G` (`BRCA2 S3018G`) | Missense splicing-safety rescue #2 (`SpliceAI 0.83`) | Protein score `0.16` rescued → `Likely splice-altering` (ENIGMA Pathogenic) |
| **13** | `BRCA1:c.5152+1G>A` | Germline canonical splice exon-skip & PVS1 guidance | Exon 17 skip removes 1% CDS in-frame → `PVS1_Moderate (+2)` |
| **14** | `TP53 R213*` vs. `APC:c.3927_3931del` | NMD expected vs. last-exon NMD escape (`PVS1` / `OVS1`) | `TP53 R213*` gets `PVS1/OVS1 (+8)`; last-exon `APC` downgraded to `Strong (+4)` |
| **15** | `BRAF c.1798G>A` + `c.1799T>A` | Automatic same-codon *in-cis* phasing alert | Warns both rows alter codon 600 (possible *in-cis* `V600K` MNV) |
| **16** | `chr9:21971120 G>A` & `21994200 C>T` | `--mane-plus-clinical` dual isoforms (*CDKN2A*) | Retains both `p16INK4a` (MANE Select) and `p14ARF` (MANE Plus Clinical) |
| **17** | `chr7:117559590 ATCT>A` (`CFTR F508del`) | In-frame deletion + mutant protein window & FASTA | `c.1521_1523del`, `Protein-altering in-frame`, `GTIKENI[IF>I]GVSYDEY` |
| **18** | `TP53 P72R` (`rs1042522`) | Common benign polymorphism (`BA1` in ≥ 2,000 alleles) | `Likely benign`, `BP4_Moderate (-2)`, `BA1 (stand-alone benign)` (`75%`) |
| **19** | `BRAF V600E`, `TP53 R175H`, `KRAS G12D` | Commercial-safe `--open-licence` mode (CC BY 4.0) | Drops REVEL/CADD/SpliceAI; AlphaMissense + popEVE + Bergquist 2025 bands |
| **20** | `examples/example.vcf` | Multi-variant VCF + zygosity + multi-allelic + Excel/FASTA | Auto GRCh38 detection, het/hom calls, multi-allelic `R273H`/`R273L`, full provenance |

---

## Group A — Somatic Oncology & Molecular Tumor Boards (Cases 1–6)

![Desktop results workspace for the 5-variant MTB panel](images/gui-results-v26.png)

### Case 1 — `BRAF V600E`: Classic oncogene hotspot + VCEP cap + 3D pocket
```bash
missensexplorer "BRAF V600E" --somatic --apply-vcep --structure-3d
```
- **Prediction:** `Likely damaging` (`effect_score = 0.99`; log-odds breakdown shows REVEL `+2.3`, AlphaMissense `+1.5`, CADD `+0.8`).
- **Germline ACMG (`--apply-vcep`):** `PP3_Supporting +1, PM5 +2` (capped from `PP3_Strong +4` by RASopathy VCEP v2.3).
- **Somatic (ClinGen/CGC/VICC):** **`Likely oncogenic (+6)`** — `OS3 +4` (hotspot V600: 897 tumours, 833 with E), `OP1 +1`, `OP4 +1` (gnomAD `1.4e-6 < 1e-5`).
- **3D structure (`--structure-3d`):** `partially buried (15 contacts <= 10 Å); 7.1 Å from Binding site (463–471)`.
- **How to interpret:** Notice how germline VCEP rules (RASopathy syndrome) and somatic oncogenicity (activating melanoma/NSCLC driver) are kept strictly separate — preventing accidental cross-application.

---

### Case 2 — `NM_004333.6:c.1798_1799delinsAA` (`BRAF V600K`): Single-codon 2-bp MNV
```bash
missensexplorer "NM_004333.6:c.1798_1799delinsAA" --somatic --apply-vcep --structure-3d
```
- **Protein change:** `BRAF V600K` (2-nucleotide substitution in codon 600).
- **Prediction:** `Likely damaging (single predictor)` (`effect_score = 1.00`, transparently noting that REVEL/AlphaMissense do not score multi-nucleotide variants).
- **Germline ACMG:** `PM5 +2, PM2_Supporting +1`.
- **Somatic:** `VUS (+5)` — `OS3 +4` (hotspot V600: 897 tumours, **24 with K**), `OP4 +1` (absent from gnomAD v4).
- **How to interpret:** Many pipelines drop MNVs from ClinVar and hotspot matching. MissensExplorer 2.6 resolves 1–3 bp single-codon MNVs directly and alerts the curator when single-predictor fallback is used.

---

### Case 3 — `KRAS G12D`: Clonal haematopoiesis (CHIP) caution + Detached 3D Motif Studio
```bash
missensexplorer "KRAS G12D" --somatic --apply-vcep --structure-3d
```
- **Somatic:** `VUS (+5)` — `OS3 +4` (2,175 tumours at G12, 757 with D), `OP1 +1`.
- **Why `+5` instead of `+6`? (CHIP caution):** MissensExplorer explicitly explains:
  > `OP4 not applied (gnomAD frequency 1.3e-05 >= 1e-5); in a recurrent hotspot or CHIP gene, check whether low-level gnomAD presence reflects clonal haematopoiesis (CHIP)`
- **3D structure:** `buried core (18 contacts <= 10 Å); 3.8 Å from Binding site (13); 5.9 Å from Binding site (14); 7.8 Å from Binding site (16)`.
- **In the detached 3D studio:** Default `pLDDT > 65` hides disordered tails; clicking **Effector region** renders the rest of KRAS in translucent white glass, draws the **`7.3 Å`** distance line, and opens UniProt experimental mutagenesis data (`T35A`, `D38A`, `Y40A`):

![KRAS p.Gly12Asp in the detached 3D motif studio](images/gui-3d-studio.png)

---

### Case 4 — `EGFR L858R`: Lung cancer kinase driver + 3D active-site distance
```bash
missensexplorer "EGFR L858R" --somatic --apply-vcep --structure-3d
```
- **Prediction:** `Likely damaging` (`effect_score = 1.00`); `PP3_Strong +4, PM2_Supporting +1`.
- **Somatic:** **`Likely oncogenic (+6)`** — `OS3 +4` (144/144 tumours at L858 with R), `OP1 +1`, `OP4 +1` (absent from gnomAD v4).
- **3D structure:** `partially buried (15 contacts <= 10 Å); 5.8 Å from Active site: Proton acceptor (837)`.
- **How to interpret:** Even without OncoKB, open hotspot + gnomAD + computational evidence reaches `Likely oncogenic` and places L858R immediately adjacent (5.8 Å) to the catalytic proton acceptor Asp837.

---

### Case 5 — `TP53 R175H`: Full `Oncogenic (+10)` via CIViC `OS2` + VCEP cap
```bash
missensexplorer "TP53 R175H" --somatic --apply-vcep --structure-3d
```
- **Somatic:** **`Oncogenic (+10)`** — `OS3 +4` (416 tumours, 386 H), **`OS2 +4`** (`CIViC: Dominant Negative, 3 stars, EID10527, PMID 10519380`), `OP1 +1`, `OP4 +1`.
- **Germline (`--apply-vcep`):** `PP3_Moderate +2, PM5 +2` (capped from `PP3_Moderate+ +3` by TP53 VCEP v2.4).
- **3D structure:** `buried core (20 contacts <= 10 Å); 4.3 Å from Binding site (238); 4.6 Å from Binding site (179); 5.5 Å from Binding site (176)` (the zinc-coordinating triad that stabilizes TP53's DNA-binding fold!).

---

### Case 6 — `BRAF D576A` vs. `TP53 C176F`: UniProt critical-site `OM1 (+2)` & Horak exclusion
```bash
missensexplorer "BRAF D576A" "TP53 C176F" --somatic --structure-3d
```
- **`BRAF D576A`:** Hits UniProt **`Active site: Proton acceptor (576)`** (`buried core`, 22 contacts ≤ 10 Å) and is not a cancerhotspots.org OS3/OM3 hotspot → MissensExplorer 2.6 automatically awards **`OM1 +2`** (`OM1 +2, OP1 +1, OP4 +1` = `+4`).
- **`TP53 C176F`:** Directly hits UniProt **`Binding site (176)`** (zinc coordination), **but** `OS3 +4` already applies → following Horak et al. (2022), MissensExplorer **withholds `OM1`** to prevent double-counting (`OS3 +4, OP1 +1, OP4 +1` = **`Likely oncogenic +6`**) and documents the exclusion transparently.

---

## Group B — Executable ClinGen VCEP Rules & Frequency Safeguards (Cases 7–10)

### Case 7 — `LDLR:c.662A>G` (`p.Asp221Gly`): Full encoded FH VCEP rules
```bash
missensexplorer "LDLR:c.662A>G" --apply-vcep
```
- **Generic v2.5:** `PP3_Strong (+4; model 0.989)`, no PM2 (variant is present in gnomAD at `grpmax 0.0035%`).
- **With `--apply-vcep`:**
  - `acmg_pp3_bp4`: **`PP3_Supporting (Familial Hypercholesterolemia VCEP; REVEL 0.986)`**
  - `acmg_codes`: **`PP3_Supporting +1, PM5 +2, PM2_Moderate +2`**!
- **How to interpret:** The Familial Hypercholesterolemia VCEP v1.2 uses REVEL with a Supporting cap AND awards `PM2_Moderate (+2)` below its disease-specific frequency threshold (`0.02%`). `--apply-vcep` executes both rules directly.

---

### Case 8 — `BRCA1:c.5096G>A` (`p.Arg1699Gln`): ENIGMA BRCA1/2 VCEP cap
```bash
missensexplorer "BRCA1:c.5096G>A" --apply-vcep
```
- **Generic:** `PP3_Moderate (+2; model 0.968)`.
- **With `--apply-vcep`:** **`PP3_Supporting (+1; model 0.968; capped by ENIGMA BRCA1 and BRCA2 VCEP)`** + `PM5 +2`.
- **How to interpret:** Prevents over-weighting computational evidence in BRCA1/2 missense curation, matching ENIGMA's specification.

---

### Case 9 — `VHL R167Q`: VHL VCEP cap + exact CSpec condition quotes
```bash
missensexplorer "VHL R167Q" --apply-vcep
```
- **Generic:** `PP3_Strong (+4; model 0.985)`.
- **With `--apply-vcep`:** **`PP3_Supporting (+1; capped by VHL VCEP)`**, `PM5 +2`, `PM2_Supporting +1`.
- **`acmg_notes`:** Quotes the exact VHL VCEP v1.1 PM5 requirement (*"Pathogenicity of prior variant is established by interpretation of the VHL VCEP..."*) with a direct link to ClinGen CSpec so the curator knows what still needs manual verification.

---

### Case 10 — `HFE C282Y` (`rs1800562`): ClinGen BA1 exception list & common pathogenic caution
```bash
missensexplorer "HFE C282Y" --apply-vcep
```
- **Population frequency:** `grpmax = 7.1%` (well above the 5% BA1 threshold!).
- **MissensExplorer 2.6 output:**
  - `prediction`: **`Likely damaging`** (`PP3_Moderate+ +3`) — **NOT** overridden to benign!
  - `population_frequency`: `frequent, but on the ClinGen BA1 exception list (grpmax 7.1%)`
  - `acmg_notes`: `ClinVar: Pathogenic/Pathogenic, low penetrance; risk factor (2★): a common pathogenic variant; review BA1 and BS1 before using them`
- **How to interpret:** Protects hereditary haemochromatosis (*HFE*), *GJB2*, *HBB* HbS, *SERPINA1* PiZ, and VCEP BA1 exclusion-list alleles (*RYR1*, *NEB*, *ACTA1*) from automatic BA1 benign dismissal.

---

## Group C — Splicing Rescue & Exon-Level PVS1 / 50-bp NMD Rules (Cases 11–14)

### Case 11 — `11:108272852 G>A` (`ATM c.3284G>A`, `p.Arg1095Lys`): Missense splicing rescue #1
```bash
missensexplorer "11:108272852 G>A" --apply-vcep
```
- **Protein-level predictors:** `model_score = 0.20` (`REVEL 0.23`, `AlphaMissense 0.25` → protein-level call would be `Likely benign`!).
- **SpliceAI max:** **`0.84`**.
- **MissensExplorer 2.6 output:**
  - `prediction`: **`Likely splice-altering`** (preserving `protein-level call: Likely benign` in `prediction_basis`).
  - `acmg_pp3_bp4`: `none (model 0.195; BP4_Supporting withheld: SpliceAI 0.84 does not rule out a splicing effect)`.
- **Clinical ground truth:** Classified **Likely Pathogenic** by the ClinGen Hereditary Breast, Ovarian and Pancreatic Cancer VCEP!

---

### Case 12 — `13:32379848 A>G` (`BRCA2 c.9052A>G`, `p.Ser3018Gly`): Missense splicing rescue #2
```bash
missensexplorer "13:32379848 A>G" --apply-vcep
```
- **Protein-level score:** `0.16` (benign range), **`SpliceAI = 0.83`**.
- **MissensExplorer 2.6 output:** **`Likely splice-altering`**, `BP4_Supporting withheld`.
- **Clinical ground truth:** Classified **Pathogenic** by the ENIGMA BRCA1/2 VCEP. Across ClinGen eRepo, this override rescues **14 P/LP variants** from a benign protein call.

---

### Case 13 — `BRCA1:c.5152+1G>A`: Germline canonical splice exon-skip & PVS1 strength guidance
```bash
missensexplorer "BRCA1:c.5152+1G>A"
```
- **Prediction:** `Loss of function (canonical splice site)`.
- **`prediction_basis`:** `skipping exon 17 removes 1% of CDS in frame (<= 10%: check cryptic splice sites and critical domains)`.
- **`acmg_notes`:** **`PVS1_Moderate (+2 candidate if LoF is a disease mechanism for BRCA1): skipping exon 17 removes 1% of CDS in frame (check domains and cryptic splice sites)`**.
- **How to interpret:** Rather than blindly suggesting PVS1 Very Strong (+8) for every `±1,2` splice site, MissensExplorer fetches Ensembl exon lengths to distinguish frameshifting from small in-frame skips per Abou Tayoun et al. (2018).

---

### Case 14 — `TP53 R213*` vs. `APC:c.3927_3931del`: NMD expected vs. last-exon NMD escape
```bash
missensexplorer "TP53 R213*" "APC:c.3927_3931del" --somatic
```
| Variant | Exon | NMD assessment | Germline PVS1 guidance | Somatic OVS1 |
|---|---|---|---|---|
| `TP53 c.637C>T` (`R213*`) | `6/11` | `NMD likely (premature stop upstream of last exon)` | **`PVS1` (Very Strong +8)** | **`OVS1 (+8)`** → `Likely oncogenic (+9)` |
| `APC c.3927_3931del` (`E1309Dfs*4`) | `16/16` | `NMD escape likely (last exon)` | **`PVS1_Strong (+4)`** (removes 54% of protein) | **`OVS1_Strong (+4)`** → `VUS (+5)` |

- **Also covers the 50-bp penultimate-exon rule:** Truncations within 50 bp of the last exon–exon junction (evaluated on both + and − DNA strands) are downgraded to NMD escape instead of full PVS1/OVS1, and truncations escaping NMD while removing ≤ 10% of the protein receive an explicit C-terminal caution.

---

## Group D — Phasing, Secondary Isoforms, Indels & Benign Specificity (Cases 15–18)

### Case 15 — `BRAF c.1798G>A` + `BRAF c.1799T>A` in the same sample: Same-codon phasing alert
```bash
missensexplorer "NM_004333.6:c.1798G>A" "NM_004333.6:c.1799T>A"
```
- **Individual VEP annotations:** `V600M` (`c.1798G>A`) and `V600E` (`c.1799T>A`).
- **MissensExplorer 2.6 automatic warning on BOTH rows (`notes`, highlighted with `⚠` in Desktop and Web UIs):**
  > ⚠ `another variant alters this same codon (c.1799T>A): check phasing (an in-cis MNV can change the amino acid or rescue a stop/frameshift)`
- **How to interpret:** If both alleles are in *cis* on the same sequencing reads, the true protein change is **`BRAF V600K`** (Case 2), not `V600M` + `V600E`!

---

### Case 16 — `CDKN2A` (`chr9:21971120 G>A` & `chr9:21994200 C>T`): Dual isoforms (`--mane-plus-clinical`)
```bash
missensexplorer "chr9:21971120 G>A" "chr9:21994200 C>T" --mane-plus-clinical
```
| Input | Transcript | Clinical Tag | HGVS c. | Protein | Consequence |
|---|---|---|---|---|---|
| `chr9:21971120 G>A` | `ENST00000304494` | **MANE Select** (`NM_000077.5`, p16INK4a) | `c.239G>T` | `R80L` | `missense_variant` |
| `chr9:21971120 G>A` | `ENST00000579755` | **MANE Plus Clinical** (`NM_058195.4`, p14ARF) | `c.282G>T` | `P94=` | `synonymous_variant` |
| `chr9:21994200 C>T` | `ENST00000579755` | **MANE Plus Clinical** (`NM_058195.4`, p14ARF) | `c.132C>A` | `A44=` | `synonymous_variant` |

- **How to interpret:** `chr9:21994200 C>T` lies in exon 1β, which exists **only** on `p14ARF` (`MANE Plus Clinical`). Single-transcript pipelines silently discard coding/splice variants in exon 1β; `--mane-plus-clinical` preserves both clinical proteins with explicit badges.

---

### Case 17 — `chr7:117559590 ATCT>A` (`CFTR F508del`): In-frame deletion & mutant protein FASTA
```bash
missensexplorer "chr7:117559590 ATCT>A" --fasta cftr_f508del.fa
```
- **Output:** `CFTR c.1521_1523del` (`F508del`), `inframe_deletion`, `Protein-altering in-frame`, `ClinVar: Pathogenic`, `protein_window = GTIKENI[IF>I]GVSYDEY`.
- **FASTA export (`--fasta` or Desktop *Copy FASTA*):** Outputs both wild-type and mutant full-length CFTR protein sequences ready for downstream structural modelling (AlphaFold/ESMFold/docking).

---

### Case 18 — `TP53 P72R` (`rs1042522`): Common benign polymorphism (BA1 specificity)
```bash
missensexplorer "TP53 P72R" --apply-vcep
```
- **Prediction:** **`Likely benign`** (`model_score = 0.045`).
- **ACMG:** **`BP4_Moderate -2, BA1 (stand-alone benign)`** (`population_frequency = common: BA1 (grpmax 75%)`, verified in populations with ≥ 2,000 observed alleles).
- **How to interpret:** Demonstrates clean benign specificity without false alarms on common polymorphisms.

---

## Group E — Commercial Licensing & Batch VCF / Python Workflows (Cases 19–20)

### Case 19 — Commercial-safe `--open-licence` mode (no REVEL, CADD, or SpliceAI)
```bash
missensexplorer "BRAF V600E" "TP53 R175H" "KRAS G12D" --open-licence
```
- **Output:**
  - `BRAF V600E`: `Likely damaging (0.99)` · `open-licence AlphaMissense 0.99, popEVE -4.38` · `PP3_Strong (AlphaMissense 0.993)`
  - `TP53 R175H`: `Likely damaging (0.99)` · `open-licence AlphaMissense 0.99, popEVE -3.66` · `PP3_Moderate+ (AlphaMissense 0.986)`
  - `KRAS G12D`: `Likely damaging (1.00)` · `open-licence AlphaMissense 1.00, popEVE -5.16` · `PP3_Strong (AlphaMissense 0.998)`
- **How to interpret:** Suitable for commercial and hospital diagnostic deployment without non-commercial predictor licences (held-out ClinVar AUC **0.964**, ProteinGym Spearman **0.453**). BP4 is automatically withheld with a reminder to evaluate splicing separately.

---

### Case 20 — Multi-variant VCF analysis with zygosity, multi-allelic sites, Excel & FASTA export
```bash
missensexplorer -f examples/example.vcf --apply-vcep -o report.xlsx --fasta mutants.fa
```
Or programmatically in Python:
```python
from missensexplorer import PredictOptions, predict
from missensexplorer.report import to_fasta, write

res = predict(
    files=["examples/example.vcf"],
    options=PredictOptions(apply_vcep=True, oncogenicity=True, structure_3d=True),
)
write(res, "report.xlsx")
```

### Live output on `examples/example.vcf` (7 coding rows from 1 VCF)

| Variant | Gene | Change | Consequence | Prediction (score) | Zygosity | ACMG (`--apply-vcep`) |
|---|---|---|---|---|---|---|
| `chr7:140753336 A>T` | `BRAF` | `V600E` | `missense_variant` | Likely damaging (`0.99`) | heterozygous | `PP3_Supporting +1, PM5 +2` |
| `chr17:7675088 C>T` | `TP53` | `R175H` | `missense_variant` | Likely damaging (`0.98`) | **homozygous** | `PP3_Moderate +2, PM5 +2` |
| `chr12:25245350 C>T` | `KRAS` | `G12D` | `missense_variant` | Likely damaging (`0.99`) | heterozygous | `PP3_Supporting +1, PM5 +2` |
| `chr7:117559590 ATCT>A` | `CFTR` | `F508del` | `inframe_deletion` | Protein-altering in-frame (`0.25`) | heterozygous | *(in-frame)* |
| `chr17:7676154 G>C` | `TP53` | `P72R` | `missense_variant` | Likely benign (`0.04`) | heterozygous | `BP4_Moderate -2, BA1` |
| `chr17:7673802 C>T` | `TP53` | `R273H` | `missense_variant` | Likely damaging (`0.97`) | heterozygous | `PP3_Moderate +2, PM5 +2` |
| `chr17:7673802 C>A` | `TP53` | `R273L` | `missense_variant` | Likely damaging (`0.99`) | heterozygous | `PP3_Moderate +2, PM5 +2` |

- **How to interpret:** MissensExplorer automatically detected **GRCh38** from the VCF, unpacked the **multi-allelic** site at `chr17:7673802` into both `R273H` and `R273L`, preserved exact sample zygosity (`heterozygous` vs. `homozygous`), applied VCEP strength caps, and wrote an audit-ready Excel workbook (*Summary*, *Variants*, *Run info* provenance sheet) plus mutant protein FASTA sequences.
