# EFTC Lexical Coverage — Independent Reanalysis

An independent re-run and data/content verification of the lexical-coverage
paper *"Are Chinese finance undergraduates ready for English-medium
instruction? Evidence from lexical coverage analysis of English finance
textbooks"*, based on the original [EFTC](../EFTC) research repository
(English Finance Textbooks Corpus: 94 textbooks / 19 finance courses /
~16.35M tokens).

This is a clean-room reimplementation — the coverage/overlap code in `src/`
was written from the paper's own method description (Section 4.2.2), not
copied from the original repo's scripts, so it serves as an independent check
rather than a re-run of the same code.

## What's here

```
data/
  wordlists/        raw Level-1 word lists (HSWL, CET-4, CET-6, AWL, NAWL,
                     AVL) + the EFTC corpus frequency file (word -> count;
                     no raw textbook text, so no copyright concerns)
  cached_results/    the original pipeline's own cached output CSVs, used to
                     check tables whose raw inputs no longer exist (see report)
src/
  coverage_lib.py            core metric implementations
  run_level1_reproduction.py from-scratch reproduction of every table cell
                              that raw data in the repo supports
  paper_tables.py             every number transcribed from paper.md
  verify_cached_tables.py    cross-checks paper.md against cached pipeline
                              output for tables that need missing inputs
  check_citations.py         flags in-text citations with no reference entry
report/
  verification_report.md     full write-up: findings, severity, line numbers
output/
  *.csv                       generated verification results (git-tracked so
                               the findings are visible without re-running)
```

## Headline result

No numeric transcription errors: 64 independently-checked table cells across
Tables 2, 4–10 all match the paper exactly. One real Discussion-section
numerical error was found (AVL's "additional 18,558 words" claim should be
~7,352), six in-text citations are missing from the reference list, and the
Level 2–6 word-family-expanded word lists needed to fully re-derive Tables
3/6–9 from scratch are no longer present in the source repository — only the
pipeline's cached output is. Full details in
[`report/verification_report.md`](report/verification_report.md).

## Running it

```bash
cd src
python3 run_level1_reproduction.py
python3 verify_cached_tables.py
python3 check_citations.py ../../EFTC/paper/paper.md   # requires the original EFTC repo checked out alongside this one
```

Python 3, standard library only — no dependencies to install.
