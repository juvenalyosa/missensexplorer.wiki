# Input formats

You can type variants, upload files, or both in the same run. Every interface (desktop, web,
command line, Python) accepts the same formats.

## Typed variants

Write one or more variants per line. Separate several variants on one line with commas or
semicolons. Lines that start with `#` are ignored.

| You write | Meaning |
|---|---|
| `BRAF V600E` · `BRAF:p.Val600Glu` · `KRAS p.G12D` | protein change in a gene (one- or three-letter amino acids) |
| `TP53: R175H, R248Q, R273H` | several changes in the same gene |
| `TP53 R213*` · `TP53 R213X` · `TP53 p.Arg213Ter` | stop-gained (nonsense) |
| `V600E` with a *Default gene* (`--gene BRAF`) | bare protein change |
| `BRCA1:c.5096G>A` · `NM_004333.6(BRAF):c.1799T>A` · `ENST00000269305:c.524G>A` | cDNA HGVS, on a gene, a RefSeq or an Ensembl transcript |
| `chr7:140753336 A>T` · `7-140753336-A-T` · `7 140753336 A T` | genomic position, reference and alternate allele |
| `NC_000007.14:g.140753336A>T` | genomic HGVS |
| `rs113488022` | dbSNP identifier (every alternate allele is reported) |
| `CFTR p.Phe508del` · `chr7:117559590 ATCT>A` | in-frame insertions and deletions |
| lines copied from a VCF (tab-separated) | genomic variants, as in a VCF file |

A protein change such as `BRAF V600E` is sent to Ensembl, which resolves it on the gene's
transcripts; the result is reported on the MANE Select transcript when there is one. Three things
follow from that, and each is explained in the row's notes:

- **Several nucleotide changes, several rows.** When more than one nucleotide change produces the
  protein change (`KRAS Q61H`: CAA to CAC or CAT), each is reported as its own row.
- **Another numbering.** A change written in an older or another isoform's numbering is reported at
  its position on the MANE transcript (`MUTYH G396D` becomes G368D). If the amino acids differ too,
  the note asks you to check the input.
- **Insertions and deletions.** A protein notation does not say which DNA change you mean
  (`CFTR p.Phe508del` can come from deleting CTT or TTT). Give the cDNA or genomic change for indels.
  Those are aligned to the left before annotation, as in a VCF, so they get the same scores and
  database matches as the VCF record.

See [worked examples](Examples-Typed-Variants) for each case.

> **Examples.** Each format is shown with its real result in
> [Worked examples: typed variants](Examples-Typed-Variants) and [files](Examples-Files).

> **Tip.** The desktop app has an **Example** button that fills the box with a mix of all these
> formats, and a **?** button (*Help → Accepted formats*) with this list.

![Accepted formats dialog of the desktop app](images/gui-formats.png)

### Bare changes and the default gene

If you analyse many variants of one gene, set a *default gene* and type only the changes:

```
R175H
R248Q
c.524G>A
```

Desktop app: the **Default gene** box under the variants. Command line: `--gene TP53`. Python:
`PredictOptions(default_gene="TP53")`.

## Files

| Format | What MissensExplorer reads |
|---|---|
| **VCF / VCF.gz** | single- or multi-sample, multi-allelic, SNVs and indels; zygosity from `GT` |
| **CSV / TSV** | either `chrom`, `pos`, `ref`, `alt` columns, or a column of variants (`variant`, `hgvs`, `mutation`, `rsid`, …) with an optional `gene` column |
| **Excel (.xlsx)** | the same columns as CSV, on the first sheet |
| **TXT** | one variant per line, in any of the typed formats above |

Column names are matched without regard to case. For example, this CSV works:

```csv
gene,mutation
TP53,R175H
BRAF,V600E
KRAS,G12D
```

and so does this one:

```csv
chrom,pos,ref,alt
7,140753336,A,T
17,7675088,C,T
```

### VCF details

- **Samples.** By default every sample that carries the variant is listed (`carriers` column).
  Choose one sample with the **Sample** menu (desktop), `--sample NAME` (command line) or
  `PredictOptions(sample="NAME")`; the result then has `zygosity` and `genotype` columns.
- **Genotypes not carried** (`0/0`, `./.`) are skipped and counted in the run summary.
- **FILTER.** *FILTER = PASS only* (`--pass-only`) drops records that failed the caller's filters.
- **Symbolic alleles** (`<DEL>`, `<DUP>`, …) and breakends are skipped and counted.
- **Large files** are read as a stream, so they do not need to fit in memory. For exomes and
  genomes, restrict the analysis to the genes you care about with *Only these genes*
  (`--genes TP53,BRCA1,BRCA2`). The VCF is then filtered on your computer before anything is
  sent. For whole genomes, use [local VEP](Local-VEP-and-Offline-Mode).

## Genome build

The genome build (GRCh38/hg38 or GRCh37/hg19) is **detected automatically**:

1. from the VCF header (contig lengths or the reference name);
2. if the header says nothing, by checking the REF alleles against both builds.

The detected build is shown in the results header and stored in the run record. You can force
it: *Options → Genome build* (desktop), `--assembly GRCh37` (command line) or
`PredictOptions(assembly="GRCh37")`. Typed protein changes, cDNA HGVS and rsIDs do not depend on
the build.

## What is not analysed, and why

Inputs that cannot be read or mapped are listed separately with the reason, for example an
unknown gene symbol or a reference allele that does not match the genome. Desktop app: the
**N not analysed** button in the results header. Command line: printed after the table. Python:
`result.errors`.

![Inputs that could not be analysed, with the reason](images/gui-errors.png)

Variants that map only to non-coding regions (intronic, UTR, intergenic) are counted as *skipped*
unless you turn on *Include non-coding variants* (`--all`).
