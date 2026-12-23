# Constraint-based metabolic modelling of *E. coli* with COBRApy

Self-directed learning project on the basics of constraint-based metabolic modelling, using the *E. coli* core model.

## Model

`textbook`, the *E. coli* core model (`e_coli_core`, BiGG) included in COBRApy. It is a reduced model of central metabolism, not a genome-scale reconstruction.

## Contents

- **Model exploration:** reactions, metabolites, genes, gene-protein-reaction rules, bounds, objective and medium.
- **Flux balance analysis (FBA):** growth on glucose, with and without oxygen.
- **Parsimonious FBA (pFBA):** comparison of total flux with standard FBA.
- **Flux variability analysis (FVA):** flux ranges at optimal growth.
- **Single-gene deletions:** genes whose knockout reduces growth below 5% of the wild type.

## Requirements

```bash
pip install cobra pandas jupyter
```

## How to run

Open the notebook with Jupyter and run the cells in order.

## Results: effect of oxygen

- With oxygen and a glucose uptake of 10 mmol·gDW-1·h-1, the predicted growth rate is about 0.874 h-1.
- Without oxygen, growth drops by about 76% but does not stop, consistent with *E. coli* being a facultative anaerobe.
- Without respiration, ATP comes mainly from substrate-level phosphorylation, and fermentation products such as acetate and ethanol are secreted.

## Status

Work in progress: interpretation of the pFBA, FVA and gene deletion results is still being added.
