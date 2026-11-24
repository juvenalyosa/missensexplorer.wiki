# Privacy, cache and reliability

## What is sent, and where

MissensExplorer sends only **variant descriptions** (coordinates, HGVS notations, rsIDs and gene
symbols) to public web services. **Sample names and genotypes never leave your computer.** VCF
and spreadsheet files are read locally; with *Only these genes*, variants outside those genes are
dropped before anything is sent.

| Service | What it is asked | Used for |
|---|---|---|
| Ensembl REST (`rest.ensembl.org`, `grch37.rest.ensembl.org`) | variants, a few reference bases, protein sequences | annotation, predictor scores, genome build check |
| NCBI E-utilities (`eutils.ncbi.nlm.nih.gov`) | ClinVar records of the variant and of its codon | ClinVar classification, PS1/PM5 |
| gnomAD (`gnomad.broadinstitute.org`) | variants without a frequency in Ensembl's data, and coverage at their positions | frequency, PM2 |
| UniProt (`rest.uniprot.org`) | protein accessions | domains, sites, known variants, function |
| AlphaFold DB (`alphafold.ebi.ac.uk`) | protein accessions | structure, pLDDT |
| jsDelivr CDN | the 3Dmol.js viewer library (once, then cached) | the 3D viewer in the apps |

Check your institution's rules before you analyse patient data with public web services. With
**local VEP + offline mode**, nothing leaves the computer (see
[Local VEP and offline mode](Local-VEP-and-Offline-Mode)).

## The cache

Every answer from a web service is stored in a local SQLite database, so repeating a run, or
analysing other variants in the same proteins, is much faster. A repeated run takes about a
second.

**Where:** `~/.cache/missensexplorer/cache.sqlite` (or `$XDG_CACHE_HOME/missensexplorer`). Set
`MISSENSEXPLORER_CACHE` to use another folder. `missensexplorer cache` prints the path.

**How long answers are kept:**

| Answer | Kept for |
|---|---|
| Genome build check | 30 days |
| Ensembl VEP annotation and predictor scores | 30 days, and only for the same Ensembl release |
| ClinVar (exact allele and same residue) | 7 days |
| gnomAD direct check and coverage | 90 days |
| UniProt and AlphaFold | 30 days |

Expired answers are fetched again automatically, so ClinVar classifications stay current without
any action from you.

**Clearing it.** *Help → Clear cache* (desktop app), `missensexplorer cache clear`, or the
corresponding button in the web app. Clear it only when you have a reason to. The next run
fetches everything again, which takes a long time for many variants. To bypass the cache for one
run without deleting it, use `--no-cache` (command line) or `PredictOptions(cache=False)`.

## Speed

All lookups are batched: up to 200 variants per Ensembl VEP request, several requests in parallel
(*Parallel requests*, `--workers`). Above 200 variants, a fast first pass finds the coding and
splice variants, and only those go through the slower predictor plugins.

As a reference, 300 ClinVar missense variants, all coding, took on a first run:

- 5.7 minutes with `--no-gnomad-check`, and 11 minutes with everything on;
- under a second from the cache.

Most of the time goes to the Ensembl annotation and predictors (2.5–4.5 minutes, depending on how
busy Ensembl is). gnomAD's public API accepts about 10 requests a minute, so the direct gnomAD
check adds a few minutes for a few hundred variants. A typical VCF is faster per variant, because
most of its variants are not coding and skip the predictors.

**For exomes and genomes:** pass *Only these genes* (`--genes`), and for whole genomes use
[local VEP](Local-VEP-and-Offline-Mode). VCF files are read as a stream, so large files do not
need to fit in memory.

## Reliability

- **Failures are visible.** Each external source is tracked. If one does not answer, the result
  says so in a warning, the affected rows say so in `notes`, and *Run information* lists the
  source as failed. Running again retries only what is missing, because everything already
  obtained is cached.
- **No endless waiting.** Requests that fail with rate limits or server errors are retried with
  back-off, at most 90 seconds per request. A host that fails three requests in a row is marked as
  down for the rest of the run, so the analysis finishes instead of hanging.
- **Every run is recorded.** Exports include the tool version, the Ensembl release, the options,
  the SHA-256 of each input file and the status of each source (see
  [Exporting results](Exporting-Results)).
- **Tested on hard cases.** Recorded VEP responses cover frameshifts, start-lost, canonical splice,
  splice-altering synonymous, mitochondrial, chromosome X, multi-allelic and GRCh37 variants. A
  nightly GitHub workflow checks that the external APIs still return the fields the tool reads.
- **Error log.** The desktop app writes a log (*Help → Open error log*; on macOS in
  `~/Library/Logs/MissensExplorer`). Include it when you report a problem.
