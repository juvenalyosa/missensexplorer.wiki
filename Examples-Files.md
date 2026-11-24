# Worked examples: files

These examples use files instead of typed variants. The files are in this wiki's
[`examples`](https://github.com/juvenalyosa/missensexplorer/wiki/Examples-Files#the-example-files)
folder, or in the repository's `examples/` folder. All results are from MissensExplorer 2.3 on GRCh38.

See also: [typed inputs](Examples-Typed-Variants) and [kinds of variants](Examples-Variant-Types).

---

## 1. A single-sample VCF: `examples/example.vcf`

```bash
missensexplorer -f examples/example.vcf -o report.xlsx
```

The file has eight records for one sample, `PATIENT_01`:

```text
#CHROM  POS        REF   ALT  FILTER  PATIENT_01
chr7    140753336  A     T    PASS    0/1
chr17   7675088    C     T    PASS    1/1
chr12   25245350   C     T    PASS    0/1
chr7    117559590  ATCT  A    PASS    0/1
chr17   7676154    G     C    PASS    0/1
chr17   43063930   C     T    PASS    0/0
chr17   7673802    C     T,A  PASS    1/2
chr1    1000000    G     A    PASS    0/1
```

| Input | Gene | Change | Prediction | ACMG | ClinVar | Zygosity |
|---|---|---|---|---|---|---|
| chr7:140753336 A>T | BRAF | V600E | Likely damaging | PP3_Strong +4, PM5 +2 | Conflicting, 1★ | heterozygous (0/1) |
| chr17:7675088 C>T | TP53 | R175H | Likely damaging | PP3_Strong +4, PM5 +2 | Pathogenic, 3★ | **homozygous (1/1)** |
| chr12:25245350 C>T | KRAS | G12D | Likely damaging | PP3_Strong +4, PM5 +2 | Pathogenic/Likely pathogenic, 2★ | heterozygous (0/1) |
| chr7:117559590 ATCT>A | CFTR | F508del | Protein-altering in-frame | — | Pathogenic, 4★ | heterozygous (0/1) |
| chr17:7676154 G>C | TP53 | P72R | Likely benign | BP4_Moderate −2, BA1 | Benign, 3★ | heterozygous (0/1) |
| chr17:7673802 C>T | TP53 | R273H | Likely damaging | PP3_Moderate +3, PM5 +2 | Pathogenic, 3★ | heterozygous (**1/2**) |
| chr17:7673802 C>A | TP53 | R273L | Likely damaging | PP3_Strong +4, PM5 +2 | Pathogenic, 2★ | heterozygous (**1/2**) |

![The VCF results scrolled right: ClinVar, gnomAD and zygosity](images/gui-vcf-zygosity.png)

**How to read it.**
- **8 records, 7 results.** Two records give no row, and the note next to the filters says why:
  *1 without coding/splice consequence* (chr1:1000000 is intergenic) and *1 not carried by the
  sample(s)* (chr17:43063930 has genotype `0/0`). A `0/0` genotype means the sample does not carry
  the variant (MissensExplorer 1.x wrongly reported such sites as homozygous variants).
- **The multi-allelic record** (`C>T,A` with genotype `1/2`) gives two rows, R273H and R273L, each
  heterozygous. Together they mean the sample carries one allele of each, both at residue 273.
- **Zygosity comes from `GT`.** TP53 R175H is homozygous (`1/1`) in this artificial example. In a
  real sample, a homozygous call at a cancer hotspot would suggest loss of heterozygosity in tumour
  DNA, or an artefact in germline DNA.
- **Rows keep the file's coordinates as input**, so you can trace every result back to its VCF line.

---

## 2. A family VCF: three samples

[`family.vcf`](https://raw.githubusercontent.com/wiki/juvenalyosa/missensexplorer/examples/family.vcf)
is a small artificial trio: a proband and both parents.

```text
#CHROM  POS        REF   ALT  QUAL  FILTER   PROBAND  MOTHER  FATHER
chr6    26092913   G     A    60    PASS     0/1      0/1     0/0
chr7    117559590  ATCT  A    60    PASS     0/1      0/1     0/0
chr7    117587806  G     A    60    PASS     0/1      0/0     0/1
chr12   25227341   T     A    18    LowQual  0/1      0/0     0/0
chr17   7676154    G     C    60    PASS     1/1      0/1     0/1
```

### All carriers

Add the file and leave **Sample** on *All carriers*:

![The family VCF loaded: the Sample menu lists the three samples](images/ex-family-files.png)

![All carriers: who carries each variant](images/ex-family-carriers.png)

With several samples, the **Zygosity** column lists the carriers of each variant, and a warning
explains it: *Multi-sample VCF (3 samples): carriers listed per variant. Choose one sample to get
its zygosity.*

**How to read it: the inheritance is in the carriers column.**
- **CFTR F508del** comes from the mother and **CFTR G551D** from the father: the proband is
  **compound heterozygous** for two pathogenic CFTR variants (ClinVar 4★ each), the genetic
  pattern of cystic fibrosis. Each parent is a healthy carrier of one.
- **HFE C282Y**: the proband and the mother are heterozygous carriers. Haemochromatosis needs two
  copies, so a single C282Y does not explain disease.
- **TP53 P72R**: the proband is homozygous, each parent heterozygous. It is a common benign
  polymorphism (BA1), so it is irrelevant here.
- **KRAS Q61H**: only the proband carries it (a *de novo* pattern), but its FILTER is `LowQual`
  (QUAL 18). A de novo call with low quality is more often a sequencing artefact than a real
  variant. Confirm it before you interpret it.

### One sample, PASS calls only

Choose **PROBAND** in the Sample menu and turn on **FILTER = PASS only**
(command line: `--sample PROBAND --pass-only`):

```bash
missensexplorer -f family.vcf --sample PROBAND --pass-only
```

![The proband's PASS calls, with zygosity](images/ex-family-proband-table.png)

- The low-quality KRAS call is gone: 5 records, 4 results. The note next to the filters says why:

  ![1 record dropped by the FILTER = PASS option](images/ex-family-proband-skipped.png)

- Each row now has the proband's own **zygosity** and genotype, and the Excel export a *Sample*
  column.
- Choosing **MOTHER** instead gives 3 results: the two variants she does not carry (`0/0`) are
  skipped as *not carried by the sample*.

### Only the genes you care about

`--genes CFTR` (desktop: *Only these genes*) keeps only the CFTR variants: 2 results, and the other
3 records are counted as *outside the selected genes*. For an exome, this filter is applied on your
computer before anything is sent, so it is also the fastest way to analyse a gene panel.

---

## 3. A spreadsheet of genes and changes: CSV or Excel

[`variants.csv`](https://raw.githubusercontent.com/wiki/juvenalyosa/missensexplorer/examples/variants.csv)
(the same table as
[`variants.xlsx`](https://raw.githubusercontent.com/wiki/juvenalyosa/missensexplorer/examples/variants.xlsx)):

```csv
gene,mutation
BRCA1,c.5096G>A
BRCA2,D2723H
PALB2,L939W
CHEK2,I157T
TP53,R213*
```

```bash
missensexplorer -f variants.csv -o variants_results.xlsx
```

![Results of the CSV: three damaging, two uncertain](images/ex-csv-table.png)

**How to read it.**
- The `mutation` column can mix cDNA (`c.5096G>A`), protein (`D2723H`) and stop (`R213*`) notations.
  The `gene` column tells the tool which gene each one belongs to. Column names are matched without
  regard to case, and `variant`, `hgvs`, `mutation` or `rsid` all work.
- The Excel file gives exactly the same results: only the first sheet is read.
- This is a realistic hereditary breast-cancer panel. Sorted by **With frequency**, BRCA2 D2723H
  (1.00) and BRCA1 R1699Q (0.97) come first, then the two uncertain and more frequent variants,
  PALB2 L939W (0.13; grpmax 0.21%) and CHEK2 I157T (0.05; grpmax 0.53%). TP53 R213* has no value:
  the score with frequency is computed for missense variants only, and a truncating variant is
  already called *Loss of function*. The [kinds of variants](Examples-Variant-Types#5-uncertain-missense-variants)
  page discusses the two uncertain ones.

---

## 4. A table of genomic coordinates: TSV

[`coordinates.tsv`](https://raw.githubusercontent.com/wiki/juvenalyosa/missensexplorer/examples/coordinates.tsv):

```text
chrom  pos        ref   alt
7      140753336  A     T
17     7675088    C     T
12     25245350   C     T
7      117559590  ATCT  A
```

```bash
missensexplorer -f coordinates.tsv
```

| Input | Gene | Change | Prediction | ACMG | ClinVar |
|---|---|---|---|---|---|
| 7:140753336 A>T | BRAF | V600E | Likely damaging | PP3_Strong +4, PM5 +2 | Conflicting, 1★ |
| 17:7675088 C>T | TP53 | R175H | Likely damaging | PP3_Strong +4, PM5 +2 | Pathogenic, 3★ |
| 12:25245350 C>T | KRAS | G12D | Likely damaging | PP3_Strong +4, PM5 +2 | Pathogenic/Likely pathogenic, 2★ |
| 7:117559590 ATCT>A | CFTR | F508del | Protein-altering in-frame | — | Pathogenic, 4★ |

**How to read it.**
- A table with `chrom`, `pos`, `ref` and `alt` columns is read like a VCF without genotypes: no
  zygosity, no FILTER.
- The genome build is detected from the REF bases (here GRCh38), as for a VCF without a build in
  its header.
- Coordinates are the most reliable way to give insertions and deletions: CFTR F508del gets its
  CADD score, its gnomAD frequency and ClinVar's 4★ record (compare with the protein spelling in
  [kinds of variants](Examples-Variant-Types#3-an-in-frame-deletion-written-three-ways-cftr-f508del)).

---

## 5. A text file: `examples/mutations.txt`

```text
# One or more variants per line. Lines starting with # are ignored.
BRAF V600E
TP53: R175H, R248Q, R273H
KRAS:p.G12D
BRCA1:c.5096G>A
NM_000059.4(BRCA2):c.8167G>C
chr17:7675088 C>T
rs113488022
CFTR p.Phe508del
```

```bash
missensexplorer -f examples/mutations.txt
```

A TXT file is read exactly like typed text: **10 inputs, 12 results**. `TP53: R175H, R248Q, R273H`
is three inputs, and `rs113488022` gives three alleles (V600E, V600A, V600G). The results are those
of [typed inputs](Examples-Typed-Variants).

Notice that `chr17:7675088 C>T` and `TP53 R175H` give the same row twice: they are the same variant.
MissensExplorer does not merge duplicates, so that each input can be traced to its result.

---

## The example files

| File | Contents | Where |
|---|---|---|
| `example.vcf` | one sample, 8 records (multi-allelic, `0/0`, intergenic) | repository: [`examples/`](https://github.com/juvenalyosa/missensexplorer/tree/main/examples) |
| `mutations.txt` | typed formats, one per line | repository: [`examples/`](https://github.com/juvenalyosa/missensexplorer/tree/main/examples) |
| `family.vcf` | trio, 5 records, one `LowQual` call | [download](https://raw.githubusercontent.com/wiki/juvenalyosa/missensexplorer/examples/family.vcf) |
| `variants.csv` | `gene`, `mutation` columns | [download](https://raw.githubusercontent.com/wiki/juvenalyosa/missensexplorer/examples/variants.csv) |
| `variants.xlsx` | the same, as Excel | [download](https://raw.githubusercontent.com/wiki/juvenalyosa/missensexplorer/examples/variants.xlsx) |
| `coordinates.tsv` | `chrom`, `pos`, `ref`, `alt` columns | [download](https://raw.githubusercontent.com/wiki/juvenalyosa/missensexplorer/examples/coordinates.tsv) |

All example data are artificial combinations of real, public variants. They are not patient data.
