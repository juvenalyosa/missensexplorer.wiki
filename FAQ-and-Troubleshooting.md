# FAQ and troubleshooting

## Using the results

**Is a *Likely damaging* call a diagnosis?**
No. It is computational evidence for research use. A clinical classification combines it with
segregation, de novo status, functional studies, phenotype and case data, and it needs review by a
specialist.

**The prediction disagrees with ClinVar. Which is right?**
Neither automatically. ClinVar is shown next to the prediction and never used by it. Look at the
review stars and the date of the ClinVar entry: one-star and conflicting entries are often revised.
Then look at the *Why* chart and the predictors: does one predictor pull against the others? Is the
residue in a disordered region (low pLDDT)? Does SpliceAI suggest a splicing effect?

**Why is a variant with a model score of 0.99 called benign?**
It is common in the population. A damaging or uncertain call becomes *Likely benign (common in
population)* at a gnomAD grpmax of 5% or more (ACMG BA1). The protein-level call is kept in the
prediction basis. Change the cut-off in *Options → Frequency* or with `--common-af`.

**What does the score with frequency add?**
It ranks a sample's variants by combining the model score with gnomAD frequency, so rare variants
with high scores come first. It is not a call and not ACMG evidence. See
[Understanding the results](Understanding-the-Results#score-with-frequency).

**Why does one input give several rows?**
- An rsID can have several alternate alleles (for example rs28934578 gives R175H, R175P and R175L).
- A variant can overlap two genes.
- `TP53: R175H, R248Q` is several variants.

**Why is PM2 not given to a rare variant?**
PM2_Supporting is given only when gnomAD confirms the variant is absent at a well-covered position.
A variant that is present, even once, may still meet PM2 for a particular disease; that depends on
the disease's maximum credible allele frequency, which the tool cannot know.

**Can I use it for somatic (cancer) variants?**
The annotation, structure and ClinVar oncogenicity are useful for any variant. The model, however,
was trained on germline variants, and the ACMG criteria are germline criteria.

## Inputs

**"unknown gene or transcript symbol"**
The gene name is misspelled or is an old alias. Use the current HGNC symbol (for example `BRAF`,
not `BRAFF`), or give the change as cDNA HGVS on a transcript (`NM_004333.6:c.1799T>A`).

**A protein change is reported at another position, or gives two rows.**
Protein positions refer to the MANE Select isoform. Literature numbering sometimes uses another
isoform: `MUTYH G396D` is reported as G368D, and the row's note says so. If the note ends in *check
the input*, the amino acids differ as well, and the change you typed probably has a typo. Two or more
rows for one protein change mean that several nucleotide changes produce it (`KRAS Q61H`); give the
cDNA change if you know which one was found.

**A protein change is not found.**
*The amino acid at this position is not the one given* means the reference amino acid does not match
(`TP53 W175H`: residue 175 is an arginine). *Position outside the protein* means the residue number is
larger than the protein. A frameshift written as a protein change (`BRCA1:p.Glu23fs`) cannot be traced
to one DNA change: give the c. change (`BRCA1:c.68_69del`).

**My VCF gives far fewer results than variants.**
The note next to the filters (or the run summary) tells you why: variants without a coding or
splice consequence, genotypes the sample does not carry (`0/0`, `./.`), variants outside
*Only these genes*, records that fail *FILTER = PASS only*, or symbolic alleles. Turn on *Include
non-coding variants* (`--all`) to list the non-coding ones too.

**The genome build was detected wrongly.**
Set it explicitly: *Options → Genome build*, or `--assembly GRCh37`.

## Speed and connection

**The first run is slow.**
MissensExplorer asks several public services, and some limit how fast you can ask (gnomAD accepts
about 10 requests a minute). The answers are cached, so the next run is fast. For large files pass
*Only these genes*, turn off the direct gnomAD check (`--no-gnomad-check`), or use
[local VEP](Local-VEP-and-Offline-Mode).

**A banner says a service did not respond.**
The run finished without that source; the affected rows say so in `notes`. Click **Retry** (or run
the same command again): everything else comes from the cache, so only the missing part is
fetched. If it keeps failing, the service may be down; check its status page.

**Can I raise *Parallel requests* to go faster?**
Up to a point. The public services limit request rates, and too many parallel requests lead to
throttling and retries. The default of 4 is a good balance.

**Do I ever need *Clear cache*?**
Rarely. Cached answers expire on their own (ClinVar after 7 days, Ensembl after 30 days or with a new
Ensembl release). Clearing the cache makes the next run fetch everything again.

## The desktop app

**The 3D structure tab is empty or says no model is available.**
Not every protein has an AlphaFold model that matches the reported isoform and covers the
residue. The tab also needs QtWebEngine, which comes with
the `gui` extra (`pip install -e ".[gui]"`). The first time, the viewer library (3Dmol.js) is
downloaded from the jsDelivr CDN.

**macOS says the app cannot be opened.**
The self-built app is signed *ad hoc*. Right-click it and choose *Open* the first time. To give
the app to other people, sign it with an Apple Developer ID and notarise it.

**The interface is in the wrong language.**
*View → Language*. The app starts in Spanish when the system language is Spanish, and in English
otherwise; your choice is remembered.

**Where is the log?**
*Help → Open error log*. On macOS it is in `~/Library/Logs/MissensExplorer`; elsewhere in the
`logs` folder of the cache directory.

## Reporting a problem

Open an issue at <https://github.com/juvenalyosa/missensexplorer/issues>. Include:

- the version (`missensexplorer --version`, or *Help → About*);
- the variants or a small file that shows the problem (no patient data);
- the *Run information* (desktop app) or the *Run info* sheet;
- the error log, if the desktop app was involved.
