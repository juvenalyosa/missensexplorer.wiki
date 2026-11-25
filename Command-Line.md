# Command line

The `missensexplorer` command runs the same pipeline as the apps and prints the results as a
table in the terminal. It can also write reports. Use it for batches, servers and pipelines.

```bash
missensexplorer [options] [variants ...]
missensexplorer gui          # open the desktop app
missensexplorer web          # open the web app (http://localhost:8501)
missensexplorer cache        # print where the cache is (also: missensexplorer cache path)
missensexplorer cache clear  # empty the cache
```

## Typed variants

Pass variants as arguments. Quote each one that contains spaces:

```bash
missensexplorer "BRAF V600E" "TP53: R175H, R248Q" rs28934578
```

```text
MissensExplorer · GRCh38 · 4 input(s) · 6 protein-level result(s) · 6 likely damaging · 8.9 s
┏━━━━━━━━━━━━━┳━━━━━━┳━━━━━━━━┳━━━━━━━━━━━━━━━━━┳━━━━━━┳━━━━━━━┳━━━━━━┳━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
┃ Input       ┃ Gene ┃ Change ┃ Prediction      ┃ AM   ┃ REVEL ┃ CADD ┃ ClinVar                        ┃
┡━━━━━━━━━━━━━╇━━━━━━╇━━━━━━━━╇━━━━━━━━━━━━━━━━━╇━━━━━━╇━━━━━━━╇━━━━━━╇━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┩
│ BRAF V600E  │ BRAF │ V600E  │ Likely damaging │ 0.99 │ 0.93  │ 29.8 │ Conflicting classifications of │
│             │      │        │                 │      │       │      │ pathogenicity ★                │
│ TP53: R175H │ TP53 │ R175H  │ Likely damaging │ 0.99 │ 0.92  │ 25.9 │ Pathogenic ★★★                 │
│ TP53 R248Q  │ TP53 │ R248Q  │ Likely damaging │ 1.00 │ 0.93  │ 28.4 │ Pathogenic ★★★                 │
│ rs28934578  │ TP53 │ R175H  │ Likely damaging │ 0.99 │ 0.92  │ 25.9 │ Pathogenic ★★★                 │
│ rs28934578  │ TP53 │ R175P  │ Likely damaging │ 0.99 │ 0.97  │ 29.4 │                                │
│ rs28934578  │ TP53 │ R175L  │ Likely damaging │ 0.99 │ 0.96  │ 28.0 │ Likely pathogenic ★★★          │
└─────────────┴──────┴────────┴─────────────────┴──────┴───────┴──────┴────────────────────────────────┘
MissensExplorer 2.3.0 · Ensembl VEP REST, release 116 · GRCh38
```

The rsID gives three rows, because dbSNP's rs28934578 has three alternate alleles.

Other ways to give variants:

```bash
missensexplorer --gene TP53 R175H R248Q c.524G>A     # bare changes in one gene
missensexplorer - < variants.txt                     # read variants from standard input
cat variants.txt | missensexplorer -                 # the same, from a pipe
```

## A detail card per variant

When there are at most four results, each one also gets a card with its full evidence.
`--details` prints the cards for every result, however many there are:

```bash
missensexplorer "BRAF V600E"
```

```text
╭─────────────────────────────────── BRAF p.Val600Glu · BRAF V600E ────────────────────────────────────╮
│ Prediction: model score 0.99 (REVEL +2.3, AlphaMissense +1.5, CADD +0.7); 4 damaging / 0 benign      │
│ predictors | AlphaMissense 0.99 (likely pathogenic); REVEL 0.93; CADD 29.8; EVE Pathogenic; SIFT     │
│ deleterious low confidence; PolyPhen probably damaging                                               │
│ Score with frequency: 1.00 (model score and gnomAD frequency together; for ranking, not ACMG         │
│ evidence)                                                                                            │
│ ACMG criteria: PP3_Strong +4, PM5 +2                                                                 │
│ ACMG PP3/BP4: PP3_Strong (model 0.994)                                                               │
│ ACMG PS1/PM5: PM5 (p.Val600Gly: Pathogenic, 3★, VCV000040389; p.Val600Leu: Pathogenic, 2★,           │
│ VCV000376289; and 2 more)                                                                            │
│ ACMG PM2: depends on the disease (present in gnomAD; compare with its maximum credible frequency)    │
│ Population frequency: rare (grpmax 0.0012%)                                                          │
│ Protein: Serine/threonine-protein kinase B-raf                                                       │
│ Sequence: GDFGLAT[V>E]KSRWSGS                                                                        │
│ Mutant protein: ok                                                                                   │
│ Physico-chemistry: charge +0 -> -1; large hydropathy shift (more polar)                              │
│ Grantham: 121 (moderately radical); BLOSUM62 -2                                                      │
│ Region: Domain: Protein kinase (457-717)                                                             │
│ AlphaFold pLDDT: 49.1 (very low (likely disordered))                                                 │
│ …                                                                                                    │
│ ClinVar: Conflicting classifications of pathogenicity                                                │
│ ClinVar review: criteria provided, conflicting classifications                                       │
│ Conditions: BRAF-related glioma susceptibility; Vascular malformation; Cardiovascular phenotype; not │
│ provided; RASopathy                                                                                  │
│ Oncogenicity: Oncogenic                                                                              │
│ Transcript: ENST00000646891                                                                          │
│ HGVS: c.1799T>A                                                                                      │
╰──────────────────────────────────────────────────────────────────────────────────────────────────────╯
```

## Files and reports

```bash
missensexplorer -f examples/example.vcf -o report.xlsx -o report.csv -o report.json --fasta proteins.fa
```

```text
MissensExplorer · GRCh38 · 8 input(s) · 7 protein-level result(s) · 5 likely damaging · 0.1 s
1 variant(s) have no coding/splice consequence (use --all to list them).
┏━━━━━━━━━━━━━━━━━━━━┳━━━━━━┳━━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━┳━━━━━━┳━━━━━━━┳━━━━━━┳━━━━━━━━━━━━━━━━━━━━┓
┃ Input              ┃ Gene ┃ Change  ┃ Prediction          ┃ AM   ┃ REVEL ┃ CADD ┃ ClinVar            ┃
┡━━━━━━━━━━━━━━━━━━━━╇━━━━━━╇━━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━╇━━━━━━╇━━━━━━━╇━━━━━━╇━━━━━━━━━━━━━━━━━━━━┩
│ chr7:140753336 A>T │ BRAF │ V600E   │ Likely damaging     │ 0.99 │ 0.93  │ 29.8 │ Conflicting        │
│                    │      │         │                     │      │       │      │ classifications of │
│                    │      │         │                     │      │       │      │ pathogenicity ★    │
│ chr17:7675088 C>T  │ TP53 │ R175H   │ Likely damaging     │ 0.99 │ 0.92  │ 25.9 │ Pathogenic ★★★     │
│ chr12:25245350 C>T │ KRAS │ G12D    │ Likely damaging     │ 1.00 │ 0.88  │ 27.5 │ Pathogenic/Likely  │
│                    │      │         │                     │      │       │      │ pathogenic ★★      │
│ chr7:117559590     │ CFTR │ F508del │ Protein-altering    │      │       │ 17.6 │ Pathogenic ★★★★    │
│ ATCT>A             │      │         │ in-frame            │      │       │      │                    │
│ chr17:7676154 G>C  │ TP53 │ P72R    │ Likely benign       │ 0.07 │ 0.37  │ 12.9 │ Benign ★★★         │
│ chr17:7673802 C>T  │ TP53 │ R273H   │ Likely damaging     │ 0.99 │ 0.87  │ 24.4 │ Pathogenic ★★★     │
│ chr17:7673802 C>A  │ TP53 │ R273L   │ Likely damaging     │ 1.00 │ 0.92  │ 25.5 │ Pathogenic ★★      │
└────────────────────┴──────┴─────────┴─────────────────────┴──────┴───────┴──────┴────────────────────┘
MissensExplorer 2.3.0 · Ensembl VEP REST, release 116 · GRCh38
Saved report.xlsx (7 rows)
Saved report.csv (7 rows)
Saved report.json (7 rows)
Saved proteins.fa (7 mutant sequences)
```

`-o` can be repeated; the format follows the extension (`.xlsx`, `.csv`, `.tsv`, `.json`). See
[Exporting results](Exporting-Results) for what each file contains. `-q` hides the terminal table (and
the list of inputs not analysed), which is useful in scripts.

Typical runs on real data:

```bash
# an exome, only some genes, one sample, PASS calls only
missensexplorer -f patient.vcf.gz --genes TP53,BRCA1,BRCA2 --sample PATIENT_01 --pass-only -o report.xlsx

# a hg19 file whose header does not say so
missensexplorer -f old_panel.vcf --assembly GRCh37 -o report.xlsx

# a spreadsheet of variants, quiet, CSV only
missensexplorer -f variants.xlsx -q -o results.csv
```

## All options

| Option | Effect |
|---|---|
| `variants …` | variants as text; `-` reads them from standard input |
| `-f`, `--file FILE` | VCF, VCF.gz, CSV, TSV, XLSX or TXT input; repeatable |
| `-g`, `--gene GENE` | default gene for bare changes such as `V600E` or `c.1799T>A` |
| `--genes GENES` | comma-separated genes: only report variants in these genes (filters VCFs locally first) |
| `--sample SAMPLE` | VCF sample to report (default: all carriers) |
| `--pass-only` | VCF: keep only `FILTER=PASS` records |
| `-a`, `--assembly {auto,GRCh38,GRCh37}` | genome build for coordinates (default: detect) |
| `--all` | also report non-coding consequences (intronic, UTR, intergenic) |
| `--no-predictors` | skip AlphaMissense, REVEL, CADD, EVE and SpliceAI (faster) |
| `--no-protein-context` | skip UniProt and AlphaFold |
| `--vep {rest,local}` | the public Ensembl REST API (default) or VEP on this computer |
| `--vep-cmd CMD` | local VEP command (default: `$MISSENSEXPLORER_VEP` or `vep --cache --offline`) |
| `--vep-args ARGS` | extra local VEP arguments, such as plugin data files (default: `$MISSENSEXPLORER_VEP_ARGS`) |
| `--offline` | never use the internet (needs `--vep local`; skips ClinVar, UniProt and AlphaFold) |
| `--common-af AF` | gnomAD grpmax at which damaging/uncertain calls become benign (default `0.05` = BA1; `0` turns it off) |
| `--acmg-source {model,revel}` | score for PP3/BP4: the model with its own ClinGen-method calibration (default), or REVEL with ClinGen's published thresholds |
| `--no-gnomad-check` | do not ask gnomAD about variants without a frequency in Ensembl's data (faster; PM2 not assessed) |
| `--somatic` | add [somatic oncogenicity points](Somatic-Oncogenicity) and CIViC clinical evidence for tumour variants |
| `-o`, `--output FILE` | write results (`.csv`, `.tsv`, `.xlsx`, `.json`); repeatable |
| `--fasta FILE` | write wild-type and mutant protein sequences |
| `--details` | print a detail card for every variant |
| `-w`, `--workers N` | parallel API requests (default 4) |
| `--no-cache` | do not use the local response cache |
| `-q`, `--quiet` | no terminal table |
| `-v`, `--verbose` | more messages (useful when something fails) |
| `--version` | print the version |

## Environment variables

| Variable | Effect |
|---|---|
| `MISSENSEXPLORER_CACHE` | folder of the response cache (default `~/.cache/missensexplorer`, or `$XDG_CACHE_HOME/missensexplorer`) |
| `MISSENSEXPLORER_VEP` | default local VEP command for `--vep local` |
| `MISSENSEXPLORER_VEP_ARGS` | default extra arguments for local VEP |
| `NO_COLOR` | plain terminal output, without colours |

## Errors and exit status

Inputs that cannot be read or mapped are listed after the table, with the reason:

```text
1 input(s) could not be analysed:
  - BRAFF V600E (text): unknown gene or transcript symbol
```

They also go to the *Not analysed* sheet of an Excel report and to `errors` in JSON. If a web
service fails, the run still finishes, and the warning is printed and recorded in the report's
run information. Run the same command again to fetch only what is missing.

| Exit status | Meaning |
|---|---|
| 0 | the run finished (even if some inputs could not be analysed) |
| 1 | no input was given; the help is printed |
| 2 | an input file does not exist, `--offline` was used without `--vep local`, or the run failed |
