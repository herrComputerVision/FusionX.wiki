<html><head></head><body><h1>FusionX tutorial — a sample run</h1>
<p>This walkthrough takes you from a clean folder to a finished FusionX report using the
public tutorial dataset. It covers two small experiments (<code>Exp1</code>, <code>Exp2</code>), so you can
verify your installation end to end before pointing FusionX at your own images.</p>
<p><strong>Dataset:</strong> FusionX tutorial dataset — <a href="https://doi.org/10.5281/zenodo.19129303">10.5281/zenodo.19129303</a> (CC BY 4.0, 3.3 MB)</p>
<hr>
<h2>Contents</h2>
<ol>
<li><a href="#1-open-a-terminal">Open a terminal</a></li>
<li><a href="#2-download-the-sample-data">Download the sample data</a></li>
<li><a href="#3-how-fusionx-finds-your-experiments">How FusionX finds your experiments</a></li>
<li><a href="#4-run-fusionx">Run FusionX</a></li>
<li><a href="#5-what-you-get">What you get</a></li>
<li><a href="#6-reading-the-report">Reading the report</a></li>
<li><a href="#7-inspecting-the-images">Inspecting the images</a></li>
<li><a href="#8-if-something-goes-wrong">If something goes wrong</a></li>
</ol>
<hr>
<h2>1. Open a terminal</h2>
<p>Everything below is typed into a terminal. How you open one — and which one — depends on
your operating system. Start here, then keep the same window open for the rest of the
tutorial.</p>
<h3>Windows</h3>
<p>Use the <strong>Anaconda Prompt</strong>, not Command Prompt or PowerShell.</p>
<ol>
<li>Press the Windows key and type <code>Anaconda Prompt</code>.</li>
<li>Open <strong>Anaconda Prompt (miniconda3)</strong> — or <strong>(anaconda3)</strong>, depending on what you
installed.</li>
</ol>
<p>A window opens with <code>(base)</code> at the start of the line. That prefix means conda is active,
which is what makes the FusionX environment reachable. In a plain Command Prompt or
PowerShell window, <code>conda</code> is usually not on the path and every command below will fail
with <em>"not recognized as an internal or external command"</em>.</p>
<p>To move into your user folder before starting:</p>
<pre><code class="language-bat">cd %USERPROFILE%
</code></pre>
<h3>macOS</h3>
<p>Open <strong>Terminal</strong> — press <code>Cmd</code> + <code>Space</code>, type <code>Terminal</code>, hit Enter. (It also lives in
<em>Applications ▸ Utilities</em>.)</p>
<p>If your prompt does not show <code>(base)</code>, conda was installed without shell initialisation.
Activate it manually, adjusting the path to your install:</p>
<pre><code class="language-bash">source ~/miniconda3/bin/activate
</code></pre>
<h3>Linux</h3>
<p>Open a terminal.</p>
<h3>Check that conda is working</h3>
<p>Whichever system you are on, run:</p>
<pre><code class="language-bash">conda --version
</code></pre>
<p>If it prints a version number, you are ready. If it reports that the command was not
found, conda is not installed or not initialised — see <a>Installation</a>.</p>
<hr>
<h2>2. Download the sample data</h2>
<p>Create a working folder and pull the whole dataset in one archive.</p>
<p><strong>macOS / Linux</strong></p>
<pre><code class="language-bash">mkdir -p fusionx_tutorial &amp;&amp; cd fusionx_tutorial
curl -L -o fusionx_tutorial.zip https://zenodo.org/api/records/19129303/files-archive
unzip fusionx_tutorial.zip &amp;&amp; rm fusionx_tutorial.zip
</code></pre>
<p><strong>Windows (Anaconda Prompt)</strong></p>
<pre><code class="language-bat">mkdir fusionx_tutorial
cd fusionx_tutorial
curl -L -o fusionx_tutorial.zip https://zenodo.org/api/records/19129303/files-archive
tar -xf fusionx_tutorial.zip
del fusionx_tutorial.zip
</code></pre>
<p>This gives you four TIFFs: <code>Exp1_membrane.tif</code>, <code>Exp1_nuclei.tif</code>, <code>Exp2_membrane.tif</code>
and <code>Exp2_nuclei.tif</code>. Keep the filenames exactly as they are — the next section explains why.</p>
<hr>
<h2>3. How FusionX finds your experiments</h2>
<p>FusionX does not take input paths as arguments. It scans <strong>the directory you launch it
from</strong> for <code>.tif</code> files and pairs them by name:</p>

Pattern | Example | Role
-- | -- | --
<name>_membrane.tif | Exp1_membrane.tif | Membrane / boundary channel
<name>_nuclei.tif | Exp1_nuclei.tif | Nuclei channel


<p>Reading the left block: <strong>Exp1 contains 33 cells holding 64 assigned nuclei.</strong> Twenty-five
cells are mononucleated and eight are syncytia — four with 2 nuclei, and one each with
3, 5, 10 and 13. The largest is cell 19, which pools 13 nuclei
(<code>33,34,35,36,39,40,42,43,44,45,47,50,51</code>).</p>
<p><code>Exp2_FusionX_report.csv</code> is built the same way and reports <strong>69 cells and 97 nuclei</strong>:
58 mononucleated cells, 4 binucleated, 2 with 3 nuclei, 2 with 4, 2 with 5, and one cell
with 7.</p>
<p>Three things to expect when you open these files:</p>
<ul>
<li><strong>Only observed counts appear.</strong> Exp1 jumps from 3 nuclei to 5 because no cell in that
image has exactly 4.</li>
<li><strong>The two blocks have different lengths.</strong> The left block ends at <code>TOTAL</code>; the right block
keeps going for one row per cell (33 rows for Exp1, 69 for Exp2), so the left-hand cells
are blank below the total.</li>
<li><strong>Cell IDs are not always consecutive.</strong> Exp2 runs from 1 to 71 with gaps, because some
candidate cells are dropped during validation.</li>
</ul>
<hr>
<h2>7. Inspecting the images</h2>
<p>Open the outputs in Fiji or napari to see what the numbers correspond to:</p>
<ul>
<li><code>Exp1_cell_instances.tif</code> — each cell drawn with its own label value. Load it on top of
<code>Exp1_membrane.tif</code> and colour it with a random LUT (Fiji: <em>Image ▸ Lookup Tables ▸ glasbey</em>)
to check that syncytia are captured as single objects rather than split apart.</li>
<li><code>Exp1_nuclei_instances_COM.tif</code> — nuclei instances, useful for checking that Cellpose
found roughly the right number of nuclei.</li>
<li><code>Exp1_unassigned_nuclei.tif</code> — nuclei that never made it into a cell. A handful is normal;
a dense field of them means membrane segmentation underperformed on that image.</li>
</ul>
<hr>
<h2>8. If something goes wrong</h2>
<p>Every stage of the run is logged in detail to <code>output.log</code>, in the same folder you launched
FusionX from. The console only shows the headline progress lines, so that file is the place
to look when a run behaves unexpectedly — search it for <code>ERROR</code>, and the first hit is
usually the real cause.</p>
<p><code>output.log</code> is overwritten on every run, so copy it aside before rerunning. If you open an
issue, attach it along with the command you ran.</p></body></html># FusionX tutorial — a sample run

This walkthrough takes you from a clean folder to a finished FusionX report using the
public tutorial dataset. It covers two small experiments (`Exp1`, `Exp2`), so you can
verify your installation end to end before pointing FusionX at your own images.

**Dataset:** FusionX tutorial dataset — [[10.5281/zenodo.19129303](https://doi.org/10.5281/zenodo.19129303)](https://doi.org/10.5281/zenodo.19129303) (CC BY 4.0, 3.3 MB)

---

## Contents

1. [[Open a terminal](https://github.com/herrComputerVision/FusionX/wiki/FusionX-tutorial/_edit#1-open-a-terminal)](#1-open-a-terminal)
2. [[Download the sample data](https://github.com/herrComputerVision/FusionX/wiki/FusionX-tutorial/_edit#2-download-the-sample-data)](#2-download-the-sample-data)
3. [[How FusionX finds your experiments](https://github.com/herrComputerVision/FusionX/wiki/FusionX-tutorial/_edit#3-how-fusionx-finds-your-experiments)](#3-how-fusionx-finds-your-experiments)
4. [[Run FusionX](https://github.com/herrComputerVision/FusionX/wiki/FusionX-tutorial/_edit#4-run-fusionx)](#4-run-fusionx)
5. [[What you get](https://github.com/herrComputerVision/FusionX/wiki/FusionX-tutorial/_edit#5-what-you-get)](#5-what-you-get)
6. [[Reading the report](https://github.com/herrComputerVision/FusionX/wiki/FusionX-tutorial/_edit#6-reading-the-report)](#6-reading-the-report)
7. [[Inspecting the images](https://github.com/herrComputerVision/FusionX/wiki/FusionX-tutorial/_edit#7-inspecting-the-images)](#7-inspecting-the-images)
8. [[If something goes wrong](https://github.com/herrComputerVision/FusionX/wiki/FusionX-tutorial/_edit#8-if-something-goes-wrong)](#8-if-something-goes-wrong)

---

## 1. Open a terminal

Everything below is typed into a terminal. How you open one — and which one — depends on
your operating system. Start here, then keep the same window open for the rest of the
tutorial.

### Windows

Use the **Anaconda Prompt**, not Command Prompt or PowerShell.

1. Press the Windows key and type `Anaconda Prompt`.
2. Open **Anaconda Prompt (miniconda3)** — or **(anaconda3)**, depending on what you
   installed.

A window opens with `(base)` at the start of the line. That prefix means conda is active,
which is what makes the FusionX environment reachable. In a plain Command Prompt or
PowerShell window, `conda` is usually not on the path and every command below will fail
with *"not recognized as an internal or external command"*.

To move into your user folder before starting:

```bat
cd %USERPROFILE%
```

### macOS

Open **Terminal** — press `Cmd` + `Space`, type `Terminal`, hit Enter. (It also lives in
*Applications ▸ Utilities*.)

If your prompt does not show `(base)`, conda was installed without shell initialisation.
Activate it manually, adjusting the path to your install:

```bash
source ~/miniconda3/bin/activate
```

### Linux

Open a terminal.

### Check that conda is working

Whichever system you are on, run:

```bash
conda --version
```

If it prints a version number, you are ready. If it reports that the command was not
found, conda is not installed or not initialised — see [Installation](README.md#installation).

---

## 2. Download the sample data

Create a working folder and pull the whole dataset in one archive.

**macOS / Linux**

```bash
mkdir -p fusionx_tutorial && cd fusionx_tutorial
curl -L -o fusionx_tutorial.zip https://zenodo.org/api/records/19129303/files-archive
unzip fusionx_tutorial.zip && rm fusionx_tutorial.zip
```

**Windows (Anaconda Prompt)**

```bat
mkdir fusionx_tutorial
cd fusionx_tutorial
curl -L -o fusionx_tutorial.zip https://zenodo.org/api/records/19129303/files-archive
tar -xf fusionx_tutorial.zip
del fusionx_tutorial.zip
```

This gives you four TIFFs: `Exp1_membrane.tif`, `Exp1_nuclei.tif`, `Exp2_membrane.tif`
and `Exp2_nuclei.tif`. Keep the filenames exactly as they are — the next section explains why.

---

## 3. How FusionX finds your experiments

FusionX does not take input paths as arguments. It scans **the directory you launch it
from** for `.tif` files and pairs them by name:

| Pattern | Example | Role |
| --- | --- | --- |
| `<name>_membrane.tif` | `Exp1_membrane.tif` | Membrane / boundary channel |
| `<name>_nuclei.tif` | `Exp1_nuclei.tif` | Nuclei channel |

Everything before `_membrane` or `_nuclei` becomes the experiment name, so the sample data
gives you two experiments: `Exp1` and `Exp2`.

Three rules follow from this, and they cause most first-run problems:

- **Both halves are required.** An experiment with only a membrane or only a nuclei file is
  skipped.
- **The suffixes are case-sensitive and exact.** `Exp1_Nuclei.tif` or `Exp1_nucleus.tif`
  will not be picked up.
- **Only the current directory is scanned.** Subfolders are ignored.

---

## 4. Run FusionX

Activate the environment you created during [installation](README.md#installation), then
launch FusionX from inside the data folder. The commands are identical on all three
systems:

```bash
conda activate fusionx     # <TODO: confirm env name from the Installation section>
cd fusionx_tutorial
FusionX                    # <TODO: confirm the exact launch command>
```

Your prompt should now start with `(fusionx)` instead of `(base)`. Running FusionX outside
that environment is the most common setup problem — Cellpose and the CellX weights are only
visible from within it.

FusionX clears the terminal and prints one line per stage:

```
28/07/2026 14:02:11-FusionX: Welcome to FusionX
28/07/2026 14:02:11-FusionX: Number of experiment in this path: 2
28/07/2026 14:02:13-FusionX: Preprocessing experiments: 2/2
28/07/2026 14:03:47-FusionX: Segmenting nuclei: 2/2
28/07/2026 14:12:05-FusionX: Segmenting cells: 2/2
28/07/2026 14:14:38-FusionX: Validating segmentations: 2/2
28/07/2026 14:15:52-FusionX: Exporting results: 2/2
28/07/2026 14:15:56-FusionX: Cleaning up
28/07/2026 14:15:57-FusionX: Thank you for using FusionX
```

`Number of experiment in this path: 2` is your confirmation that both experiments were
found. If it says `1`, stop and check the filenames.

Detailed logs go to `output.log` in the same folder, not to the console. Timings depend
heavily on your hardware — cell segmentation and nuclei recovery dominate the runtime, and
both are much faster on a GPU.

> **Want a faster first run?** Move the `Exp2_*.tif` files into a subfolder before
> launching. FusionX will then process `Exp1` only, and you can move them back later.

---

## 5. What you get

After the run, the working directory looks like this:

```
fusionx_tutorial/
├── Exp1_membrane.tif                    # your inputs, untouched
├── Exp1_nuclei.tif
├── Exp2_membrane.tif
├── Exp2_nuclei.tif
├── Exp1_FusionX_report.csv              # ← main result
├── Exp2_FusionX_report.csv              # ← main result
├── output.log
├── analysis_Exp1/
│   ├── Exp1_membrane.tif                # preprocessed copy used by the pipeline
│   ├── Exp1_nuclei.tif
│   ├── Exp1_cell_nuclei_count.parquet   # one row per cell–nucleus pair
│   ├── Exp1_nuclei_instances_COM.tif    # nuclei instance labels
│   ├── Exp1_cell_instances.tif          # cell instance labels
│   └── Exp1_unassigned_nuclei.tif       # nuclei not assigned to any cell
└── analysis_Exp2/
    └── ...
```

The cleanup step at the end of the run deletes the intermediate subfolders
(`membrane_tiles/`, `nuclei_segmentation/`, `segmentation_validation/`,
`nucleus_centric_cells/`) once the results above have been written out.

`output.log` is overwritten on every run, so copy it aside if you want to keep it.

---

## 6. Reading the report

`Exp1_FusionX_report.csv` holds two tables side by side, separated by two empty columns.

**Left block — distribution of nuclei per cell**

| Column | Meaning |
| --- | --- |
| `nuclei_per_cell` | Number of nuclei in a cell |
| `cell_count` | How many cells have that many nuclei |
| `total_nuclei` | Nuclei accounted for by those cells |

The last row of this block is labelled `TOTAL` and gives total cells and total assigned nuclei.

**Right block — per-cell detail**

| Column | Meaning |
| --- | --- |
| `cell_id` | Cell instance ID (matches `*_cell_instances.tif`) |
| `nuclei_ids` | Comma-separated nucleus IDs inside that cell |
| `nuclei_count` | Length of that list |

Here are the first rows of the real `Exp1_FusionX_report.csv`:

| nuclei_per_cell | cell_count | total_nuclei | | | cell_id | nuclei_ids | nuclei_count |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 25 | 25 | | | 1 | "1" | 1 |
| 2 | 4 | 8 | | | 2 | "3" | 1 |
| 3 | 1 | 3 | | | 3 | "7" | 1 |
| 5 | 1 | 5 | | | 4 | "9,12,14" | 3 |
| 10 | 1 | 10 | | | 5 | "10" | 1 |
| 13 | 1 | 13 | | | 6 | "11" | 1 |
| TOTAL | 33 | 64 | | | 7 | "13" | 1 |
| | | | | | … | … | … |

Reading the left block: **Exp1 contains 33 cells holding 64 assigned nuclei.** Twenty-five
cells are mononucleated and eight are syncytia — four with 2 nuclei, and one each with
3, 5, 10 and 13. The largest is cell 19, which pools 13 nuclei
(`33,34,35,36,39,40,42,43,44,45,47,50,51`).

`Exp2_FusionX_report.csv` is built the same way and reports **69 cells and 97 nuclei**:
58 mononucleated cells, 4 binucleated, 2 with 3 nuclei, 2 with 4, 2 with 5, and one cell
with 7.

Three things to expect when you open these files:

- **Only observed counts appear.** Exp1 jumps from 3 nuclei to 5 because no cell in that
  image has exactly 4.
- **The two blocks have different lengths.** The left block ends at `TOTAL`; the right block
  keeps going for one row per cell (33 rows for Exp1, 69 for Exp2), so the left-hand cells
  are blank below the total.
- **Cell IDs are not always consecutive.** Exp2 runs from 1 to 71 with gaps, because some
  candidate cells are dropped during validation.

---

## 7. Inspecting the images

Open the outputs in Fiji or napari to see what the numbers correspond to:

- `Exp1_cell_instances.tif` — each cell drawn with its own label value. Load it on top of
  `Exp1_membrane.tif` and colour it with a random LUT (Fiji: *Image ▸ Lookup Tables ▸ glasbey*)
  to check that syncytia are captured as single objects rather than split apart.
- `Exp1_nuclei_instances_COM.tif` — nuclei instances, useful for checking that Cellpose
  found roughly the right number of nuclei.
- `Exp1_unassigned_nuclei.tif` — nuclei that never made it into a cell. A handful is normal;
  a dense field of them means membrane segmentation underperformed on that image.

---

## 8. If something goes wrong

Every stage of the run is logged in detail to `output.log`, in the same folder you launched
FusionX from. The console only shows the headline progress lines, so that file is the place
to look when a run behaves unexpectedly — search it for `ERROR`, and the first hit is
usually the real cause.

`output.log` is overwritten on every run, so copy it aside before rerunning. If you open an
issue, attach it along with the command you ran.