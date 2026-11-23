# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A doctoral research notebook, not a software project. There is no build, lint or test step. It holds weekly progress memos (Markdown), lab-meeting documents, and a Systematic Literature Review (SLR) on boarding and alighting at BRT stations (`progress/SLR/`), run as a set of Excel/CSV working files plus small Python scripts. A second workstream, passenger head detection from video, is documented in a Claude artifact ("Head Detection Pipeline"), not in this repo.

- `progress/yyyy-mm-dd.md`: weekly memos. Format: `# weekly progress` header (date, laboratory, progress overview), Table of content, topic sections, New terms, Additional notes, References. `2026-10-05.md` is the SLR memo and its "Additional notes" holds dated `Memo (dd/mm)` entries; `2026-11-23.md` is a blank template with the same structure.
- `lab_meeting_documents/`: PDFs and notes for the weekly lab meeting.
- `progress/SLR/`: everything for the SLR (below).

## Python environment

Windows, PowerShell. Use the repo virtual environment (Python 3.11, pandas, openpyxl; see `requirements.txt`):

```
.venv\Scripts\python.exe progress\SLR\<script>.py
```

Run SLR scripts with `progress/SLR` as the working directory, because they read and write relative paths. The venv has no PDF library; text from downloaded PDFs was extracted with a global Python that has `pdfplumber`, run in isolated mode (`-I`), with output encoding set to UTF-8.

## SLR pipeline and files (`progress/SLR/`)

PRISMA 2020 reporting, Wohlin snowballing. Order of work and the file that records each step:

1. `prior_inventory.xlsx` (frozen): 15 prior articles P001-P015 with `on_topic` labels; used as the benchmark set, never as a shortcut around the search.
2. `protocol.md` (versioned, currently v0.5 with a change-log table): PICOC, research questions, two-tier scope (core = BRT; transferable = metro, rail, conventional bus), eligibility, screening and full-text reasons, quality checklist (Q1-Q5). Every change needs a new version and a change-log row.
3. `search-log.md`: the audit trail for every search version (v0.1-v0.3, v0.3 frozen), hit counts, benchmark recall, precision and BRT coverage checks, merge counts, the screening result and deviations. Keep it and the memo consistent: counts live in both.
4. `scopus_*.csv`, `wos_*.csv`, `merged_v03.csv`: raw exports and the deduplicated 601 records.
5. `screening_sheet.xlsx` (FINAL, do not edit): title/abstract decisions on 601 records (423 exclude, 84 maybe, 94 include). `screening_key.csv` links `screen_id` (S###) to `rec_id` and `prior_id`; it was kept closed until screening ended.
6. `fulltext_sheet.xlsx`: the 178 include/maybe records (ids F001-F178; the first 20 are a seeded pilot batch). The yellow columns are filled by the author.
7. `appraisal_sheet.xlsx`: one row per included study, Q1-Q5 scored 1 / 0.5 / 0 / NA, formulas for the total and percentage.
8. `fulltext_pdfs/`: downloaded PDFs named `<ft_id>_<screen_id>.pdf` (for example `F001_S094.pdf`). Git ignores the PDFs; only its `README.md` is tracked.

IDs link everything: `P###` prior article, `S###` screening id, `F###` full-text id. Companion reports of one study (conference plus journal version) are counted once: S354/S407 and S051/S423.

## Rules that are easy to break

- **Do not load and save the author's Excel files with openpyxl.** After Excel saves them they carry a data-validation extension (the dropdown that points to the `lists` sheet) that openpyxl drops. Read them with pandas, or edit the XML inside the zip directly (as done for two tier cells in `fulltext_sheet.xlsx`). Otherwise ask the author to type the change in Excel. Check for a `~$<name>.xlsx` lock file first and do not commit lock files.
- The `SLR-*.py` generators are one-time. `SLR-screening-sheet.py` overwrites its output, and `SLR-fulltext-sheet.py` and `SLR-appraisal-sheet.py` refuse to if the file exists. Do not rerun them on a file the author has started filling.
- Exclusion reasons are fixed lists (screening: 8 reasons in `search-log.md`; full text: 7 reasons in protocol section 7), one per excluded record, chosen from the Excel dropdown. A record with no full text is excluded with reason 1 and reported in PRISMA as "reports not retrieved".
- Post-hoc edits to decisions are deviations: log the original and the new value in `search-log.md` (as done for S496 and S288).
- Commit only when asked; the author sometimes commits themselves. In PowerShell 5.1, quotation marks inside a `git commit -m` message can break the arguments, so write messages without them.
- Reports and memos for the supervisor are plain, non-technical English: Done / Doing / To Do / Error, brief.
