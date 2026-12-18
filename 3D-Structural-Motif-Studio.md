# 3D Structural Motif Studio

MissensExplorer 2.6 pairs computational and ACMG/VICC evidence directly with a **detached, interactive 3D AlphaFold studio** designed to answer the curator's structural question in seconds: *which functional motif does this mutation hit or border in 3D, and what does experimental mutagenesis say happens when that region is perturbed?*

---

## Clean results workspace + detached 3D window

In the desktop app, the main window stays 100% dedicated to tabular results, predictor decompositions, ACMG/somatic evidence, the protein lollipop chart, and wild-type/mutant FASTA sequences. Clicking **Open 3D structure** (in the variant header or the top-right tab corner) launches a separate resizable 3D studio window that can be placed on a second monitor and updates automatically as you browse variants.

In the Streamlit web app, the same studio renders inline with a **Download standalone 3D viewer (.html)** button to open full-screen in any browser tab.

---

## Default view: structured protein (`pLDDT > 65`) + grouped UniProt motifs

AlphaFold models of human proteins often contain long intrinsically disordered N- or C-terminal tails (`pLDDT < 50`) that wrap around the folded core and obscure active sites.

- **Default `pLDDT > 65` filter:** hides disordered noise automatically while keeping the folded domains (and always keeping the mutated residue + its immediate ±3 backbone context visible even if it lies in a low-pLDDT loop).
- **One-click `Show full protein` toggle:** reveals the full AlphaFold chain at any time and switches back to `Only pLDDT > 65` with one click.
- **Colour-coded UniProt structural motifs (no single-residue PTM clutter):**
  - Displays true structural and functional features: `Domain`, `Zinc finger`, `DNA binding`, `Motif`, `Active site`, `Binding site`, `Disulfide bond`, `Transmembrane`, `Coiled coil`, `Repeat`, `Signal`, and concise functional `Region` annotations.
  - Excludes noisy individual post-translational modifications (`Modified residue`, `Glycosylation`, `Lipidation`, `Cross-link`) and translocation breakpoints.
  - **Automatically groups multi-residue binding pockets** (e.g. the 16 nucleotide-binding residues of *KRAS* or the ATP-binding pocket of *BRAF* kinase) into a single structural pocket instead of cluttering the legend with individual amino acids.
- **One-click `Surface` toggle:** wraps the structured fold in a translucent white-pearl molecular surface (`VDW`) so you can inspect surface pockets and burial while still seeing the coloured motifs inside:

![KRAS p.Gly12Asp with translucent white molecular surface toggled on](images/gui-3d-surface.png)

---

## Clicking a motif: translucent white protein context + interactive detail popup

Click **any motif card** in the right-hand panel — or click **directly on any residue** in the 3D fold — to enter spotlight mode:

![KRAS p.Gly12Asp spotlighting the Effector region over translucent white protein silhouette with UniProt mutagenesis popup](images/gui-3d-studio.png)

1. **Translucent white-glass protein silhouette:** the rest of the protein renders as a crisp silver-white ribbon plus frosted white glass surface via an independent WebGL model, keeping the global fold unmistakable so you immediately see where the motif sits relative to the whole protein.
2. **Highlighted motif + 3D distance guide:** the selected motif glows at 100% colour with side-chain sticks and a 3D label, connected by a dashed 3D distance line (in Å) to the neon-magenta mutated residue.
3. **Interactive motif popup** (dismiss with `✕` or `Esc`): displays:
   - **What this motif does** (functional class + UniProt description),
   - **Relationship to the mutation** (direct overlap vs. 3D contact/allosteric distance in Å),
   - **AlphaFold pLDDT confidence bar** (mean, min, max across the motif),
   - **Experimental mutagenesis & known natural variants in UniProt** overlapping that exact motif,
   - Quick camera controls (**Zoom to motif** / **View in whole protein**).

---

## Local 3D metrics in CLI, Python, and Excel exports (`--structure-3d`)

For batch pipelines and spreadsheets, pass `--structure-3d` (or `PredictOptions(structure_3d=True)` / **Options → 3D structure metrics** in the GUI) to populate the `structural_3d` column locally from cached AlphaFold PDBs:

- **3D burial class:** Cβ/Cα neighbour count within `≤ 10 Å` (`buried core` ≥ 18 contacts, `partially buried` 10–17, `surface` < 10).
- **3D spatial proximity:** exact Euclidean distance (`≤ 8 Å`) to the three closest UniProt critical functional sites (e.g. `buried core (18 contacts <= 10 Å); 3.8 Å from Binding site (13)`).
