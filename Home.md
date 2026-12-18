# MissensExplorer wiki

**MissensExplorer (v2.6) is an open-source, auditable decision-support platform for germline (ACMG/AMP & executable ClinGen VCEP) and somatic (ClinGen/CGC/VICC) variant interpretation — linked directly to an interactive 3D AlphaFold structural motif studio.**

Give it a VCF file, a spreadsheet, or typed variants such as `BRAF V600E`, `NM_004333.6:c.1798_1799delinsAA`, or `BRCA1:c.5152+1G>A`. MissensExplorer maps every variant on MANE Select (and optionally MANE Plus Clinical), explains every prediction as per-predictor log-odds, enforces splicing and 50-bp NMD safeguards, executes ClinGen VCEP specifications on demand, computes somatic oncogenicity points solely from openly accessible resources, and opens a dedicated 3D structural viewer coloured by UniProt functional motifs.

![MissensExplorer 2.6 desktop results workspace](images/gui-results-v26.png)

![Detached 3D structural motif studio: KRAS p.Gly12Asp with UniProt Effector region highlighted over translucent white protein silhouette](images/gui-3d-studio.png)

> **Research & decision-support use only.** MissensExplorer documents computational and population evidence transparently; it is not an autonomous clinical diagnostic classifier.

## Start here

| If you want to… | Read |
|---|---|
| Install it (macOS, Windows, Linux — no Python needed) | [Installation](Installation) |
| Try it in five minutes | [Quick start](Quick-Start) |
| **See 6 real clinical & Molecular Tumor Board case studies (how to interpret every output)** | **[Clinical & MTB Case Studies](Clinical-and-MTB-Case-Studies)** |
| **Explore the detached 3D AlphaFold motif studio (`pLDDT > 65`, UniProt motifs, popups)** | **[3D Structural Motif Studio](3D-Structural-Motif-Studio)** |
| **Use executable ClinGen VCEP rules (`--apply-vcep`) or commercial-safe `--open-licence` mode** | **[VCEP & Open-Licence Modes](VCEP-and-Open-Licence-Modes)** |
| Know what you can type or upload | [Input formats](Input-Formats) |
| Use the desktop app (recommended) | [Desktop app](Desktop-App) |
| Use it in the browser | [Web app](Web-App) |
| Script it or run it on a server | [Command line](Command-Line) · [Python API](Python-API) |
| Understand scores, ACMG criteria, PVS1/NMD and splicing safety | [Understanding the results](Understanding-the-Results) |
| Interpret cancer variants (ClinGen/CGC/VICC, OM1, CHIP) | [Somatic oncogenicity](Somatic-Oncogenicity) |
| See examples of each input format and file type | [Typed variants](Examples-Typed-Variants) · [Kinds of variants](Examples-Variant-Types) · [Files](Examples-Files) |
| Save results (Excel, CSV, JSON, HTML, mutant FASTA, 3D PNG) | [Exporting results](Exporting-Results) |
| Analyse exomes or patient data privately offline | [Local VEP and offline mode](Local-VEP-and-Offline-Mode) |
| Know what is sent where, and how caching works | [Privacy, cache and reliability](Privacy-Cache-and-Reliability) |
| Review the benchmarks (ClinVar, ProteinGym DMS, ClinGen eRepo, EGFR/TP53) | [Model and validation](Model-and-Validation) |
| Fix a problem | [FAQ and troubleshooting](FAQ-and-Troubleshooting) |

## What makes MissensExplorer 2.6 different

```mermaid
flowchart LR
    A["Variants<br/>text · VCF · CSV · Excel<br/>SNVs · single-codon MNVs · indels"] --> B["Ensembl VEP<br/>MANE Select + MANE Plus Clinical<br/>same-codon phasing checks"]
    B --> C["Explainable score + safeguards<br/>SpliceAI ≥ 0.2/0.5 override<br/>--open-licence (CC BY 4.0)"]
    C --> D["Germline ACMG/VCEP & Somatic VICC<br/>--apply-vcep (138 genes) · PVS1/50-bp NMD<br/>hotspots · OM1 · CIViC · CHIP cautions"]
    D --> E["Results workspace + Detached 3D studio<br/>pLDDT > 65 · UniProt motifs · FASTA<br/>Excel · CSV · JSON · provenance"]
```

1. **Executable ClinGen VCEP rules (`--apply-vcep`):** Raises exact PP3/BP4 signed-point agreement across 6,310 classifications from 48 ClinGen panels from **23.6% → 78.3%** (weighted $\kappa$ 0.314 → 0.760) and reduces spurious `VUS → LP` shifts by **85%** (425 → 65).
2. **Commercial-safe open-licence mode (`--open-licence`):** Drops non-commercial REVEL, CADD and SpliceAI in one toggle, running solely on AlphaMissense (CC BY 4.0) + EVE/popEVE (held-out ClinVar AUC **0.964**, ProteinGym DMS Spearman **0.453**).
3. **Clinical safety rails built in:** Splicing-safety override rescues splice-disrupting missense variants (14 P/LP rescued in ClinGen eRepo), plus germline exon-structure PVS1/50-bp NMD guidance, single-codon MNV resolution, same-codon phasing alerts, MANE Plus Clinical isoforms, VCEP BA1 exclusions, and somatic `OM1` + CHIP cautions.
4. **Detached 3D structural motif studio:** Separates the clean results workspace from a dark-studio AlphaFold 3D window showing structured folds (`pLDDT > 65`), colour-coded grouped UniProt functional pockets, translucent white-glass protein context on motif click, and interactive mutagenesis popups.

## Version

This wiki describes **MissensExplorer 2.6** (latest release **v2.6.1**). See the
[changelog](https://github.com/juvenalyosa/missensexplorer/blob/main/CHANGELOG.md) for full release notes.
