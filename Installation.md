# Installation

There are two ways to install MissensExplorer:
- **The installer** (recommended for experimentalists): double-click, with no Python and no
  terminal. It contains the desktop app with everything it needs.
- **From the source code:** for the command line, the web app, Python scripts or development.

MissensExplorer needs an internet connection while it runs, because it asks public services
(Ensembl, NCBI, gnomAD, UniProt, AlphaFold DB) about your variants. To work without internet, see
[Local VEP and offline mode](Local-VEP-and-Offline-Mode).

## Option 1: the installer (double click)

Download the file for your computer from the
[Releases page](https://github.com/juvenalyosa/missensexplorer/releases/latest):

| Your computer | Download | Install |
|---|---|---|
| Mac with an Apple chip (M1, M2, M3, M4), macOS 13 or later | [MissensExplorer-2.4.0-macOS-AppleSilicon.dmg](https://github.com/juvenalyosa/missensexplorer/releases/latest/download/MissensExplorer-2.4.0-macOS-AppleSilicon.dmg) | open it and drag **MissensExplorer** onto **Applications** |
| Mac with an Intel processor, macOS 13 or later | [MissensExplorer-2.4.0-macOS-Intel.dmg](https://github.com/juvenalyosa/missensexplorer/releases/latest/download/MissensExplorer-2.4.0-macOS-Intel.dmg) | same |
| Windows 10 or 11 (64-bit) | [MissensExplorer-2.4.0-Windows-Setup.exe](https://github.com/juvenalyosa/missensexplorer/releases/latest/download/MissensExplorer-2.4.0-Windows-Setup.exe) | double-click and follow the steps |
| Ubuntu 22.04 or later, Debian 12 or later | [missensexplorer_2.4.0_amd64.deb](https://github.com/juvenalyosa/missensexplorer/releases/latest/download/missensexplorer_2.4.0_amd64.deb) | double-click and click **Install**, or `sudo apt install ./missensexplorer_2.4.0_amd64.deb` |
| Other Linux (64-bit) | [MissensExplorer-2.4.0-Linux-x86_64.tar.gz](https://github.com/juvenalyosa/missensexplorer/releases/latest/download/MissensExplorer-2.4.0-Linux-x86_64.tar.gz) | unpack it and run `./install.sh` (installs for your user only) |

**Which Mac do I have?** Apple menu → *About This Mac*. It shows **Chip** (Apple) or **Processor**
(Intel).

### First launch

The installers are not signed with paid certificates, so the first launch asks for one extra
confirmation.

**macOS**
1. Open MissensExplorer from Applications.
2. macOS says it cannot verify the developer: click **Done** (or OK).
3. Open **System Settings → Privacy & Security**, scroll down, and click **Open Anyway** next to
   MissensExplorer.

From then on it opens normally.

**Windows**
- If the installer shows "Windows protected your PC", click **More info** and then **Run anyway**.
- No administrator rights are needed: the app installs for your user.
- The app appears in the Start menu, and on the desktop if you tick that box.
- To uninstall it: Settings → Apps.

**Linux**
- The `.deb` installs the app in `/opt/missensexplorer` and adds it to the applications menu.
- To uninstall it: `sudo apt remove missensexplorer`.

### What is inside

The installer contains the [desktop app](Desktop-App) with Python, Qt and the 3D structure viewer.
- **Sizes:** about 170 MB (Windows) to 270 MB (macOS).
- **Updating:** download and install the new version over the old one. Your settings and cached
  results are kept.
- **Not included:** the command line, the web app and the local VEP. For those, install from the
  source code (below).

## Option 2: from the source code (all platforms)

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
missensexplorer --version          # missensexplorer 2.4.0
missensexplorer "BRAF V600E"       # one variant, printed as a table
```

Then start the interface you want:

```bash
missensexplorer gui                # desktop app (also: missensexplorer-gui)
missensexplorer web                # web app at http://localhost:8501
```

### Building the installers yourself

`packaging/build.py` builds the installer for the system it runs on:

```bash
pip install ".[gui]" -r packaging/requirements-installer.txt
python packaging/build.py --installer --smoke     # build/installers/…; --smoke self-tests the app
```

The `installers` GitHub workflow builds all of them: macOS (Apple Silicon and Intel), Windows and
Linux. A version tag (`v2.4.0`) drafts a release with them.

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
