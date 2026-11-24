# Python API

Use MissensExplorer from your own code, for example in a Jupyter notebook or a pipeline. The
results come back as a pandas DataFrame with the same columns as the reports.

## The shortest way

```python
from missensexplorer import predict_text

df = predict_text("BRAF V600E\nTP53 R175H")
df[["gene", "protein_change", "prediction", "effect_score"]]
```

`predict_text(text, **options)` returns only the results table. Keyword arguments are the
[options](#options) below, for example `predict_text("R175H", default_gene="TP53")`.

## The full result

```python
from missensexplorer import predict, PredictOptions

res = predict(
    text="BRAF V600E\nTP53: R175H, P72R\nBRAFF V600E",
    files=["patient.vcf.gz"],                       # optional
    options=PredictOptions(genes=["TP53", "BRAF"]), # optional
)

cols = ["input", "gene", "protein_change", "prediction", "effect_score", "acmg_codes"]
print(res.table[cols].to_string(index=False))
print(res.errors.to_string(index=False))
```

Output (text input only):

```text
      input gene protein_change      prediction  effect_score                                acmg_codes
 BRAF V600E BRAF          V600E Likely damaging          0.99                     PP3_Strong +4, PM5 +2
TP53: R175H TP53          R175H Likely damaging          0.98                     PP3_Strong +4, PM5 +2
  TP53 P72R TP53           P72R   Likely benign          0.05 BP4_Moderate -2, BA1 (stand-alone benign)

      input source                             error
BRAFF V600E   text unknown gene or transcript symbol
```

### `predict(text="", files=(), options=None, progress=None)`

| Argument | Meaning |
|---|---|
| `text` | variants as free text, one or more per line (see [Input formats](Input-Formats)) |
| `files` | input files: paths, or `(name, bytes)` pairs for data already in memory (`bytes=None` reads the file from disk) |
| `options` | a `PredictOptions` (defaults if omitted) |
| `progress` | a function called as `progress(stage, done, total)` while the run advances |

A web service that fails does not raise an exception: the affected rows say so in `notes`, and
the failure is listed in `res.warnings` and `res.sources`.

### What `predict` returns: `PredictionResult`

| Attribute | Content |
|---|---|
| `table` | pandas DataFrame, one row per variant and transcript; columns in [Understanding the results](Understanding-the-Results#column-reference) |
| `errors` | DataFrame of the inputs not analysed: `input`, `source`, `error` |
| `assembly` | genome build used: `GRCh38` or `GRCh37` |
| `warnings` | messages for the user: genome build, failed services, multi-sample VCF… |
| `stats` | counts: inputs, rows, likely damaging, errors, seconds, VCF records skipped… |
| `sequences` | row index → `{"wt", "mut", "header", "note"}` protein sequences |
| `alphafold` | UniProt accession → AlphaFold entry (model ID, PDB URL) |
| `uniprot` | UniProt accession → the UniProt entry used for the protein context |
| `run` | provenance: tool version, Ensembl release, options, input files with SHA-256, sources, model version |
| `sources` | data source → `ok`, `failed: …` or `skipped: …` |

## Options

`PredictOptions` has the same settings as the apps and the command line:

| Field | Default | Meaning |
|---|---|---|
| `assembly` | `"auto"` | `"auto"`, `"GRCh38"` or `"GRCh37"` |
| `default_gene` | `None` | gene for bare changes such as `"V600E"` |
| `genes` | `None` | keep only variants in these genes, e.g. `["TP53", "BRCA1"]` |
| `sample` | `None` | VCF sample to report (default: all carriers) |
| `pass_only` | `False` | VCF: keep `FILTER=PASS` records only |
| `include_noncoding` | `False` | also report intronic, UTR and intergenic consequences |
| `predictors` | `True` | AlphaMissense, REVEL, CADD, EVE, SpliceAI |
| `protein_context` | `True` | UniProt features and AlphaFold pLDDT |
| `clinvar` | `True` | ClinVar classification of the exact allele, and PS1/PM5 |
| `sequences` | `True` | wild-type and mutant protein sequences |
| `vep` | `"rest"` | `"rest"` (public Ensembl API) or `"local"` (VEP on this computer) |
| `vep_command` | `None` | local VEP command (default: `$MISSENSEXPLORER_VEP` or `vep --cache --offline`) |
| `vep_args` | `None` | extra local VEP arguments, such as plugin data files |
| `offline` | `False` | never use the internet (local VEP only) |
| `common_af` | `0.05` | gnomAD grpmax at which damaging/uncertain calls become benign; `None` turns the rule off |
| `acmg_source` | `"model"` | PP3/BP4 from `"model"` or `"revel"` |
| `gnomad_check` | `True` | ask gnomAD about variants Ensembl gives no frequency (needed for PM2) |
| `workers` | `4` | parallel requests |
| `cache` | `True` | use the on-disk response cache |
| `cache_path` | `None` | cache file (default: the cache directory) |

## Saving and printing

```python
from missensexplorer.report import write, to_fasta, run_info, print_result

write(res, "report.xlsx")        # .xlsx, .csv, .tsv, .json or .fasta — chosen by the extension
fasta = to_fasta(res)            # wild-type and mutant sequences as FASTA text
info = run_info(res)             # provenance as a two-column DataFrame (item, value)
print_result(res)                # the terminal table and detail cards
```

## Examples

**Rank a sample's variants.** Keep the protein-altering results and sort them by the score with
frequency, which brings rare variants with high model scores to the top:

```python
res = predict(files=["patient.vcf.gz"], options=PredictOptions(genes=["BRCA1", "BRCA2", "PALB2"]))
t = res.table
ranked = t[t["effect_score"].notna()].sort_values("score_with_frequency", ascending=False)
ranked[["gene", "protein_change", "prediction", "acmg_codes", "gnomad_popmax_af", "zygosity"]].head(20)
```

**Variants with strong computational evidence and no common frequency:**

```python
strong = t[t["acmg_pp3_bp4"].str.startswith("PP3_Strong", na=False)
           & ~t["population_frequency"].str.startswith("common", na=False)]
```

**A progress bar in a notebook:**

```python
from tqdm.auto import tqdm

bar = tqdm(total=1)
def progress(stage, done, total):
    bar.set_description(stage)
    bar.total = max(total, 1)
    bar.n = done
    bar.refresh()

res = predict(text=open("variants.txt").read(), progress=progress)
```

**Data already in memory** (for example an upload in a web service):

```python
res = predict(files=[("upload.vcf", vcf_bytes)])
```
