# Review checklist for an existing analysis notebook

Work through these in order. Not every item applies to every analysis. Skip the ones that
don't, but say you checked them.

## Design and data

- [ ] What is the unit of replication? Are statistics computed on it (not on cells, reads,
      or technical replicates)?
- [ ] How many biological replicates per group? Is that enough for the claims made?
- [ ] Is condition confounded with batch, sex, date, lane or any other covariate? Tabulate.
- [ ] Are the input files what the notebook says they are (dimensions, sample names, genome
      build)? Any sample swaps (e.g. sex genes vs metadata)?
- [ ] Were samples, cells or genes excluded? Is each exclusion justified and recorded?

## Processing

- [ ] Is the normalisation right for the data type and the downstream method (raw counts
      into DESeq2/edgeR, log-normalised data into PCA, and so on)?
- [ ] Are filtering thresholds justified, or chosen after looking at the result?
- [ ] Is anything fitted on the full data and then evaluated on the same data (data leakage:
      feature selection before cross-validation, batch correction including the test
      variable)?
- [ ] Was batch correction applied before a test that should instead include batch as a
      covariate?

## Statistics

- [ ] Is each test appropriate (assumptions, paired vs unpaired, parametric vs not)?
- [ ] Multiple-testing correction where more than one test was run?
- [ ] Effect sizes reported, not just p-values?
- [ ] Are positive / negative controls present? Do they behave as expected?
- [ ] Do the results depend on one parameter choice? Was sensitivity checked?
- [ ] Are random seeds set for stochastic steps?

## Figures and claims

- [ ] Does every claim in the conclusions point to a figure or table that supports it?
- [ ] Do the figures show what the text says? (Render and look.)
- [ ] Are clusters / UMAP distances being interpreted beyond what the method supports?
- [ ] Is n shown? Are axes labelled with units? Colourblind-safe palette?

## Reproducibility

- [ ] Does the notebook run top to bottom in a fresh session?
- [ ] Are hard-coded absolute paths, hidden state, or out-of-order cells present?
- [ ] Is the environment recorded (packages and versions)?
