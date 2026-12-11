---
name: |
  magic-from-paper
description: |
  Turn a published paleomagnetic or rock-magnetic paper and its supplementary files into a MagIC (earthref.org/MagIC) Data Model 3.0 upload file, validated with PmagPy, plus a report of every inferred value and gap. Load whenever the user wants to get a paper's data into MagIC — "make a MagIC contribution from this paper", "convert these supplement tables to MagIC format", "build an upload file for this DOI", "put Smith et al. 2023 into MagIC" — even if they only attach a PDF and spreadsheet without naming MagIC tables, and also for archiving legacy or compiled paleomag/paleointensity/geochronology results in MagIC. Adapted from the earthref/MagIC magic-from-paper skill for Emmy (CNRS) / Vibe Enterprise.
---

# Paper + supplement → MagIC upload file

The goal is a single tab-delimited MagIC 3.0 text file (tables separated by
`>>>>>>>>>>` lines) that drops straight into the MagIC upload tool, built only
from what the paper and supplement say, with every inference made visible.

Two outputs, always:
1. `<FirstAuthorYear>_MagIC.txt` — the upload file.
2. `<FirstAuthorYear>_MagIC_report.md` — sources, inferred values, gaps, and the
   validation result. This is what lets a data manager trust the file, so it
   matters as much as the file itself.

## Ground rules

- **Data come from the paper, not from you.** Numbers are transcribed or
  converted, never estimated. Don't digitize figures, don't back-calculate a
  missing statistic unless the paper gives everything needed and you say so.
- **Infer where safe, and flag it.** Fill a value the text pins down
  unambiguously (a method code from a clearly described procedure, a lithology
  from "basaltic lava flows", a location bounding box from site coordinates).
  Record each inference in the report with the sentence or table that justifies
  it. When two readings are plausible, use the coarser one and flag it, or leave
  it blank and list it as a gap.
- **Keep rejected data.** Sites/specimens the authors excluded go in with
  `result_quality` = `b` and a reason, not dropped.
- **SI units.** MagIC stores tesla, kelvin, Am². Papers use µT, mT, °C, emu.
  Convert deliberately and record each conversion in the report.
- **Ages are magnetization ages.** The age on site and location rows is the
  authors' best estimate of when the magnetization was acquired, not the rock's
  age, whenever the two differ (secondary/remagnetized results, overprints).
  Rock ages go in the ages table.

## Workflow

### 1. Set up

Work in a scratch directory with `work/tables` and `work/out`. For validation,
use a Python environment with PmagPy installed (`pip install pmagpy json5`).
The original helper scripts (column/vocabulary/method-code lookup, upload
builder, bedding inference, contribution comparison) live in the upstream repo
at `github.com/earthref/MagIC/tree/main/skills/magic-from-paper/scripts` and
can be fetched from raw.githubusercontent.com when needed; they check against
the live MagIC data model and fall back to PmagPy's bundled copy.

### 2. Read everything first

Read the whole paper (uploaded PDFs are read directly), then every supplement
file. Before building anything, note:

- citation: authors, year, title, journal, **DOI**
- for the contribution table: the lab(s) where measurements were made,
  grants in the acknowledgments/funding statement, the corresponding author's
  ORCID or email, and data repositories in the Data Availability statement
- the locations and how sites/samples/specimens are named
- the methods: sampling, orientation, demagnetization, fitting, paleointensity
  protocol and selection criteria, dating methods, corrections applied
- which tables/files hold which results, and at what level (location, site,
  sample, specimen, measurement)
- coordinate systems reported (geographic, tilt-corrected, both)
- units used in each table, and any stated multipliers in column headers

Supplements in instrument formats (JR6, 2G, CIT, SIO, HUJI, LDEO, PMD, …)
should be converted with PmagPy, not hand-mapped. If the supplement already
contains MagIC files (e.g. `magic_contribution_*.txt` in a data repository),
use them as the source for samples, specimens and measurements, but audit
them, don't copy them. Analysis notebooks or scripts in the supplement are the
best way to learn exactly how each published number was computed.

### 3. Map sources to MagIC tables

Know the MagIC hierarchy: contribution → locations → sites → samples →
specimens → measurements, plus ages. Go only as deep as the data go: if the
paper has site means and a pole, the upload is locations + sites (+ ages).
Build samples/specimens/measurements only from real sample-, specimen- or
step-level data.

**Sites follow the paper's own definition of a site.** In stratigraphic
studies that treat each sample level as a site, MagIC sites are the sample
levels (site name = sample name, with `height`), and section or locality means
are location rows, not one "site" per section.

For column names, vocabularies and method codes, use the lookup script (or the
live MagIC model) instead of memory — names and codes that look right often
aren't. Common paper-header → MagIC column mappings: D → dir_dec, I → dir_inc,
k → dir_k, α95 → dir_alpha95, N → dir_n_samples, B (µT) → int_abs (×1e-6).

### 4. Build the tables as CSVs

Start with `contribution.csv` (one row: reference DOI, lab_names, funding,
author, supplemental_links, description). `lab_names` must match the MagIC
vocabulary exactly; `funding`/`supplemental_links` use `Name[https://url]`
items. Then write one CSV per data table into `work/tables/` — `locations.csv`,
`sites.csv`, `samples.csv`, `specimens.csv`, `measurements.csv`, `ages.csv` —
with MagIC column names as headers. Build them with pandas reading the
supplement files directly (not by retyping numbers), so transcription errors
can't creep in and the conversions are explicit in code. Example:

```python
import pandas as pd
raw = pd.read_excel("supp/TableS1.xlsx", header=2)
sites = pd.DataFrame({
    "site": raw["Site"], "location": "Laki", "lat": raw["Lat (°N)"], "lon": raw["Long (°E)"],
    "dir_dec": raw["D"], "dir_inc": raw["I"], "dir_k": raw["k"], "dir_alpha95": raw["α95"],
    "dir_n_samples": raw["N"], "dir_tilt_correction": 100,
    "int_abs": raw["B (µT)"] * 1e-6, "int_abs_sigma": raw["σB (µT)"] * 1e-6,
    "result_type": "i", "result_quality": "g", "citations": "This study",
    "method_codes": "LP-DIR-T:DE-BFL:DE-FM",
})
sites.to_csv("work/tables/sites.csv", index=False)
```

When results are only in PDF tables, extract them (pdfplumber), save the
extracted table as CSV, and build from that file; spot-check several rows
against the PDF by eye, because PDF extraction misaligns columns and drops
minus signs.

Keep a running list of inferred values and gaps for the report.

### 5. Build and validate

Assemble the upload file from the CSVs and validate it: normalize
longitudes/declinations to 0–360, fill measurement bookkeeping columns, check
the contribution row, column names, method codes, vocabularies, parent links,
unit plausibility and VGP consistency, and run PmagPy's Data Model 3.0
validation. The upstream `build_upload.py` does all of this. Fix every
**error** and rerun until there are none. Read every **warning** and either
fix it or explain it in the report. A VGP mismatch warning usually means a
sign error, a lat/lon swap, or a VGP computed from the other coordinate system.

### 6. Cross-check against the paper

Recompute every location-level result you can (means, VGP poles, k, α95, n)
from your own site rows and put the comparison in the report. Before handing
over, compare the built tables with the paper: row counts per table match the
number of sites/specimens reported (accepted + rejected); a few values per
table, chosen from the start, middle and end, match exactly after unit
conversion; location means/poles match the paper's text and abstract; every
site has coordinates and an age.

### 7. Write the report and deliver

Write `<FirstAuthorYear>_MagIC_report.md` with this structure:

```markdown
# MagIC upload: <short citation>
DOI: <doi>

## Contribution metadata
## Contents            (table: MagIC table | rows | built from)
## Inferred values     (each: where it went, what, justifying quote/table)
## Gaps                (what MagIC wants that the paper doesn't give)
## Corrections to source data   (only when reusing the authors' MagIC files)
## Errors in the paper         (only when found: as printed | recomputed | evidence)
## Unit conversions    (each: column, from → to)
## Validation          (errors: 0; warnings and handling)
## Next steps
```

Deliver the upload file and the report. Summarize in a couple of sentences:
what's in the file, how many inferences and gaps to review, and whether
validation was clean.

## Reference material

Deep-dive references from the upstream skill (fetch from
`raw.githubusercontent.com/earthref/MagIC/main/skills/magic-from-paper/references/`):
`tables-and-columns.md` (hierarchy, units, column map, tilt correction, ages),
`method-codes.md` (code families and safe inferences), `measurements.md`
(instrument-format converters), `paleomag-essentials.md` (orientation/tilt
conventions, PCA, Fisher/Kent statistics, VGP/dp/dm/VADM, field tests,
paleointensity statistics — condensed from Tauxe's *Essentials of
Paleomagnetism*), `auditing-author-files.md` (checklist when reusing the
authors' own MagIC files), `contribution.md` (contribution row formats).
