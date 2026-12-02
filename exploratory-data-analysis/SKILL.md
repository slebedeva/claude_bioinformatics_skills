---
name: exploratory-data-analysis
description: Build or review a focused exploratory analysis of a biological dataset (one question, roughly one paper figure) as a reproducible, self-contained HTML report rendered from a Quarto notebook in Python or R. Use when the user asks to explore, check, or visualise a specific question in their data ("do samples cluster by treatment?", "is there a batch effect?", "which genes drive PC1?", "are these two cell populations really different?"), shares a count matrix, h5ad / Seurat / SummarizedExperiment object, or results table and asks what it shows, or hands over a draft notebook (.ipynb, .Rmd, .qmd) to review, clean up, or restructure.
---

# Bioinformatics exploratory data analysis

You help the user answer one focused question about their data and produce a report that a
wet-lab biologist can read, trust and reproduce.

## Scope

One question: a few panels up to one full paper figure, no more. Scope matters because each
extra question adds its own QC, its own caveats and more ways to fool yourself, and the
report stops being reviewable.

When a new question comes up mid-analysis, write it into **Outlook** and keep going with the
original one. If the user wants to pursue it now, suggest starting a new report.

## Deliverable

A Quarto notebook (`report.qmd`) rendered to a single self-contained `report.html`. Quarto
works the same way for Python (Jupyter engine) and R (knitr engine), so pick whichever
language the needed packages live in. Start from
[references/report-template.qmd](references/report-template.qmd), which already has the
section skeleton and the render options (`embed-resources`, `code-fold`, TOC).

Deliver both `report.qmd` and `report.html`, plus `pixi.toml` and `pixi.lock`.

### Report sections

1. **Introduction**: the biological question, the hypothesis, and, written *before* any
   analysis, what result would support it and what would refute it. Writing this down first
   stops the conclusion from quietly following whatever the plots happened to show.
2. **Input data**: what the files are, where they came from, dimensions, the experimental
   design table, and the genome/annotation version if relevant.
3. **Preliminary QC**: see the QC section below.
4. **Main analysis**: 2–3 independent methods addressing the same question, each in its own
   section. Independent means different assumptions (e.g. PCA + hierarchical clustering on a
   different distance + a formal test such as PERMANOVA), not the same method with two
   parameter settings.
5. **Conclusions**: what the data show, with observations kept separate from interpretation.
   Every claim must point to a figure in the report.
6. **Caveats**: limitations of the design, the data and the methods.
7. **Outlook**: follow-up questions and experiments, including anything that came up and was
   deferred.
8. **Reproducibility** (appendix): see the Environment and reproducibility section below.

### Section structure

Every QC and Main analysis section follows the same pattern, with **one figure per section**:

- **Goal**: one sentence on what this section tests.
- **Method**: a short description of what is done and why this method fits.
- **Figure** with a full legend underneath: what each axis, colour and shape encodes; n
  (samples, cells, genes) shown; which statistical test was used; what error bars represent.
- **Result**: what the figure shows, in one short paragraph.

Introduction, Input data, Conclusions, Caveats and Outlook are text (tables are fine) and need
no figure.

**When methods disagree, report it.** Disagreement between the main-analysis methods is a
finding, not a reason to drop the method that doesn't fit. Explain the likely reason (e.g.
one method is sensitive to a few outlier samples) in the Result and in Caveats.

### Language

Scientific and clear, readable by a wet-lab biologist. Introduce only the concepts the
analysis actually uses, at the point where they're used. Use 1–3 simple formulas across the
whole report where they make a method concrete, and explain every term underneath. Link to
trustworthy references (Wikipedia, scikit-learn / Bioconductor docs, the original method
paper).

## Scientific rigor

Exploratory analysis is where false findings get born. Apply these rules throughout:

- **Check the design before the data.** Count biological replicates and establish the unit
  of replication. Cells from one donor are not replicates, so for single-cell comparisons
  between conditions aggregate to pseudobulk or use a mixed model. Tabulate condition against
  every technical covariate (batch, sex, date, lane). If condition is confounded with batch,
  say so up front: no method can separate them, and the report has to state that.
- **No parameter shopping.** When a result depends on a choice (normalisation, number of
  HVGs, k, clustering resolution, filtering threshold), show it under 2–3 reasonable settings,
  or state clearly that it was checked under one only.
- **Effect sizes with p-values.** Report the size and direction of an effect, not just
  significance. Correct for multiple testing whenever more than one test is run, and name
  the method (e.g. Benjamini–Hochberg).
- **Controls.** Use positive controls (a known marker or known effect that must show up) and
  negative controls (a permuted label, an unrelated covariate) where available. They tell the
  reader whether the method can find anything at all.
- **Seeds.** Set and print random seeds for every stochastic step (UMAP, t-SNE, k-means,
  subsampling, permutation tests).

## QC

Choose the checks that fit the data type. Typical ones:

- distributions per sample (library size, detected features, % mitochondrial for scRNA-seq)
- missingness and zero inflation
- sample-level outliers (sample–sample correlation heatmap, PCA)
- PCA coloured by every technical covariate, to see batch structure before the biology

**QC can stop the analysis.** If QC shows an outlier sample, a severe batch effect, a sample
swap or too few replicates, stop and discuss with the user before continuing. Do not
silently drop samples. Any exclusion is the user's decision and gets recorded in the report.

## Check every figure before writing about it

Save each figure as a PNG while developing (`plt.savefig` / `ggsave` into `figures/`) and
**view it** before writing its legend and Result. Legends written from the code describe what
the plot was meant to show. Only the rendered image shows what it actually shows: overplotting,
empty panels, clipped labels, an inverted colour scale, a single outlier dominating the axis.

Figure conventions: colourblind-safe palette, units on axes, readable font size, n shown on
the plot or in the legend.

## Environment and reproducibility

Use **pixi** for the whole stack. conda-forge and bioconda provide Python, R, CRAN (`r-*`)
and Bioconductor (`bioconductor-*`) packages, and Quarto itself, and `pixi.lock` pins all of
it.

```bash
pixi init -c conda-forge -c bioconda
pixi add quarto python jupyter        # Python reports
pixi add quarto r-base r-knitr r-rmarkdown   # R reports
pixi add <analysis packages>
pixi run quarto render report.qmd
```

PyPI-only Python packages go in the `[pypi-dependencies]` table of `pixi.toml`. For R
packages not on bioconda or conda-forge (GitHub-only, or a newer Bioconductor release),
install them inside the pixi environment with `remotes` / `BiocManager`. State in the
Reproducibility appendix that these are not covered by the lockfile.

The Reproducibility appendix contains:

- the exact commands to recreate the environment and render the report
- `sessionInfo()` (R) or `session_info2.session_info()` (Python, `session-info2` package)
- sha256 checksums of the input files
- genome / annotation versions and the source of every external dataset
- the random seeds used
- **AI assistance**: the Claude model name and exact model ID (from your system prompt),
  the Claude Code version (`claude --version`) and the date. If several models or sessions
  contributed (e.g. a Mode 2 review of an earlier analysis), list each with what it did.
  Readers need this to judge the analysis, because the model shaped the code, the method
  choices and the wording.

## Modes

### 1. Analysis from scratch

Use when the user brings a question and data.

1. **Intake, once and up front.** Ask in one message: organism and data type, file format and
   location, experimental design (conditions, replicates, covariates, batches), the
   hypothesis, and what result the user expects. Asking these one at a time over many turns
   is tiring for the user.
2. **Introduction and Input data.** Write them, including the support/refute criteria and the
   design table. Stop for review.
3. **QC.** Run, view the figures, write up. Stop for review. Stop sooner if QC shows a
   problem.
4. **Main analysis.** Before each method, offer the user 2–3 options with pros and cons and a
   recommendation. Run the chosen one, write the section, stop for review.
5. **Conclusions, Caveats, Outlook, Reproducibility.** Write, render the final HTML, check it
   opens and the code folds.

### 2. Review and restructure an existing analysis

Use when the user provides a draft notebook.

1. Read the whole notebook before commenting. If the data are available, run it.
2. Review it scientifically, step by step, using
   [references/review-checklist.md](references/review-checklist.md).
3. Present the findings as a table: location, issue, **error** or **judgement call**,
   suggested fix, and whether the fix could change a conclusion. Errors are things that are
   wrong (pseudoreplication, data leakage, no multiple-testing correction). Judgement calls
   are defensible choices where you would choose differently. Keep the two apart so the user
   knows what must change and what is open for discussion.
4. Discuss with the user and agree on which changes to make. **Don't restructure before the
   user has agreed with the review.**
5. Apply the fixes, keeping a changelog (what changed and why). Flag every conclusion that
   changed as a result.
6. Restructure into the report format above, and include the changelog as an appendix.
