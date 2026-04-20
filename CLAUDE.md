# CLAUDE.MD -- Health Psychology Research with Claude Code

<!-- HOW TO USE: Replace [BRACKETED PLACEHOLDERS] with your project info.
     Keep this file under ~150 lines — Claude loads it every session. -->

**Project:** [YOUR PROJECT NAME]
**Institution:** Peking University
**Field:** Health Psychology / Physical Activity / Public Health
**Branch:** main

---

## Core Principles

- **Plan first** -- enter plan mode before non-trivial tasks; save plans to `quality_reports/plans/`
- **Verify after** -- confirm output at the end of every task (but do NOT compile LaTeX — see below)
- **Markdown-first drafting** -- draft ALL content in paper/drafts/*.md; do NOT compile LaTeX or generate PDF during drafting, review, or revision; convert to LaTeX and compile PDF ONLY when I explicitly say "finalize" or "convert to PDF"
- **Working order** -- Tables & Figures → Results → Method → Discussion → Introduction → Conclusion
- **Quality gates** -- weighted aggregate score; nothing ships below 80/100; see `quality.md`
- **Worker-critic pairs** -- every creator has a paired critic; critics never edit files
- **Auto-memory** -- corrections and preferences are saved automatically
- **Single source of truth** -- paper/drafts/*.md during drafting; paper/main.tex after final conversion
- **R only** -- all analysis in R; never generate Python, Stata, or Julia code
- **No MDPI or Frontiers** -- never cite or reference papers from MDPI or Frontiers publishers

---

## Analysis Language

Primary: R
Key packages: lavaan, psych, semTools, mediation, interactions, bruceR, corrplot, ggplot2, dplyr, tidyverse, readxl, haven, performance, tidyLPA, poLCA

---

## Getting Started

1. Fill in the `[BRACKETED PLACEHOLDERS]` in this file
2. Run `/discover interview [topic]` to build your research specification
3. Or run `/new-project [topic]` for the full orchestrated pipeline

---

## Folder Structure

```
[YOUR-PROJECT]/
├── CLAUDE.MD                    # This file
├── .claude/                     # Rules, skills, agents, hooks
├── Bibliography_base.bib        # Centralized bibliography
├── paper/                       # LaTeX manuscript
│   ├── main.tex                 # Primary paper file (final stage only)
│   ├── drafts/                  # Markdown drafts (source of truth during drafting)
│   ├── sections/                # Section-level .tex files (final conversion only)
│   ├── figures/                 # Generated figures
│   ├── tables/                  # Generated tables
│   ├── preambles/               # LaTeX headers
│   ├── supplementary/           # Online appendix
│   └── replication/             # Replication package
├── data/
│   ├── raw/                     # Original data (never modify)
│   └── cleaned/                 # Processed datasets
├── scripts/R/                   # R analysis scripts
├── quality_reports/             # Plans, session logs, reviews, scores
├── explorations/                # Research sandbox
├── templates/                   # Templates for logs and reports
└── master_supporting_docs/      # Reference papers and data docs
```

---

## Commands

```bash
# ONLY at final stage when I say "finalize" or "convert to PDF":
cd paper && latexmk main.tex
```

---

## Quality Thresholds

| Score | Gate | Applies To |
|-------|------|------------|
| 80 | Commit | Weighted aggregate (blocking) |
| 90 | PR | Weighted aggregate (blocking) |
| 95 | Submission | Aggregate + all components >= 80 |

---

## Skills Quick Reference

| Command | What It Does |
|---------|-------------|
| `/new-project [topic]` | Full pipeline: idea → paper |
| `/discover [mode] [topic]` | Discovery: interview, literature, data, ideation |
| `/strategize [mode]` | Research design, pre-analysis plan |
| `/analyze [dataset]` | End-to-end data analysis (Tables & Figures first) |
| `/write [section]` | Draft paper sections (to paper/drafts/*.md, NOT .tex) |
| `/review [file/--flag]` | Quality reviews |
| `/revise [report]` | R&R cycle |
| `/talk [mode] [format]` | Create presentations |
| `/submit [mode]` | Journal targeting → package → audit → final gate |
| `/tools [subcommand]` | Utilities: commit, validate-bib, etc. |
| `/checkpoint [--flag]` | Session handoff: memory + reports |

---

## Current Project State

| Component | File | Status | Description |
|-----------|------|--------|-------------|
| Paper | paper/drafts/ | [not started/draft/complete] | [Brief description] |
| Data | data/raw/ | [raw/cleaned/analyzed] | [Data description] |
| Analysis | scripts/R/ | [not started/in-progress/complete] | [Analysis description] |
| Replication | paper/replication/ | [not started/ready] | [Deposit status] |
