# Installation

MissensExplorer is a Python package (Python 3.10 to 3.13). It runs on macOS, Linux and Windows.
It needs an internet connection, because it asks public services (Ensembl, NCBI, gnomAD,
UniProt, AlphaFold DB) about your variants. To work without internet, see
[Local VEP and offline mode](Local-VEP-and-Offline-Mode).

## Option 1: from the source code (all platforms)

```bash
git clone https://github.com/juvenalyosa/missensexplorer
cd missensexplorer
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -e ".[gui,web]"
```

The parts in brackets are optional extras:

| Extra | Adds | Needed for |
|---|---|---|
| *(none)* | the pipeline, the command line, Excel/CSV/JSON reports | `missensexplorer …` in a terminal, Python |
| `gui` | PySide6 (Qt for Python, with QtWebEngine for the 3D viewer) | the [desktop app](Desktop-App) |
| `web` | Streamlit | the [web app](Web-App) |
| `dev` | pytest, ruff, mypy, pre-commit | development (see `CONTRIBUTING.md`) |
| `benchmark` | scikit-learn | retraining the model and rerunning the benchmarks |

Check the installation:

```bash
missensexplorer --version          # missensexplorer 2.3.0
missensexplorer "BRAF V600E"       # one variant, printed as a table
```

Then start the interface you want:

```bash
missensexplorer gui                # desktop app (also: missensexplorer-gui)
missensexplorer web                # web app at http://localhost:8501
```

## Option 2: macOS app (double click, no Python needed)

You can build a standalone `MissensExplorer.app` from the source code (about 640 MB, because it
bundles Python and Qt):

```bash
packaging/macos/build_app.sh             # -> build/macos/dist/MissensExplorer.app
packaging/macos/build_app.sh --install   # also copies it to ~/Applications
```

The build is signed *ad hoc*. That is enough on the Mac that built it. To give the app to other
Macs, sign it with an Apple Developer ID and notarise it; otherwise Gatekeeper blocks it on first
open (right-click → *Open* lets the user override it once).

> Rebuild the app after you update the source code (`git pull`): the `.app` contains a copy of the
> code from the moment it was built.

## Option 3: Docker (web app)

```bash
docker build -t missensexplorer .
docker run -p 8501:8501 missensexplorer
```

Then open <http://localhost:8501>. This is the easiest way to offer the web app to a lab on a
shared server.

## Updating

```bash
cd missensexplorer
git pull
pip install -e ".[gui,web]"        # picks up new dependencies, if any
```

Cached answers from web services are kept (see
[Privacy, cache and reliability](Privacy-Cache-and-Reliability)). Cached Ensembl answers are tied
to the Ensembl release, so a new release is fetched again automatically.

## Requirements in short

- Python ≥ 3.10; `httpx`, `pandas`, `openpyxl` and `rich` are installed automatically.
- Internet access to `rest.ensembl.org`, `eutils.ncbi.nlm.nih.gov`, `gnomad.broadinstitute.org`,
  `rest.uniprot.org` and `alphafold.ebi.ac.uk` (unless you use local VEP in offline mode).
- About 1 GB of disk for the Qt libraries; the response cache grows with use (typically a few
  tens of MB).
