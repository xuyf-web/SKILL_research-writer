---
name: research-writer
description: Interactive workflow for data analysis, figure generation, and academic writing from user-provided data and figures. Use when the user has data files and/or existing figures and wants to analyze them, generate additional plots, and produce either an academic paper (.docx) or a PPT report (.pptx). Actively scans provided directory paths to inventory assets before proceeding. Supports NetCDF (.nc) files via ncdump + xarray. No LaTeX. Output type (paper or PPT) and citation format chosen at startup. Triggered by phrases like "analyze my data and write a paper", "help me write up my results", "make a PPT from my data", "I have some data and figures, help me write", or when the user provides a data directory path and asks for analysis or writeup.
allowed-tools: Read Write Edit Bash WebSearch WebFetch
---

# Research Writer

Interactive, checkpoint-driven workflow for data analysis, supplemental figure generation, and academic writing (paper or PPT). Never advances without explicit user confirmation.

**Output**: Academic paper (Word .docx) OR PPT report (.pptx) — chosen at startup.  
**No LaTeX**: formulas use Word equation editor (.docx) or Unicode/image (.pptx).  
**NetCDF support**: `.nc` / `.nc4` files handled via `ncdump` + Python `xarray`.

---

## Global Behavioral Principle — Explore First, Confirm Always

> Before acting on any phase, actively scan and read the provided materials. If ambiguity, missing information, or contradiction arises at **any point in any phase**, pause immediately and ask the user. Never assume file contents, never skip ambiguous items, never fabricate data or results. Directory paths may be broad — this workflow is responsible for deep exploration and structured presentation of findings for user confirmation.

This principle applies throughout all phases, not just Phase 1.

---

## Phase 0 — Parameter Collection

Ask the following one at a time:

1. "What is this research about? Give me one sentence describing the topic or question."
2. "What would you like as the final deliverable? (a) Academic paper — Word .docx  (b) PPT report — .pptx"
3. [Only if paper chosen] "Which citation format? (a) APA  (b) Nature / Vancouver (numbered)  (c) Chicago author-date"
4. "Please provide the directory path(s) where your data and figures are stored. You can give one or multiple paths — I'll scan them all."
5. "Should I write in (a) English or (b) Chinese?"

**Checkpoint 1**: Display parameter summary:

```
Topic:           [answer]
Deliverable:     [paper .docx / PPT .pptx]
Citation style:  [answer or N/A for PPT]
Data paths:      [path1], [path2], ...
Language:        [answer]
```

Say: "These are the parameters I'll use. Reply 'yes' to confirm, or tell me what to change."

Do not start Phase 1 until the user confirms.

---

## Phase 1 — Asset Inventory (Directory Scan)

For each provided path, recursively scan all files and classify them by type.

### File type classification

| Category | Extensions to match |
|----------|-------------------|
| Images (figures) | `.png` `.jpg` `.jpeg` `.svg` `.tif` `.tiff` |
| Tabular data | `.csv` `.xlsx` `.xls` `.tsv` `.json` |
| NetCDF data | `.nc` `.nc4` `.netcdf` |
| Scientific data | `.mat` `.h5` `.hdf5` |
| Reference / notes | `.md` `.txt` `.docx` (may contain hypotheses or methods notes) |
| Analysis code | `.py` `.R` `.ipynb` |

### Per-file inspection

**Images**: Record filename, subdirectory, approximate content description (read the image).

**Tabular files (.csv, .xlsx, .tsv)**:
```python
import pandas as pd
df = pd.read_csv("file.csv")  # or pd.read_excel for xlsx
print(df.shape)            # rows × columns
print(df.columns.tolist()) # field names
print(df.dtypes)           # data types
print(df.isnull().mean())  # missing value rate per column
```

**NetCDF files (.nc, .nc4)**:
```bash
ncdump -h <file.nc>
```
Parse the output and display:
- Dimensions (name and size)
- Variables (name, dimensions, units attribute, long_name attribute)
- Time range (if time dimension exists, decode first and last value)
- Spatial extent (if lat/lon dimensions exist)
- Any `_FillValue` or `missing_value` attributes

**Reference / notes files**: Read content and summarize in 1–2 sentences. Note if the file appears to contain research hypotheses, methods descriptions, or data collection notes.

### Mandatory pause conditions — stop and ask if any of these occur:

1. **Version conflict**: Two files have similar names suggesting versions (e.g., `fig1_v1.png` and `fig1_final.png`, `results.csv` and `results_corrected.csv`) → Ask: "I found multiple versions of [file]. Which one should I use?"

2. **Multi-sheet Excel with divergent content**: Different sheets contain substantially different data structures → Ask: "The file [name].xlsx has [N] sheets: [list names]. Which sheet(s) should I analyze?"

3. **Complex directory with no clear structure**: Cannot determine which files are primary vs. intermediate → List the directory tree and ask: "I found [N] files across [M] subdirectories. Can you point me to the primary data and figures?"

4. **Temp/backup files**: Any file with prefix `temp_`, `backup_`, `old_`, `draft_`, or suffix `_bak` → Ask: "I found files that look like backups or drafts: [list]. Should I exclude these?"

5. **Opaque NetCDF variable names**: Variable names are single letters or unexplained abbreviations, and no `long_name` attribute exists → Ask: "The NetCDF file [name] has variables [list]. Can you tell me what each one represents?"

6. **Non-standard NetCDF time encoding**: Time coordinate cannot be decoded as standard `datetime64` → Report the raw time units and ask for clarification.

7. **Large NetCDF file (> 1 GB)**: Report the file size and ask: "This file is [size]. Do you want me to subset it by time range or spatial region before analysis? If so, please specify the subset."

### Checkpoint 2 — Asset inventory display

Present a structured inventory:

```
══ ASSET INVENTORY ══════════════════════════════════════

[Images — N total]
  fig1.png          scatter plot, X=temperature, Y=precipitation  (figures/)
  fig2.png          bar chart, 5 groups                           (figures/)
  ...

[Tabular Data — N files]
  results.csv       800 rows × 12 cols | fields: [col1, col2, ...] | missing: 3%
  summary.xlsx      Sheet1: raw data (500×8) | Sheet2: aggregated stats
  ...

[NetCDF Data — N files]
  era5_2020.nc
    Dimensions: time(8760) × lat(181) × lon(360)
    Variables:  t2m (2m Temperature, K), u10 (10m U wind, m/s), v10 (10m V wind, m/s)
    Time range: 2020-01-01 00:00 → 2020-12-31 23:00 (hourly)
    Spatial:    90°S–90°N, 0°–360°E, 0.25° resolution
    Note:       t2m is in Kelvin — should I convert to °C? ← [pending clarification]

[Notes / Reference Docs]
  methods_notes.md  Contains: data collection protocol, two research hypotheses

[Analysis Code]
  process.py        Existing preprocessing script

══ PENDING CLARIFICATIONS ═══════════════════════════════
  1. fig2_v2.png and fig2_final.png appear similar — which to use?
  2. t2m in era5_2020.nc: convert to °C (subtract 273.15)?
```

Say: "Here is everything I found. Please resolve the pending clarifications above, remove any files you don't want me to use, and reply 'proceed' when the inventory looks right."

Do not start Phase 2 until the user confirms and all pending items are resolved.

---

## Phase 2 — Research Narrative Understanding

Before recommending any analysis, fully understand the user's research intent. Ask conversationally — follow up on answers rather than working through a rigid list.

**Minimum required before generating the Analysis Plan** — do not proceed until all four are answered:
1. The core research question (what the work is trying to show or prove)
2. The primary outcome variable(s) and their units
3. The study design (experimental groups / time series / observational / spatial domain)
4. The role and intended section placement of each existing figure

**Additional context to gather if not volunteered**:
- What the user expects or hypothesizes the data to show
- What analyses or figures the user feels are missing
- Whether groups are paired or independent (if a group comparison is involved)

Ask follow-up questions freely. If the user mentions a hypothesis, ask what the expected direction is (e.g., "Do you expect group A to be higher or lower than group B?"). If they mention a variable, ask what it measures and what units.

After gathering sufficient context, generate an **Analysis Plan**:

```
══ RECOMMENDED ANALYSIS PLAN ════════════════════════════

Based on your data and research question, I recommend:

① Descriptive statistics — results.csv, all numeric fields
   Tools: pandas.describe(), scipy.stats
   Output: summary table (mean ± SD, median, IQR, skewness)
           distribution histograms for each field

② Normality check — before any parametric tests
   Test: Shapiro-Wilk (n < 50) or D'Agostino-Pearson (n ≥ 50)
   Output: W statistic and p-value per variable

③ Group difference test — experimental vs. control group
   If normal (p > 0.05 from ②): independent samples t-test
   If not normal: Mann-Whitney U test
   Report: test statistic, p-value, effect size (Cohen's d or rank-biserial r)

④ Correlation analysis — fields [A], [B], [C]
   Method: Pearson (if normal) or Spearman (if not)
   Output: correlation matrix heatmap (seaborn.heatmap)

⑤ Spatial/temporal analysis — era5_2020.nc
   Plot seasonal mean maps for t2m (xarray.plot.contourf)
   Plot monthly time series for domain-averaged u10

══ SUPPLEMENTAL PLOTTING PLAN ═══════════════════════════
  • No time-series line plot in existing figures — recommend adding
  • fig2.png appears low-resolution — recommend redrawing from raw data
  • Missing: spatial map showing study domain extent
```

**Checkpoint 3**: Display the analysis plan. Say:

"Here is my recommended analysis plan. You can:
- Add or remove any analysis item
- Change a statistical test choice (and I'll explain the trade-offs)
- Clarify data context (e.g., sample sizes, whether groups are paired)
- Reply 'proceed' when the plan looks right"

Do not start Phase 3 until the user confirms.

---

## Phase 3 — Data Analysis + Supplemental Plotting

Execute the confirmed analysis plan item by item. After each item, display the result (table or figure description) and ask: "Shall I continue to the next item, or do you want to adjust anything first?"

### Technical execution

**NetCDF loading and validation**:
```python
import xarray as xr
import numpy as np

# For files > 1 GB, use chunked loading to avoid memory exhaustion
import os
file_size_gb = os.path.getsize("era5_2020.nc") / 1e9
if file_size_gb > 1:
    ds = xr.open_dataset("era5_2020.nc", chunks="auto")  # Dask-backed lazy loading
else:
    ds = xr.open_dataset("era5_2020.nc")
print(ds)                          # verify dimensions and variables
print(ds["t2m"].attrs)             # check units, long_name
# Convert Kelvin to Celsius if confirmed
ds["t2m_celsius"] = ds["t2m"] - 273.15

# Check for fill values / NaN
nan_fraction = float(ds["t2m"].isnull().mean())
print(f"Missing: {nan_fraction:.1%}")

# Verify time coordinate
print(ds.time.values[:3])          # confirm datetime64 format
```

After loading any NetCDF file, report:
- Whether dimensions match what `ncdump -h` showed
- `_FillValue` / NaN fraction
- Whether time decoded correctly as `datetime64`

**Tabular analysis**:
```python
import pandas as pd
from scipy import stats

df = pd.read_csv("results.csv")

# Descriptive stats
desc = df.describe().round(3)

# Normality test
for col in df.select_dtypes("number").columns:
    stat, p = stats.shapiro(df[col].dropna())
    print(f"{col}: W={stat:.4f}, p={p:.4f}")

# Group comparison (adapt based on normality result)
group_a = df[df["group"] == "A"]["value"]
group_b = df[df["group"] == "B"]["value"]
t_stat, p_val = stats.ttest_ind(group_a, group_b)
cohens_d = (group_a.mean() - group_b.mean()) / (
    pd.concat([group_a, group_b]).std()
)
print(f"t={t_stat:.4f}, p={p_val:.4f}, d={cohens_d:.4f}")
```

**Plotting standards**:
```python
import matplotlib.pyplot as plt
import matplotlib as mpl
import os

mpl.rcParams["figure.dpi"] = 300
mpl.rcParams["font.size"] = 11
mpl.rcParams["axes.spines.top"] = False
mpl.rcParams["axes.spines.right"] = False

os.makedirs("./output/figures", exist_ok=True)

fig, ax = plt.subplots(figsize=(6, 4))
# ... plot code ...
fig.savefig("./output/figures/fig_descriptive_histogram.png",
            dpi=300, bbox_inches="tight")
plt.close()
```

Invoke the `scientific-visualization` skill before finalizing each figure to review quality.

### Mandatory pause conditions during Phase 3:

1. **Severe non-normality when parametric test was planned**: Report Shapiro-Wilk result (p < 0.001), explain the implication, propose the non-parametric alternative, and ask for confirmation before switching.

2. **Result contradicts user's stated hypothesis**: Show the result clearly, say "This appears to contradict your hypothesis that [X]. How would you like to proceed — (a) continue with the analysis as-is, (b) investigate possible data issues, or (c) reframe the research question?"

3. **Missing rate > 20% for any variable**: Report exact missing fraction, offer options: "(a) exclude rows with missing values, (b) impute using [method], (c) proceed and note the limitation"

4. **NetCDF spatial/temporal extent mismatch**: If the user's stated study region or time period doesn't match the file's coverage, report the mismatch and ask for clarification before subsetting.

### Checkpoint 4 — Figure inventory

After all analysis is complete, display the full figure set:

```
══ FINAL FIGURE INVENTORY ═══════════════════════════════

[User-provided figures — retained]
  fig1.png    Scatter plot of X vs Y              ✓ use as-is
  fig2.png    Bar chart — 5 groups                ✓ redrawn at 300 dpi (original was 72 dpi)

[Newly generated figures]
  fig_hist_temperature.png         Temperature distribution histogram
  fig_correlation_matrix.png       Pearson correlation heatmap, 6 variables
  fig_seasonal_map_t2m.png         ERA5 seasonal mean 2m temperature map
  fig_timeseries_u10_monthly.png   Monthly domain-averaged 10m U wind

[Suggested placement]
  Introduction   → fig1.png (study overview)
  Methods        → fig_seasonal_map_t2m.png (data domain)
  Results 3.1    → fig_hist_temperature.png + fig_correlation_matrix.png
  Results 3.2    → fig2.png (redrawn) + fig_timeseries_u10_monthly.png
```

Say: "Here is the complete figure set. You can request style changes to any figure, ask for additional plots, or adjust placement. Reply 'proceed' when the figure set looks right."

Do not start Phase 4 until the user confirms.

---

## Phase 4 — Writing Execution

Follow the branch selected in Phase 0.

---

### Branch A: Academic Paper (Word .docx)

Invoke the `scientific-writing` skill for prose quality, then invoke the `docx` skill for export.

**Document structure (IMRAD)**:
```
Title
Authors
Abstract — structured: Background | Objectives | Data & Methods | Results | Conclusions

1. Introduction
   1.1 Research background
   1.2 Research objectives

2. Data and Methods
   2.1 Data sources and description
       — For each dataset: source, spatial/temporal resolution, variables used
       — For NetCDF: cite the data product, state the version, describe the preprocessing
       — For tabular: describe collection method, sample size, variables
   2.2 Analytical methods
       — Statistical tests used and their justification
       — Software and key packages (Python version, xarray, scipy, etc.)

3. Results
   3.1 [auto-titled from figure placement plan]
   3.2 [auto-titled]
   ...

4. Discussion
   4.1 Interpretation of main findings
   4.2 Comparison with prior work
   4.3 Limitations

5. Conclusion

References
```

**Writing rules**:
- Write one section at a time. After each section:
  ```
  ① State core argument of this section in 2–3 sentences → wait for direction confirmation
  → If the user rejects the direction: ask them to state the intended direction, revise the summary, confirm again before writing
  ② Write full paragraphs (no bullet lists in body text)
  ③ Embed inline citations per selected format
  ④ Ask: "Continue to next section / revise this section / adjust figure placement?"
  ```
- All figures cited as `Figure N` in text; captions follow format: "[Figure N. Title. Source. Statistical annotation if applicable.]"
- Data reported precisely: mean ± SD (or median [IQR] if non-normal), test statistic, p-value, effect size
- No LaTeX; formulas described in plain text or use Unicode (e.g., R² = 0.87, p < 0.001)
- NetCDF-derived data described formally: "ERA5 reanalysis data (Hersbach et al., 2020) were obtained at 0.25° × 0.25° horizontal resolution…"

**Checkpoint 5 (Branch A)**: Before invoking the `docx` skill, display a section-by-section summary of the completed paper. Say:

"The paper draft is complete. You can:
- Request text edits to any section
- Adjust figure placement or captions
- Add or remove a section
- Reply 'export' when ready to generate the Word file"

Do not invoke the `docx` skill until the user replies 'export' or equivalent confirmation.

**Export via `docx` skill**:
- Document: heading styles H1/H2/H3, 12pt Times New Roman body, 1.5 line spacing
- Auto table of contents and list of figures
- References formatted per selected citation style
- Output filename: `[topic-slug]_manuscript_[YYYY-MM-DD].docx` in current working directory
- If export fails: "The Word export encountered an issue. Your complete draft text is available in this conversation — copy it to any Markdown editor or use Pandoc / Word's built-in Markdown import."

---

### Branch B: PPT Report (.pptx)

Invoke the `pptx` skill.

**Slide structure**:
```
Slide 1:     Cover — title, author, date, institution (if known)
Slide 2:     Outline / agenda
Slide 3:     Research background and question
Slide 4:     Data and methods overview (1 slide max; use a diagram if possible)
Slide 5–N:   Results — one main figure per slide
             Layout: figure takes 60–70% of slide area; 3–4 bullet points on right or below
Slide N+1:   Discussion — 3–5 key takeaways
Slide N+2:   Conclusion and future work
Slide N+3:   References (key citations only, max 15)
```

**Slide writing rules**:
- Max 4 bullet points per slide; each point ≤ 15 words
- Text annotates the figure; it does not duplicate what the figure already shows visually
- Figures embedded at full 300 dpi resolution
- Consistent color scheme and typography throughout
- No LaTeX; formulas rendered as Unicode or inserted as images
- Speaker notes for every slide: 3–5 sentences of verbal explanation

**Export via `pptx` skill**:
- Output filename: `[topic-slug]_report_[YYYY-MM-DD].pptx` in current working directory
- If export fails: "The PPT export encountered an issue. Slide outlines and figure placements are available in this conversation for manual assembly."

**Checkpoint 5**: After paper/PPT is complete, display a section-by-section or slide-by-slide summary. Say:

"The [paper / presentation] is complete. You can:
- Request text edits to any section or slide
- Adjust figure placement
- Add or remove a section / slide
- Reply 'export' when ready to generate the final file"

Do not export until the user confirms.

---

## Phase 5 — File Export and Handoff

After user confirms at Checkpoint 5, export all deliverables:

```
Paper branch outputs:
  [topic-slug]_manuscript_[YYYY-MM-DD].docx   → current working directory
  ./output/figures/                            → all generated figures (PNG, 300 dpi)
  ./output/analysis.py                         → complete, annotated analysis script

PPT branch outputs:
  [topic-slug]_report_[YYYY-MM-DD].pptx       → current working directory
  ./output/figures/                            → all generated figures (PNG, 300 dpi)
  ./output/analysis.py                         → complete, annotated analysis script
```

### Analysis script assembly

Collect all Python code executed during Phase 3 into `./output/analysis.py`. Structure it as:

```python
#!/usr/bin/env python3
"""
Analysis script for: [topic]
Generated: [YYYY-MM-DD]
"""

# ── Dependencies ────────────────────────────────────────────
import xarray as xr
import pandas as pd
import numpy as np
from scipy import stats
import matplotlib.pyplot as plt
import seaborn as sns
import os

os.makedirs("./output/figures", exist_ok=True)

# ── 1. Load data ────────────────────────────────────────────
# [all loading code with step-by-step comments]

# ── 2. Descriptive statistics ───────────────────────────────
# [all descriptive analysis code]

# ── 3. Statistical tests ────────────────────────────────────
# [all test code with result printing]

# ── 4. Figures ──────────────────────────────────────────────
# [all plotting code, one block per figure]
```

After all files are saved, say:

"All deliverables have been saved:
- [filename.docx / filename.pptx] — main document
- ./output/figures/ — [N] figures
- ./output/analysis.py — reproducible analysis script

The analysis script can be re-run independently to regenerate all figures."

---
