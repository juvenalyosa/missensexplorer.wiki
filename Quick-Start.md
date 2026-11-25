# Quick start

This page takes you from installation to your first explained prediction in about five minutes.
It uses the desktop app. The same steps work in the [web app](Web-App), and the
[command line](Command-Line) page shows the terminal version.

## 1. Install and open the app

The easiest way is the installer for your computer (macOS, Windows or Linux): download it from the
[Releases page](https://github.com/juvenalyosa/missensexplorer/releases/latest), double-click it,
and open MissensExplorer like any other app. [Installation](Installation) explains the one extra
confirmation the first launch asks for.

From the source code instead:

```bash
git clone https://github.com/juvenalyosa/missensexplorer
cd missensexplorer
python -m venv .venv && source .venv/bin/activate
pip install -e ".[gui]"
missensexplorer gui
```

The app opens on its welcome page. The left sidebar holds the inputs and options; the main area
shows the results.

![Welcome page of the desktop app](images/gui-welcome.png)

> The interface opens in your system language when that is Spanish, and in English otherwise.
> Change it in *View → Language*.

## 2. Run an example with one click

Click one of the chips under **Try:**, for example `BRAF V600E`. The app types it in the
**Variants** box and starts the prediction.

To analyse your own variants, type them in the **Variants** box, one or more per line:

```
BRAF V600E
TP53: R175H, R248Q, R273H, P72R, R213*
KRAS:p.G12D
BRCA1:c.5096G>A
rs113488022
CFTR p.Phe508del
```

Then press **Predict protein effect** (or ⌘ + Enter on macOS, Ctrl + Enter elsewhere). A
progress bar and the current step appear below the button; **Cancel** stops the run.

![The sidebar while a prediction runs](images/gui-progress.png)

The first run of a variant takes from a few seconds to a minute or two, because MissensExplorer
asks several public services. Answers are cached, so the same variants come back almost
instantly the next time.

## 3. Read the results

![Results of the example run](images/gui-results.png)

1. **Header:** number of inputs and results, the genome build used, the Ensembl release and the run
   time. A yellow **N not analysed** button appears if some inputs could not be read.
2. **Key figures:** variants analysed, protein-level results, *Likely damaging* calls, and
   variants classified pathogenic in ClinVar.
3. **Filters:** one button per prediction class with its count. Click to hide or show a class.
4. **Results table:** one row per variant and transcript. Click a column header to sort.
5. **Details** of the selected row: the prediction and *why* it was made, ACMG evidence,
   predictor scores, physico-chemistry, protein context, ClinVar, gnomAD and links.
6. **Tabs:** the AlphaFold structure with the residue highlighted, all variants of the gene along
   the protein, and the wild-type and mutant sequences.

For BRAF V600E the app says **Likely damaging** with a model score of 0.99. The *Why* chart shows
that REVEL, AlphaMissense, CADD and popEVE all push towards *damaging*. Under ACMG evidence,
**PP3_Strong** (+4 points) comes from the model score, and **PM5** (+2) from other pathogenic
ClinVar variants at residue 600 (for example V600G).

## 4. Save the results

Click **Export** (top right) and choose Excel, CSV, JSON or protein FASTA. The Excel file has a
summary sheet, a sheet with every column, the inputs not analysed, and a *Run info* sheet that
records versions, options and data sources. See [Exporting results](Exporting-Results).

## 5. Try a VCF

Drag a VCF file onto the window, or click the drop zone to browse. Try
`examples/example.vcf` from the repository: the welcome page has an `example.vcf` chip that loads
and runs it. For a single-sample VCF the sample is selected automatically, and the results gain a
**Zygosity** column.

## Next steps

- [Desktop app](Desktop-App): every panel, option and menu.
- [Understanding the results](Understanding-the-Results): what the labels, scores and ACMG codes mean.
- [Input formats](Input-Formats): everything you can type or upload.
