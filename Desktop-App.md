# Desktop app

The desktop app is the most complete way to use MissensExplorer. Each variant comes with its
explanation, the 3D structure, a chart of all variants along the protein and the mutant
sequence. It is a native Qt application (PySide6) for macOS, Windows and Linux, in English and
Spanish.

Start it with `missensexplorer gui` (or `missensexplorer-gui`), or double-click
`MissensExplorer.app` on macOS (see [Installation](Installation)).

## The window at a glance

![The main window with its areas numbered](images/gui-overview.png)

| # | Area | What it does |
|---|---|---|
| 1 | **Variants** | type or paste variants, one or more per line |
| 2 | **Files** | drop or browse VCF, CSV, TSV, Excel or TXT files |
| 3 | **Options** | genome build, annotation engine, data sources, frequency rule, PP3/BP4 source |
| 4 | **Predict protein effect** | runs the analysis (⌘ + Enter / Ctrl + Enter) |
| 5 | **Header tools** | inputs not analysed, search, export |
| 6 | **Key figures** | inputs, results, *Likely damaging* calls, pathogenic in ClinVar |
| 7 | **Class filters** | show or hide each prediction class |
| 8 | **Results table** | one row per variant and transcript |
| 9 | **Details** | everything about the selected variant |
| 10 | **Result tabs + 3D button** | variants along the protein · mutant protein · **Open 3D structure** button (detached 3D studio window) |

---

## 1. Entering variants

Type or paste variants in the **Variants** box. The hint below it lists the main formats, and
[Input formats](Input-Formats) has all of them.

- **Default gene.** Type a gene here (for example `TP53`) to enter bare changes such as `R175H`
  or `c.524G>A`.
- **Example** fills the box with one variant in each format.
- **?** opens the list of accepted formats (also *Help → Accepted formats*).

## 2. Adding files

Drag files onto the window (anywhere) or onto the dashed **drop zone**, or click it to browse
(*File → Add files…*, ⌘O / Ctrl+O). Each file appears as a chip with its size; **×** removes it.
You can combine files with typed variants in the same run.

![A VCF loaded: file chip, gene filter, sample menu and PASS filter](images/gui-files.png)

- **Only these genes (TP53, BRCA1…)** keeps only variants in the listed genes. The VCF is
  filtered on your computer *before* anything is sent, which makes exomes much faster.
- **Sample** appears when a VCF has samples. *All carriers* lists every sample that carries each
  variant; choosing one sample adds its **zygosity** and genotype. A single-sample VCF is selected
  automatically.
- **FILTER = PASS only** drops VCF records that failed the variant caller's filters.

## 3. Options

Click **OPTIONS** to open the panel. When it is closed, a one-line summary (for example
*Build Automatic · 3 of 4 sources on*) reminds you of the settings. The app remembers your
choices for the next session.

![The options panel](images/gui-options.png)

| Option | Default | Meaning |
|---|---|---|
| **Genome build** | Automatic | GRCh38/hg38 or GRCh37/hg19 for coordinates and VCFs; detected from the VCF header or the REF alleles |
| **Annotation** | Ensembl online | the public Ensembl VEP API, or *Local VEP* on this computer (see below) |
| **Pathogenicity predictors** | on | AlphaMissense, REVEL, CADD, EVE/popEVE, SpliceAI, SIFT, PolyPhen-2; off is faster but leaves only the consequence |
| **Protein context (UniProt, AlphaFold)** | on | domains, functional sites, known variants, structure and pLDDT |
| **ClinVar classification** | on | ClinVar for the exact allele, and the same-residue search for PS1/PM5 |
| **Include non-coding variants** | off | also list intronic, UTR and intergenic consequences |
| **Somatic oncogenicity (tumours)** | off | adds the [oncogenicity points](Somatic-Oncogenicity) (ClinGen/CGC/VICC: hotspots, UniProt OM1, CIViC, CHIP cautions) and CIViC's clinical evidence for tumour variants |
| **Apply ClinGen VCEP rules** | off | executes encoded rules of the 10 largest panels plus CSpec missense exclusions and strength caps across 138 genes ([details](VCEP-and-Open-Licence-Modes)) |
| **Open-licence mode** | off | commercial-safe mode: omits REVEL, CADD and SpliceAI; uses AlphaMissense (CC BY 4.0) + EVE/popEVE only and locks PP3/BP4 to AlphaMissense |
| **3D structure metrics** | off | downloads AlphaFold PDBs and computes Cβ/Cα burial density (≤ 10 Å) and 3D distance (≤ 8 Å) to UniProt functional sites |
| **MANE Plus Clinical** | off | retains clinically distinct secondary isoforms alongside MANE Select (e.g. *CDKN2A* p14ARF and p16INK4a) |
| **Frequency** | > 5% in gnomAD → benign (BA1) | the frequency rule: > 5% (BA1, ≥ 2,000 alleles, panel exclusions respected), > 1% (BS1, stricter) or *Do not use frequency* |
| **PP3/BP4** | Model score (own calibration) | the score behind ACMG PP3/BP4: the model, *REVEL (ClinGen thresholds)*, or *AlphaMissense (ClinGen thresholds)* |
| **Parallel requests** | 4 | simultaneous requests to the web services (1–8) |

Hover over an option to see a longer explanation. [Understanding the results](Understanding-the-Results)
explains the frequency rule and PP3/BP4 in detail.

### Local VEP and offline mode

Choosing **Annotation → Local VEP** shows three more fields:

![Options for local VEP and offline mode](images/gui-options-local.png)

- **VEP command**: how to start VEP on this computer, for example a `docker run …` command.
- **Extra arguments (plugins…)**: plugin data files for AlphaMissense, CADD, REVEL and the others.
- **Offline (private mode)**: never use the internet. ClinVar, UniProt and AlphaFold are then
  skipped, and HGVS or rsID inputs cannot be resolved.

The step-by-step setup is in [Local VEP and offline mode](Local-VEP-and-Offline-Mode).

## 4. Running

Press **Predict protein effect**, or ⌘ + Enter (macOS) / Ctrl + Enter. The progress bar and
the current step (*Reading input*, *Checking genome build*, *Annotating + predictors (VEP)*, *ClinVar classification*, *Protein context (UniProt, AlphaFold)*) appear under the button.
**Cancel** stops the run at the next step.

![Progress of a run](images/gui-progress.png)

If a web service does not answer, the run still finishes. A yellow banner then names the
service, and its **Retry** button runs the analysis again. Everything already obtained is cached,
so only the missing part is fetched.

## 5. The results

### Header and key figures

![Header: run summary, inputs not analysed, search and export](images/gui-header.png)

The subtitle summarises the run: inputs, results, genome build, Ensembl release and time. On the
right:

- **N not analysed** (only when some inputs failed) lists them with the reason:

  ![Inputs not analysed](images/gui-errors.png)

- **Search gene, change or input** (⌘F / Ctrl+F) filters the table as you type.
- **Export** saves the results (see [Exporting results](Exporting-Results)).

The four cards count the **variants analysed**, the **protein-level results** (a variant can
affect more than one gene), the **Likely damaging** calls, and the results that ClinVar classifies
as **pathogenic**.

### Filtering

The buttons under the cards show how many results fall in each class: *Damaging*, *Uncertain*,
*Benign / silent* and *Not assessed*. Click one to hide or show that class. On the right, a note
counts the variants that were skipped, for example *1 without coding/splice consequence · 1 not
carried by the sample(s)*.

![Benign results hidden and the table searched for TP53](images/gui-filter.png)

### The results table

| Column | Content |
|---|---|
| **Input** | what you typed, or the variant's position in your file |
| **Gene** · **Change** | gene symbol and protein change (`V600E`, `R213*`, `F508del`) |
| **Consequence** | missense, stop gained, frameshift, in-frame deletion, splice, … |
| **Prediction** | the call, with its symbol (▲ damaging, ◆ uncertain, ● benign) |
| **Effect** | effect score from 0 to 1 (for missense variants, the model score) |
| **With frequency** | the score combined with gnomAD frequency, for ranking |
| **AlphaMissense** · **REVEL** · **CADD** | the main predictor scores |
| **pLDDT** | AlphaFold confidence at the residue |
| **ClinVar** | ClinVar classification of the exact allele |
| **gnomAD AF** | allele frequency in gnomAD |
| **Zygosity** | heterozygous / homozygous (when a VCF sample is selected) |

Empty columns are hidden. Click a header to sort; sorting by *Prediction* puts damaging calls
first, the most confident at the top. Drag a column border to resize it. Click a row (or use the
arrow keys) to show its details.

![The table scrolled right after a VCF run, with ClinVar, gnomAD and zygosity](images/gui-vcf-zygosity.png)

## 6. The details pane

The details pane explains the selected result, from the call down to the raw evidence. Scroll it
to see every section.

![Details of BRAF V600E: prediction, why, and ACMG evidence](images/gui-detail-top.png)

**Header.** The gene and HGVS protein change (`BRAF p.Val600Glu`), the prediction with the effect
score and the score with frequency, then the consequence, transcript and cDNA change, and your
original input.

**Why.** The reason for the call in one line. For missense variants a chart shows how much each
predictor pushed the model score: bars to the right push towards *damaging*, bars to the left
towards *benign*. The numbers are log-odds contributions, so they add up.

**ACMG evidence (indicative).**
- **Criteria:** the criteria met, with their points, for example `PP3_Strong +4, PM5 +2`.
- **Computational PP3/BP4:** the band reached by the model score (or REVEL), for example
  `PP3_Strong (model 0.994) · +4 points`.
- **Same residue PS1/PM5:** pathogenic ClinVar missense variants at the same residue, with their
  stars and ClinVar IDs.
- **Absence PM2:** met only when gnomAD confirms the variant is absent at a well-covered position.
- **Population frequency:** BA1, BS1 candidate, rare, or absent from gnomAD.

These are inputs to an ACMG classification, not a classification.
[Understanding the results](Understanding-the-Results) explains each criterion.

![Details, continued: predictors, physico-chemistry, sequence, protein context, clinical data and links](images/gui-detail-bottom.png)

**Predictors.** One bar per predictor, coloured by its call. The tick marks are the published
thresholds (for example AlphaMissense 0.34 / 0.564, REVEL 0.290 / 0.644, CADD 22.7 / 25.3). The
predictor's own label is on the right. popEVE has no fixed scale and is shown as a number: more
negative means more deleterious.

**Physico-chemistry.** The amino acids and their classes (*hydrophobic → negative*), the Grantham
distance, the BLOSUM62 score, and the changes in hydropathy, volume and charge, with a short
interpretation.

**Sequence.** The seven residues on each side of the change, with the change highlighted:
`GDFGLAT[V>E]KSRWSGS`.

**Protein context.** The UniProt protein name, residue position and accession; the domain or
region hit; key functional sites (active site, binding site…); the AlphaFold confidence (pLDDT)
at the residue. Click **Known UniProt variants at this residue** and **Protein function** to
expand them.

**Clinical & population.** The ClinVar classification of this exact allele, with review stars and
status, the somatic/oncogenicity classification, the conditions, and the gnomAD allele frequency
with its highest population.

**Links.** UniProt, AlphaFold, ClinVar, dbSNP, gnomAD, Ensembl and PubMed open the variant or
protein in your browser.

### Other kinds of variants

**Truncating variants** (stop-gained, frameshift, canonical splice site, start-lost) are reported
as *Loss of function*. *Why* shows whether nonsense-mediated decay is likely and how much of the
protein is lost:

![A stop-gained variant: loss of function, NMD and the share of the protein lost](images/gui-detail-truncating-top.png)

**Common variants** are called benign by the frequency rule, whatever the predictors say. Here TP53
P72R (grpmax 75%) meets BA1 and BP4_Moderate:

![A common variant: BA1 and BP4](images/gui-detail-common-top.png)

## 7. The tabs

### 3D structure

The AlphaFold model of the protein, coloured by AlphaFold's confidence (pLDDT: dark blue ≥ 90,
light blue 70–90, yellow 50–70, orange < 50). The mutated residue is shown in magenta and
labelled. Drag to rotate, scroll to zoom. **Open in AlphaFold DB** opens the entry in your
browser.

![AlphaFold model of TP53 with R175H highlighted](images/gui-structure-tp53.png)

Low pLDDT (orange) means the region is probably disordered: the structure there, and any
prediction that relies on it, is less certain.

### Variants along the protein

All the results in the selected variant's gene, placed along the protein (x axis) at their
effect score (y axis), over the UniProt domains. The symbol and colour give the call. The selected
variant is circled. Hover over a variant to see its details; click it to select its row.

![TP53 variants over the DNA-binding domain](images/gui-lollipop.png)

### Mutant protein

The wild-type and mutant sequences around the change, with their lengths and the change
highlighted. For a deletion, the highlight marks the first residue after the deleted ones. For a
truncating variant, a note gives the residue where the protein stops. **Copy FASTA** copies both
sequences.

![Wild-type and mutant CFTR around F508del](images/gui-sequence.png)

## 8. Menus

| Menu | Item | Shortcut |
|---|---|---|
| File | Add files… | ⌘O / Ctrl+O |
| File | Export Excel… | ⌘E / Ctrl+E |
| File | Export CSV… · Export JSON… · Export protein FASTA… | |
| File | Quit | ⌘Q / Ctrl+Q |
| View | Language → Español / English | |
| Help | Accepted formats | |
| Help | Run information | |
| Help | Open error log | |
| Help | Clear cache | |
| Help | About MissensExplorer | |

Other shortcuts: ⌘ + Enter / Ctrl + Enter runs the prediction, and ⌘F / Ctrl+F jumps to the
search box.

![The Help menu](images/gui-menu-help.png)

**Run information** shows how the results were produced: tool version, start time, genome build,
annotation source and Ensembl release, every option, each input file with its size and SHA-256,
the status of each data source, and the version of the missense model. The Excel export contains
the same table.

![Run information](images/gui-run-info.png)

**Open error log** opens the app's log file (on macOS in `~/Library/Logs/MissensExplorer`,
elsewhere in the `logs` folder of the cache directory). Attach it when you report a problem.

**Clear cache** deletes every stored answer from the web services. The next run then fetches
everything again, which can take a long time for many variants. You rarely need it: cached
answers expire on their own (see [Privacy, cache and reliability](Privacy-Cache-and-Reliability)).

## 9. Language

*View → Language* switches between English and Spanish. The window is rebuilt in the new language,
and your inputs and results are kept.

![The same results in Spanish](images/gui-spanish.png)
