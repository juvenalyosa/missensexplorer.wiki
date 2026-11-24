# Exporting results

Every interface can save the results in four formats. All of them carry the same 89 columns
(see the [column reference](Understanding-the-Results#column-reference)) and a record of how the
results were produced.

| Format | Best for | Contents |
|---|---|---|
| **Excel (.xlsx)** | reading, sharing, filtering | sheets *Summary*, *All columns*, *Not analysed* (when some inputs failed) and *Run info* |
| **CSV / TSV** | R, pandas, other tools | every column, one row per result |
| **JSON** | programs and archives | `run`, `assembly`, `warnings`, `stats`, `variants` (one object per result) and `errors` |
| **FASTA** | protein analysis | each protein's wild-type sequence once, then one mutant sequence per result |

## From the desktop app

Click **Export** (top right of the results) or use the *File* menu, then choose a format and a
file name. ⌘E / Ctrl+E saves Excel directly. The **Copy FASTA** button in the *Mutant protein*
tab copies the sequences of the selected variant only.

![The Export menu](images/gui-export-menu.png)

## From the web app

Use the download buttons under the results (see [Web app](Web-App)).

## From the command line

```bash
missensexplorer -f sample.vcf -o report.xlsx -o report.csv -o report.json --fasta proteins.fa
```

## From Python

```python
from missensexplorer.report import write, to_fasta
write(res, "report.xlsx")            # the format follows the extension
open("proteins.fa", "w").write(to_fasta(res))
```

## The Excel file

| Sheet | Contents |
|---|---|
| **Summary** | the 21 most useful columns with readable headers: Input, Sample, Zygosity, Gene, Protein change, HGVS p., Consequence, Prediction, Effect score, Score with frequency, AlphaMissense, REVEL, CADD, EVE, Grantham, pLDDT, Protein region, ClinVar, ClinVar review, gnomAD AF, dbSNP |
| **All columns** | every column, with the column names used by the CSV and JSON |
| **Not analysed** | the inputs that could not be read or mapped, with the reason (only when there are any) |
| **Run info** | provenance: tool version, start time, genome build, Ensembl release, every option, input files with size and SHA-256, the status of each data source, the missense model's version and training date, and the warnings |

## Provenance: reproducing a result

Each export records what is needed to know how a result was produced:

- the MissensExplorer version and the Python version;
- the Ensembl release (VEP answers are cached per release);
- every option used, such as the frequency cut-off and the PP3/BP4 source;
- the SHA-256 checksum of each input file, so you can prove which file was analysed;
- the status of each source (`ok`, `failed: …` or `skipped: …`);
- the missense model's version, training date, number of training variants and cut-offs.

In JSON these are under `run`:

```json
"sources": {"AlphaFold DB": "ok", "ClinVar": "ok", "Ensembl VEP + predictors": "ok",
            "Ensembl protein sequences": "ok", "UniProt": "ok"},
"missense_model": {"version": "2.3", "trained": "2026-11-23", "training_variants": 9218,
                   "cut_offs": [0.3, 0.76]}
```

## The FASTA file

```text
>WT|BRAF|ENSP00000493543
MAALSGGGGGGAEPGQALFNGDMEPEAGAGAGAAASSAADPAIPEEVWNIKQMIKLTQEH
…
>MUT|BRAF|V600E|ENSP00000493543|chr7:140753336 A>T|ok
…
```

The headers give the gene, the change, the Ensembl protein ID, your input and a note (`ok`, or
for example the truncation point). Sequences are wrapped at 60 residues.
