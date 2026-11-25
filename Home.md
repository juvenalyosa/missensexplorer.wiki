# MissensExplorer wiki

**MissensExplorer predicts how DNA variants change the human protein.** Give it a VCF file, a
spreadsheet, or a line like `BRAF V600E`. For each variant it finds the transcript and the
amino-acid change and gives one prediction, explained. It also shows the evidence behind that
prediction: predictor scores, the physico-chemistry of the change, protein domains, the AlphaFold
structure, ClinVar, gnomAD and ACMG computational criteria.

![The desktop app after a run: key figures, the results table, the variant's details and its AlphaFold structure](images/gui-results.png)

> **Research use only.** The predictions are computational. They are not a clinical diagnosis.

## Start here

| If you want to… | Read |
|---|---|
| Install it | [Installation](Installation) |
| Try it in five minutes | [Quick start](Quick-Start) |
| Know what you can type or upload | [Input formats](Input-Formats) |
| Use the desktop app (recommended) | [Desktop app](Desktop-App) |
| Use it in the browser | [Web app](Web-App) |
| Script it or run it on a server | [Command line](Command-Line) · [Python API](Python-API) |
| Understand a prediction, its score and the ACMG codes | [Understanding the results](Understanding-the-Results) |
| See real examples, each input format and kind of variant explained | [Typed variants](Examples-Typed-Variants) · [Kinds of variants](Examples-Variant-Types) · [Files](Examples-Files) |
| Save the results | [Exporting results](Exporting-Results) |
| Analyse exomes or patient data without sending them anywhere | [Local VEP and offline mode](Local-VEP-and-Offline-Mode) |
| Know what is sent where, and what is cached | [Privacy, cache and reliability](Privacy-Cache-and-Reliability) |
| Know how good the predictions are | [Model and validation](Model-and-Validation) |
| Fix a problem | [FAQ and troubleshooting](FAQ-and-Troubleshooting) |

## What it does, in one picture

```mermaid
flowchart LR
    A["Your variants<br/>text · VCF · CSV · Excel"] --> B["Ensembl VEP<br/>transcript, protein change,<br/>predictor scores"]
    B --> C["ClinVar · gnomAD<br/>UniProt · AlphaFold"]
    C --> D["One prediction per variant<br/>model score · ACMG codes<br/>explanation"]
    D --> E["Desktop app · web app<br/>terminal · Excel · CSV · JSON · FASTA"]
```

1. **Map.** Ensembl VEP places each variant on its transcript (MANE Select first) and works out
   the protein change, for example `p.Val600Glu`.
2. **Score.** AlphaMissense, REVEL, CADD, EVE/popEVE, SpliceAI, SIFT and PolyPhen-2 come with
   the same request.
3. **Add context.** ClinVar for the exact allele and its residue, gnomAD frequencies, UniProt
   domains and functional sites, and the AlphaFold model and its confidence.
4. **Predict.** A logistic regression combines AlphaMissense, REVEL, CADD and popEVE into a
   *model score* from 0 to 1. Truncating variants, splicing and population frequency follow
   their own visible rules. ACMG PP3/BP4, PS1, PM5 and PM2 are computed automatically.

## Three ways to use it

| | Desktop app | Web app | Command line / Python |
|---|---|---|---|
| Start | the installer (double click) or `missensexplorer gui` | `missensexplorer web` or Docker | `missensexplorer …` / `from missensexplorer import predict` |
| Best for | exploring variants one by one: 3D structure, charts, sequences | sharing on a lab server | batches, pipelines, notebooks |
| Languages | English and Spanish | English | English |

All three run the same pipeline (`predict.py`) and give the same results.

## Version

This wiki describes **MissensExplorer 2.4**. See the
[changelog](https://github.com/juvenalyosa/missensexplorer/blob/main/CHANGELOG.md) for what
changed between versions.
