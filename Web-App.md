# Web app

The web app runs MissensExplorer in a browser. Use it to offer the tool to a lab from a shared
server, or when you cannot install Qt. It runs the same pipeline as the desktop app and gives the
same results.

```bash
pip install -e ".[web]"
missensexplorer web            # then open http://localhost:8501
```

Or with Docker:

```bash
docker build -t missensexplorer .
docker run -p 8501:8501 missensexplorer
```

![The web app on first open](images/web-start.png)

## Settings (sidebar)

![Settings in the sidebar](images/web-options.png)

| Setting | Default | Meaning |
|---|---|---|
| **Genome build** | auto | `auto`, `GRCh38` or `GRCh37`. *auto* reads the VCF header and checks the REF alleles against both builds |
| **Pathogenicity predictors** | on | AlphaMissense, REVEL, CADD, EVE/popEVE, SpliceAI, SIFT and PolyPhen-2 |
| **Protein context (UniProt + AlphaFold)** | on | domains, sites, known variants, structure, pLDDT |
| **ClinVar classification** | on | ClinVar for the exact allele, and PS1/PM5 |
| **Include non-coding variants** | off | also list intronic, UTR, upstream/downstream and intergenic consequences |
| **Parallel requests** | 4 | simultaneous requests to the web services (1–8) |
| **Clear cache** | — | deletes the server's stored answers (see the warning below) |

The web app always uses the public Ensembl API, the 5% frequency rule (BA1) and the model score for
PP3/BP4. For local VEP, offline mode, another frequency cut-off or REVEL-based PP3/BP4, use the
[desktop app](Desktop-App), the [command line](Command-Line) or [Python](Python-API).

> **On a shared server, *Clear cache* empties the cache for everyone.** The next analyses then
> fetch everything again from the public services, which is slow. Use it only when you have a
> reason to.

## Entering variants

The **✍️ Type mutations** tab takes typed variants:

![Variants typed in, with the default gene and the Predict button](images/web-input.png)

- **Variants — one or more per line**: any format from [Input formats](Input-Formats).
- **Default gene (optional)**: lets you type bare changes such as `R175H` or `c.524G>A`.
- **Load example** fills the box with one variant in each format.
- **Accepted formats** opens a short table of the formats:

  ![The Accepted formats popover](images/web-formats.png)

The **📁 Upload files** tab takes VCF, VCF.gz, CSV, TSV, Excel (XLSX) and TXT files, several at a
time:

![A VCF uploaded, with the gene filter, sample and PASS options](images/web-vcf-upload.png)

- **Only these genes (optional)**: keeps only variants in these genes, which is much faster for
  exomes and genomes.
- **Sample** appears when a VCF has samples. *All carriers* lists every sample that carries each
  variant. A single-sample VCF is selected automatically.
- **FILTER = PASS only** drops records that failed the variant caller's filters.

> Typed variants and uploaded files are analysed **together**. To analyse only a file, empty the
> *Type mutations* box first.

Then click **🔬 Predict protein effect**. A progress bar shows the current step, for example
*Annotating + predictors (VEP) · 6/12*:

![Progress of a run](images/web-progress.png)

## Results

![Key figures, filters, search, the results table and downloads](images/web-results.png)

- **Key figures:** variants analysed, protein-level results, likely damaging, not analysed, genome
  build and run time.
- **Run information** (click to expand): versions, Ensembl release, options, input files with
  SHA-256, and the status of each data source.

  ![Run information](images/web-runinfo.png)

- **Show:** click a class (Damaging, Uncertain, Benign / silent, Not assessed) to hide or show it.
- **Search** (*gene, change or input*) filters the table as you type:

  ![The table filtered to TP53](images/web-search.png)

- **The table** has the prediction, the effect score and the score with frequency as bars, the ACMG
  codes, the main predictor scores, pLDDT, ClinVar with its stars, the gnomAD frequency and, for VCF
  samples, the zygosity. Scroll it sideways to see every column. Empty columns are hidden.

  ![The VCF results scrolled right: ClinVar, gnomAD and zygosity](images/web-vcf-columns.png)

- **Inputs not analysed** are listed under a warning, with the reason:

  ![An input that could not be analysed](images/web-errors.png)

## Variant details

Tick the box at the left of a row to show its details below the table. Without a selection, the
first row is shown.

![Details of BRAF V600E: evidence on the left, structure and variants along the protein on the right](images/web-detail.png)

**Left column**
- **Why:** the reason for the call, with each predictor's contribution to the model score.
- **ACMG criteria**, PP3/BP4, PS1/PM5, PM2 and the population frequency (see
  [Understanding the results](Understanding-the-Results)).
- **Predictor table:** each score, the predictor's own call and how to read its scale.
- **Amino-acid change:** classes, Grantham distance, BLOSUM62, hydropathy and volume changes, and
  the sequence around the change.
- **Protein context:** UniProt name and position, functional site, domain, AlphaFold pLDDT, and
  expanders for known UniProt variants, experimental mutagenesis and protein function.

  ![Known UniProt variants at residue 600](images/web-detail-uniprot.png)

- **Clinical & population:** ClinVar with stars and review status, somatic/oncogenicity, conditions,
  gnomAD frequency, and the zygosity and genotype for VCF samples. Then links to UniProt,
  AlphaFold, ClinVar, dbSNP, gnomAD, Ensembl and PubMed.

**Right column**
- **3D structure:** the AlphaFold model coloured by confidence, with the mutated residue in magenta.
  Drag to rotate, scroll to zoom.
- **Variants along the gene:** every result in the gene, along the protein and over its domains.
  Hover over a variant for its details.

  ![Variants along TP53 over the DNA-binding domain](images/web-detail-lollipop-tp53.png)

## Downloads

Under the table, four buttons save the results:

![Download buttons](images/web-download.png)

| Button | File |
|---|---|
| **CSV** | `missensexplorer.csv`: every column |
| **Excel** | `missensexplorer.xlsx`: Summary, All columns and Run info sheets |
| **JSON** | `missensexplorer.json`: results, run record, statistics and errors |
| **Protein FASTA** | `missensexplorer_proteins.fasta`: wild-type and mutant sequences |

See [Exporting results](Exporting-Results) for the contents.

## Sharing a query as a link

Add `?q=` (variants separated by `;`) and, optionally, `&gene=` to the address. The app fills the
box and runs the analysis when the page opens:

```
http://localhost:8501/?q=V600E;K601E&gene=BRAF
http://localhost:8501/?q=TP53%20R175H;KRAS%20G12D
```

This is handy for linking a variant from a lab notebook or a report.

## Running it on a server

- The Docker image listens on port 8501 and has a health check at `/_stcore/health`.
- `missensexplorer web` sets the 1 GB upload limit, the minimal toolbar and the colours itself,
  wherever you start it. If you start Streamlit directly (`streamlit run streamlit_app.py`, as the
  Docker image does), do it from the repository root, so that Streamlit reads
  `.streamlit/config.toml`; elsewhere its own 200 MB upload limit applies.
- Every user of the server shares its cache, which makes repeated variants fast for everyone.
- Variant descriptions are sent from the server to the public services (see
  [Privacy, cache and reliability](Privacy-Cache-and-Reliability)). Put the server behind your
  institution's authentication if it will hold patient files.
