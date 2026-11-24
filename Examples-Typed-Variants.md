# Worked examples: typed variants

Each example below uses one input format from [Input formats](Input-Formats). It shows the real
result (MissensExplorer 2.3, Ensembl release 116, GRCh38) and explains how to read it. To repeat
an example, paste the input in the **Variants** box of the desktop or web app, or pass it to the
command line as shown.

The other example pages cover [kinds of variants](Examples-Variant-Types) (truncating, splicing,
in-frame, common, uncertain) and [files](Examples-Files) (VCF, family VCF, CSV, Excel, TSV, TXT).

> **How to read the ACMG points.** MissensExplorer gives points to the computational and database
> criteria it can assess, on the Bayesian scale of Tavtigian et al. (2020): a classification needs
> **≥ 10 points for Pathogenic, 6 to 9 for Likely pathogenic**, 0 to 5 for Uncertain, −1 to −6 for
> Likely benign and ≤ −7 for Benign. The criteria shown here are only part of the evidence. The rest
> (segregation, de novo status, functional studies, phenotype, case counts) comes from you.

---

## 1. A protein change in a gene: `BRAF V600E`

```bash
missensexplorer "BRAF V600E"
```

![BRAF V600E: prediction, the predictors' contributions and ACMG evidence](images/gui-detail-top.png)

| | Result |
|---|---|
| Transcript | ENST00000646891 (MANE Select), c.1799T>A, p.Val600Glu |
| Prediction | **Likely damaging**, model score 0.99 |
| Why | REVEL +2.3, AlphaMissense +1.5, CADD +0.7 (log-odds); 4 damaging / 0 benign predictors |
| ACMG | **PP3_Strong +4** (model 0.994), **PM5 +2** (V600G Pathogenic 3★, V600L Pathogenic 2★ and 2 more) |
| Frequency | rare (grpmax 0.0012%) |
| ClinVar | germline: *Conflicting classifications* (1★); somatic: **Oncogenic** |
| Protein | protein kinase domain (457–717); AlphaFold pLDDT 49 (very low) |

**How to read it.**
- All four predictors push in the same direction, and the score is far above the 0.76 cut-off. The
  call is as clear as a computational call gets.
- **PM5** is given because ClinVar has other reviewed pathogenic changes at residue 600. Different
  changes at the same residue tend to behave alike, but only when the residue matters; here it is
  the kinase's activation segment.
- **ClinVar is not a contradiction here.** V600E is the classic *somatic* driver in melanoma and
  other cancers, hence *Oncogenic*. As a *germline* variant it is extremely rare and its
  classifications conflict. The tool predicts the effect on the protein, which is the same in both
  settings. Which ClinVar classification applies depends on whether you study tumour or germline DNA.
- **Low pLDDT does not mean benign.** The activation segment is flexible, so AlphaFold models it with
  low confidence. Do not read structure-based arguments into a low-pLDDT region.
- Points: PP3_Strong (+4) + PM5 (+2) = 6, already in the *Likely pathogenic* range before any
  clinical evidence. For a somatic variant, use the oncogenicity guidelines (ClinGen/CGC/VICC)
  instead of the germline points.

---

## 2. One variant, six spellings

All of these describe BRAF V600E:

```text
BRAF V600E
BRAF:p.Val600Glu
NM_004333.6(BRAF):c.1799T>A
chr7:140753336 A>T
NC_000007.14:g.140753336A>T
rs113488022
```

![The same variant typed six ways: identical results, plus two more alleles from the rsID](images/ex-spellings-table.png)

**How to read it.**
- The first five rows are identical: the protein change, the cDNA change on a RefSeq transcript,
  the genomic position and the genomic HGVS are all mapped to the same allele. Use whichever your
  report or paper gives you.
- **An rsID names a position, not an allele.** dbSNP's rs113488022 has three alternate alleles, so
  you get three rows: V600E, **V600A** and **V600G**.
- **V600A** has no ClinVar entry at all, but the tool still has evidence: model 0.96 (PP3_Moderate
  +2, because REVEL is only 0.67), PM5 +2 from the other pathogenic changes at residue 600, and
  **PM2_Supporting +1**, because gnomAD confirms it is absent at a position covered in 98% of
  exomes. That is 5 points from computation and databases alone.
- **V600G** is also absent from gnomAD (PM2_Supporting) and gets PP3_Strong: 7 points.

---

## 3. Several changes in one gene: `TP53: R175H, R248Q, R273H, P72R`

```bash
missensexplorer "TP53: R175H, R248Q, R273H, P72R"
```

![TP53: three hotspots and a common polymorphism](images/ex-tp53-table.png)

![The four TP53 variants along the protein, over the DNA-binding domain](images/ex-tp53-lollipop.png)

**How to read it.**
- **R175H, R248Q and R273H** are among the most frequent TP53 hotspots, in Li-Fraumeni syndrome
  and in cancer. All three are *Likely damaging*, inside the DNA-binding domain (102–292), with
  AlphaFold pLDDT above 95. The lollipop chart shows them together in that domain.
- **Why R273H gets PP3_Moderate (+3) and not Strong.** Its model score is 0.977, just under the
  PP3_Strong threshold of 0.985. REVEL is a bit lower (0.87) and CADD only 24.4. The call is still
  *Likely damaging*; the points tell you how strong the computational evidence is.

  ![R273H: REVEL and AlphaMissense carry the call; PP3_Moderate and PM5](images/ex-tp53-r273h-detail.png)

- **P72R** is a common polymorphism: grpmax **75%**. It is *Likely benign* for two independent
  reasons, both shown: the predictors (model 0.05, **BP4_Moderate −2**) and the population
  (**BA1**, stand-alone benign). It lies in a disordered, proline-rich region (pLDDT 48). ClinVar
  agrees: Benign, 3★.
- The **With frequency** column ranks the three hotspots at 0.99–1.00 and P72R at 0.00. This is how
  you would sort a patient's variants.

---

## 4. Bare changes with a default gene: KRAS

Set **Default gene** to `KRAS` (command line: `--gene KRAS`) and type only the changes:

```text
G12D
G12V
G13D
Q61H
A146T
```

![KRAS hotspots: Q61H gives two rows, one per nucleotide change](images/ex-kras-table.png)

**How to read it.**
- G12D, G12V, G13D and A146T are all *Likely damaging*, with PP3_Strong and PM5. These are
  activating hotspots, so "damaging" here means "changes the protein's function", not
  necessarily "loss of function".
- **Five inputs, six rows: Q61H appears twice.** Two different nucleotide changes produce it: codon
  CAA becomes CAC (c.183A>C) or CAT (c.183A>T). A protein change does not say which one you mean, so
  MissensExplorer reports both, and each row's note says so:

  ```text
  2 nucleotide changes give this protein change; each is reported
  ```

  Both are *Likely damaging*, but their ClinVar records differ: c.183A>T is Pathogenic (2★), c.183A>C
  only has conflicting entries (1★). If you know which one was found (from the VCF or the report),
  give it directly, as in the next example.

---

## 5. The same protein change from two nucleotide changes: `KRAS:c.183A>T` and `KRAS:c.183A>C`

These are the two rows of `KRAS Q61H` above, each given as its own cDNA change:

```bash
missensexplorer "KRAS:c.183A>T" "KRAS:c.183A>C"
```

![Both nucleotide changes give Q61H](images/ex-q61h-table.png)

![c.183A>C: PS1 from the pathogenic c.183A>T](images/ex-q61h-detail.png)

**How to read it.**
- Both rows are p.Gln61His with model score 0.98 (PP3_Moderate +3), and both are absent from gnomAD
  (PM2_Supporting +1).
- **c.183A>C gets PS1 (+4).** ClinVar classifies the *other* nucleotide change, c.183A>T, as
  Pathogenic (2★), and both produce the same amino-acid change. That is exactly what PS1 means: the
  same protein change is already known to be pathogenic.
- **c.183A>T gets PM5 (+2) instead.** Its own record is excluded from the search, so what remains
  are *different* pathogenic changes at residue 61: Q61L, Q61K and two more.
- In ClinVar, c.183A>C itself has only conflicting single-star classifications. The automated
  criteria add up to 3 + 4 + 1 = 8 points. That shows how much the same-residue evidence can add
  for a poorly classified variant. Check that the reference variant was not itself classified
  using PS1, which would make the reasoning circular.

---

## 6. A cDNA change on a gene: `BRCA1:c.5096G>A`

```bash
missensexplorer "BRCA1:c.5096G>A"
```

![BRCA1 R1699Q: the model combines a borderline AlphaMissense with REVEL and CADD](images/ex-brca1-detail.png)

| | Result |
|---|---|
| Protein change | p.Arg1699Gln (R1699Q), BRCT 1 domain, pLDDT 96 |
| Prediction | **Likely damaging**, model 0.97 |
| Predictors | AlphaMissense 0.73, REVEL 0.79, CADD 29.2, EVE pathogenic |
| ACMG | PP3_Moderate +2 (model 0.969), PM5 +2 (R1699W Pathogenic 3★, R1699L Likely pathogenic 2★) |
| ClinVar | Pathogenic, 3★ (expert panel) |

**How to read it.**
- No single predictor is decisive: AlphaMissense 0.73 is in its *likely pathogenic* band but not
  far above it, and REVEL is 0.79. The model weighs them together (REVEL +1.6, AlphaMissense +0.8,
  CADD +0.6, popEVE +0.4) and reaches 0.97. This is where combining predictors helps most.
- The computational evidence is **moderate**, not strong: 0.969 lies in the +2 band.
- With PM5 the automated total is 4 points, still *uncertain* on its own. The expert-panel
  classification (Pathogenic) relies on clinical and functional data that no predictor replaces.
  This is the normal situation: computation supports, it does not decide.

---

## 7. A cDNA change on a RefSeq transcript: `NM_000059.4(BRCA2):c.8167G>C`

```bash
missensexplorer "NM_000059.4(BRCA2):c.8167G>C"
```

| | Result |
|---|---|
| Protein change | p.Asp2723His (D2723H); UniProt region: interaction with SEM1 (2481–2832) |
| Prediction | **Likely damaging**, model 0.99 (REVEL +2.3, AlphaMissense +1.5, CADD +0.5) |
| ACMG | PP3_Strong +4 (model 0.986), PM5 +2 (D2723G and D2723A, both Pathogenic 3★) |
| ClinVar | Pathogenic, 3★ |

**How to read it.**
- Giving the transcript removes any doubt about which isoform the numbering refers to. Use this form
  when you copy a variant from a clinical report.
- **popEVE has no score for this variant.** A missing predictor is replaced by its training median,
  so it pushes neither way: the call rests on the other three. (The *Why* line always lists the
  three largest contributions; the chart in the desktop app shows all of them.)
- 6 points from PP3_Strong and PM5: in the *Likely pathogenic* range before clinical evidence.

---

## 8. Genomic coordinates on GRCh37 (hg19): `7:140453136 A>T`

```bash
missensexplorer "7:140453136 A>T"
```

The same BRAF V600E, but at its hg19 position. You do not need to say which build it is: the
results header shows **GRCh37**, and a warning explains how it was decided:

```text
REF alleles match GRCh37 (100%) better than GRCh38 (0%); using GRCh37.
```

![BRAF V600E at its GRCh37 position: the build warning, the prediction and the AlphaFold structure](images/ex-grch37.png)

**How to read it.**
- The prediction is the same as on GRCh38 (*Likely damaging*, 0.99, PP3_Strong +4), and so are the
  UniProt domain, the AlphaFold structure and the pLDDT.
- The transcript differs: GRCh37 has no MANE Select transcript, so Ensembl reports its canonical
  one (ENST00000288602 here). Two pieces of evidence depend on MANE and are thinner on GRCh37:
  - **PS1/PM5** says *not checked (no MANE Select transcript, on which ClinVar names its variants)*,
    because ClinVar's variant names cannot be compared with another transcript's numbering;
  - **ClinVar** comes from Ensembl's data, as a list of submissions without review stars (for example
    *pathogenic, likely_pathogenic, drug_response, other (submissions)*). That is also why the
    *Pathogenic in ClinVar* card shows 0.

When you can, use GRCh38 coordinates, or give the change as cDNA or protein HGVS, which do not
depend on the build. To force a build, use *Options → Genome build* or `--assembly GRCh37`.

---

## 9. Inputs that cannot be analysed

```bash
missensexplorer "BRAFF V600E" "TP53 R999H" "BRCA1:p.Glu23fs" "BRAF V600E"
```

```text
3 input(s) could not be analysed:
  - BRAFF V600E (text): unknown gene or transcript symbol
  - TP53 R999H (text): position outside the protein (check the position and the isoform)
  - BRCA1:p.Glu23fs (text): a frameshift written as a protein change cannot be traced to one DNA change:
give the c. change
```

In the desktop app, the same list opens from the **3 not analysed** button:

![Inputs not analysed, with the reason](images/ex-errors.png)

| Input | Why | What to do |
|---|---|---|
| `BRAFF V600E` | misspelled gene symbol | use the HGNC symbol (`BRAF`) |
| `TP53 R999H` | TP53 has 393 residues; residue 999 does not exist | check the position and the isoform |
| `BRCA1:p.Glu23fs` | many DNA changes can shift the frame at codon 23 | give the cDNA change (`BRCA1:c.68_69del`) |

The rest of the run is not affected: `BRAF V600E` in the same list is analysed normally.

**A wrong reference amino acid** is not always an error, so read the notes:
- `TP53 W175H` (residue 175 is an arginine) is rejected: *the amino acid at this position is not the
  one given (check the position and the isoform)*.
- `TP53 A175H` is not: Ensembl finds another TP53 isoform with an alanine at 175 and maps the change
  there. On the reported (MANE) transcript that DNA change is **C182S**, so the row says *protein
  change given as p.Ala175His exists only on another isoform; on the reported transcript this DNA
  change is C182S: check the input*.
- When only the numbering differs, the note says so more mildly, as for MUTYH G396D in
  [kinds of variants](Examples-Variant-Types#6-legacy-protein-numbering-mutyh-g396d).
