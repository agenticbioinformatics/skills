---
name: biodata-explore
description: Use when the user points to a biological dataset and wants a quick exploratory analysis ("explore this dataset", "what is in this file", "summarise this h5ad/VCF/FASTA/CSV"). Checks format and size, estimates if the machine can handle it, then writes a minimal Python script that reports metadata, contents, entry/sample counts, column names and data types in a short report (max 200-250 words) plus one simple figure if possible.
---

# Biological Dataset Exploration

## 1. Check format and size (before any code)

- Get the dataset path from the prompt (ask if missing). Detect the format
  from the first bytes/lines, not just the extension (`file`, `head`, `zcat | head`).
- Get size (`du -h`, file count for directories) and resources (`free -h`, `nproc`, free disk).
- Estimate memory (~2-5x uncompressed size for tables, ~5-10x for `.gz`
  text, rows x cols x 8 bytes for dense matrices) and tell the user in 1-2 lines:
  fits in < ~50 % free RAM → load fully; otherwise stream or subsample
  (`nrows`/`chunksize`, `backed="r"`, `pysam` iteration, headers only);
  unrealistic → stop and explain what is needed.
- Check required libraries (prefer pandas + matplotlib; anndata, h5py,
  pysam, Bio only if needed). Do not install without asking.

## 2. Write the script

Write `explore_<name>.py` in the working directory (not the data folder);
usage `python explore_<name>.py <dataset> [outdir]`. It reports:

- **Metadata** — format, size, compression, headers/comments, embedded attributes.
- **Content** — main table/matrix and side tables (`obs`/`var`, INFO/FORMAT, layers).
- **Counts** — entries (rows, variants, reads, sequences) and samples (columns, cells).
- **Columns and types** — names, dtypes, missing values (truncate long lists).
- **`report.md`** — max 200-250 words covering all of the above and whether
  the data was subsampled; enforce the limit in code.
- **`figure.png`** (if possible) — one simple plot, e.g. numeric histogram,
  per-sample totals, sequence lengths, variants per chromosome, missingness.

Keep it minimal: top-to-bottom script, no classes, no extra error handling, < 100 lines.

## 3. Run, check, report back

Run it and fix errors; check `wc -w report.md`, sanity-check counts on a
sample, and view the figure. Show the user the report, the output paths and
the feasibility note. Do not go beyond exploration unless asked.
