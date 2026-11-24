# Worked examples: kinds of variants

The prediction follows different rules for different kinds of change (see
[Understanding the results](Understanding-the-Results#how-a-variant-is-called)). These examples
show each rule on real variants, and where it needs your judgement. All results are from
MissensExplorer 2.3 on GRCh38 (Ensembl release 116).

See also: [typed inputs](Examples-Typed-Variants) and [files](Examples-Files).

---

## 1. Truncating variants: stop-gained, frameshift and canonical splice site

```text
TP53 R213*
BRCA1:c.68_69del
NM_007294.4(BRCA1):c.4096+1G>A
```

![Three loss-of-function candidates](images/ex-lof-table.png)

| Input | Consequence | Prediction | NMD / protein | ClinVar |
|---|---|---|---|---|
| TP53 R213* | stop gained | Loss of function (truncating) | NMD likely; 181 of 393 residues lost (46%) | Pathogenic, 2★ |
| BRCA1 c.68_69del | frameshift (p.Glu23ValfsTer17) | Loss of function (truncating) | NMD likely | Pathogenic, 3★ |
| BRCA1 c.4096+1G>A | splice donor | Loss of function (canonical splice site) | SpliceAI 0.69 | **Uncertain significance, 3★** |

![BRCA1 c.68_69del: loss of function, NMD likely](images/ex-frameshift-detail.png)

**How to read it.**
- Truncating variants get *Loss of function* from a rule, not from the missense model: the effect
  score is 1.0, and *Why* says whether **nonsense-mediated decay** (NMD) is expected. A premature
  stop upstream of the last exon usually triggers NMD, so little or no truncated protein is made.
  In the last exon, or in a single-exon gene, the transcript escapes NMD and a shorter protein may
  be made, which may keep part of its function.
- **No PP3/BP4 here.** PP3/BP4 applies to missense variants. The criterion for loss-of-function
  variants is **PVS1**, and MissensExplorer does not assign it automatically. Its strength depends
  on whether loss of function is a known disease mechanism for the gene, on NMD, on alternative
  transcripts and on the exon's importance. Assess it with ClinGen's PVS1 decision tree
  (Abou Tayoun et al., 2018), using the NMD estimate and the share of protein lost shown here.
- **BRCA1 c.68_69del** (historically *185delAG*) is an Ashkenazi Jewish founder variant, yet its
  grpmax is only 0.0065%. That is because grpmax leaves out bottlenecked populations such as
  Ashkenazi Jewish and Finnish. A founder variant can be common in one community and still look
  rare here.
- **A canonical splice variant is not always loss of function.** BRCA1 c.4096+1G>A disrupts the
  donor site, so the rule calls it loss of function, and SpliceAI agrees that splicing changes
  (0.69). Yet ClinVar's expert panel (3★) classifies it as **uncertain significance**. Splice
  variants can lead to in-frame exon skipping or to the use of a nearby site, and the protein
  may then keep some function. Only RNA studies settle this. This is a case where the expert
  classification should take precedence over the rule-based call.

---

## 2. Splicing: synonymous and intronic variants

```text
BRCA1:c.4185G>A
NM_000251.3(MSH2):c.942+3A>T
```

![A synonymous and an intronic variant judged by SpliceAI](images/ex-splice-table.png)

![BRCA1 c.4185G>A: "silent", yet likely splice-altering](images/ex-splice-detail.png)

**How to read it.**
- **BRCA1 c.4185G>A (p.Gln1395=)** does not change the amino acid. A tool that looks only at the
  protein would call it silent. It sits at the last base of an exon, where it weakens the splice
  donor, and SpliceAI gives it **0.93**: *Likely splice-altering*. ClinVar classifies it as
  Pathogenic (3★). Never dismiss a synonymous variant near an exon boundary without looking at
  SpliceAI.
- **MSH2 c.942+3A>T** is intronic, three bases into the intron. SpliceAI gives it **0.49**, just
  under the 0.5 cut-off, so the call is *Possible splice effect* (uncertain). ClinVar classifies it as
  Pathogenic (3★); it is a known cause of Lynch syndrome. Scores close to a cut-off need judgement.
  This one sits at 0.49 and is pathogenic.
- SpliceAI predicts a change in splicing, not its consequence. Whether the change removes an exon
  in frame or out of frame, and how much normal transcript remains, needs RNA analysis.
- Its grpmax (0.68%) is surprisingly high for a dominant condition. The variant sits next to a
  long run of adenines in the intron, where sequencing errors are common, so check gnomAD's
  quality flags before you use such a frequency as evidence.

---

## 3. An in-frame deletion, written three ways: CFTR F508del

```text
CFTR p.Phe508del
NM_000492.4(CFTR):c.1521_1523del
chr7:117559590 ATCT>A
```

![F508del typed three ways: the cDNA and VCF forms agree; the protein form is another deletion](images/ex-cftr-table.png)

| Input | DNA change reported | CADD | gnomAD AF | ClinVar | Effect |
|---|---|---|---|---|---|
| `CFTR p.Phe508del` | c.1522_1524del (deletes TTT) | — | — | Pathogenic, 1★ | 0.50 |
| `NM_000492.4(CFTR):c.1521_1523del` | c.1521_1523del (deletes CTT) | 17.6 | 1.2% (grpmax 1.5%) | Pathogenic, 4★ | 0.25 |
| `chr7:117559590 ATCT>A` | c.1521_1523del (deletes CTT) | 17.6 | 1.2% (grpmax 1.5%) | Pathogenic, 4★ | 0.25 |

**How to read it.**
- **The cDNA and the VCF form give the same result.** The three deleted bases sit in a repeat
  (`ATC ATC TTT GG`), so the same deletion can be written at several positions. MissensExplorer
  aligns every insertion or deletion typed as HGVS to the left, the way variant callers write it,
  before annotating it, so CADD's score, gnomAD's frequency and ClinVar's 4★ record are all found.
- **The protein form is a different variant.** Deleting CTT (c.1521_1523del, the classic F508del) and
  deleting TTT (c.1522_1524del) both remove phenylalanine 508 from the protein: they are two DNA
  changes with the same protein change. A protein notation cannot say which one you mean. Ensembl
  maps it to the deletion of the codon itself, TTT, a rare variant with its own 1★ ClinVar record and
  no gnomAD frequency. The row's note says so:

  ```text
  protein notation: other DNA changes can give the same F508del; this is the one Ensembl maps
  (c.1522_1524del). Give the c. or genomic change to analyse a specific one
  ```

  **For insertions and deletions, give the cDNA or genomic change**, never only the protein change.
- **In-frame changes are not scored by the missense model.** They are judged by CADD alone:
  ≥ 25.3 gives *Protein-altering in-frame (likely damaging)*, lower gives *Protein-altering in-frame*
  (uncertain). F508del has CADD 17.6, so the tool stays uncertain. Yet it is the most common
  cause of cystic fibrosis, classified Pathogenic with 4★ (practice guideline). The rule is
  deliberately cautious, and here ClinVar is the stronger evidence.
- **A pathogenic variant can be frequent.** F508del has grpmax 1.5%, so the tool flags it as a
  *BS1 candidate*, because recessive carriers are healthy. That is why the frequency rule's default is
  5% (BA1): with the stricter 1% cut-off (`--common-af 0.01`) the same variant becomes:

  ```text
  Likely benign (common in population) | common in gnomAD: grpmax 1.5% >= 1% (protein-level call:
  Protein-altering in-frame); frequent variants can still cause recessive or founder disease
  ```

  Keep the 5% default unless you analyse a dominant condition, where a 1% frequency really is too
  high.

---

## 4. Common variants and the frequency rule

```text
TP53 P72R
BRCA2 N372H
MSH6 G39E
HFE C282Y
HFE H63D
```

![Common variants: three BA1 benign, two on ClinGen's exception list](images/ex-frequency-table.png)

| Variant | grpmax | Prediction | ACMG | ClinVar |
|---|---|---|---|---|
| TP53 P72R | 75% | Likely benign | BP4_Moderate −2, **BA1** | Benign, 3★ |
| BRCA2 N372H | 36% | Likely benign | BP4_Moderate −3, **BA1** | Benign, 3★ |
| MSH6 G39E | 28% | Likely benign | BP4_Moderate −2, **BA1** | Benign, 3★ |
| HFE C282Y | 7.1% | **Likely damaging** | PP3_Moderate +3 (**BA1 exception**) | Pathogenic / low penetrance, 2★ |
| HFE H63D | 15% | Likely benign (model) | BP4_Supporting −1 (**BA1 exception**) | Conflicting, 1★ |

**How to read it.**
- **BA1 is stand-alone evidence**: a variant this common in any main ancestry group cannot cause a
  rare, highly penetrant disease. The first three are benign on frequency alone, and the predictors
  agree (BP4).
- **HFE C282Y and H63D are frequent but disease-associated**: they cause hereditary
  haemochromatosis in homozygotes or compound heterozygotes, with low penetrance. ClinGen keeps them
  on its **BA1 exception list**, so the tool never calls them benign for being common. Each then
  keeps its protein-level call:
  - **C282Y** breaks a disulfide bond in the Ig-like domain (the residue is a *key site*) and the
    model scores it 0.98: *Likely damaging*.

    ![HFE C282Y: a key disulfide-bond cysteine; PP3_Moderate; frequent but on the exception list](images/ex-hfe-detail.png)

  - **H63D** has mild predictor scores (model 0.24): *Likely benign* with BP4_Supporting. That fits
    its very low penetrance; on its own it rarely causes disease.
- **The score with frequency** ranks C282Y at only 0.21, because it is frequent. Ranking puts rare
  variants first, which suits dominant disease. For recessive conditions, look at the
  prediction and the zygosity, not only the ranking.

---

## 5. Uncertain missense variants

```text
PALB2 L939W
CHEK2 I157T
```

![PALB2 L939W: REVEL pulls towards benign, the others towards damaging](images/ex-palb2-detail.png)

| | PALB2 L939W | CHEK2 I157T |
|---|---|---|
| Model score | 0.55 | 0.46 |
| Prediction | Uncertain (intermediate scores) | Uncertain (intermediate scores) |
| Contributions | REVEL −0.5, CADD +0.4, AlphaMissense +0.2 | AlphaMissense −0.5, REVEL +0.4, popEVE −0.3 |
| PP3/BP4 | none (indeterminate, 0 points) | none (indeterminate, 0 points) |
| grpmax | 0.21% | 0.53% |
| ClinVar | Conflicting, 1★ | Conflicting; risk factor, 1★ |

**How to read it.**
- *Uncertain* is an answer, not a failure. The predictors disagree (REVEL 0.36 against AlphaMissense
  0.57 and CADD 26.5 for L939W), and the model score lands between the cut-offs. The tool then gives
  no PP3/BP4 points at all, rather than guessing.
- The *Why* chart shows **which predictor disagrees**, which is where to start: for L939W, REVEL
  is the one that holds the score down.
- **CHEK2 I157T** is a known *low-penetrance* risk allele: it raises cancer risk modestly. Variants of
  this kind often look intermediate to predictors, and ClinVar's conflicting entries reflect the
  same ambiguity. A binary pathogenic/benign label does not describe them well.
- Both are present in gnomAD at 0.2–0.5%, so PM2 does not apply. Whether that frequency argues
  against pathogenicity (BS1) depends on the disease's prevalence and penetrance.

---

## 6. Legacy protein numbering: `MUTYH G396D`

```text
MUTYH G396D
```

![MUTYH: the legacy G396D is reported as G368D on the MANE transcript](images/ex-mutyh-detail.png)

**How to read it.**
- G396D is one of the two common pathogenic MUTYH variants, under its historical name. On today's
  reference transcript (MANE Select) the same residue is **368**, so the result says **p.Gly368Asp
  (G368D)**, c.1103G>A. Ensembl found a transcript on which residue 396 is a glycine, mapped the
  change to the genome, and the tool reports it on the MANE transcript.
- The row says so in its notes, so the change of numbering is never silent:

  ```text
  protein change given as p.Gly396Asp (another isoform's numbering); on the reported transcript it is G368D
  ```

- **Always check the reported HGVS** against your source when numbers come from older literature.
  If only the number differs, as here, the variant is the same; only the reference transcript changed.
  If the amino acids differ too, the note ends in *check the input*: the change you typed exists only
  on another isoform, and on the reported transcript the DNA change means something else (see
  [inputs that cannot be analysed](Examples-Typed-Variants#9-inputs-that-cannot-be-analysed)).
- The note *UniProt canonical numbering differs from this transcript* explains why the protein
  context (domains, AlphaFold) is missing: the tool does not place features when the numbering
  cannot be matched safely.
- The call is *Likely damaging* (model 0.99, PP3_Strong +4). MUTYH-associated polyposis is
  recessive, so as with HFE, a heterozygous carrier is not affected.
