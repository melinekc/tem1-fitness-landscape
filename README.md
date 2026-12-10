# TEM-1 beta-lactamase fitness landscape
 
Two Python notebooks on the deep mutational scanning of TEM-1
beta-lactamase by Firnberg et al. (2014, *Molecular Biology and Evolution*).
The dataset covers 18,081 codon-level variants across 13 ampicillin
concentrations (0.25 to 1024 µg/mL), available on MaveDB as
`urn:mavedb:00000070-a-3`.
 
| Notebook | Question |
|---|---|
| [`fitness_landscape.ipynb`](fitness_landscape.ipynb) | What does the fitness landscape look like, recomputed from the raw counts? |
| [`fitness_prediction.ipynb`](fitness_prediction.ipynb) | Can the fitness of a variant be predicted, and how much of a saturating library does a model need? |
 
The second notebook starts from the protein-level fitness published by the
authors, so each notebook runs on its own.
 
## Part 1: The fitness landscape
 
Recomputes the fitness from the raw sequencing counts with a simplified
method, compares it with the published values, and extends the analysis.
 
### Key results
 
- The four known catalytic residues (Ser70, Lys73, Ser130, Glu166) are
  among the five least tolerant positions.
- Fitness scores and per-position tolerance, computed with a simplified
  method, correlate strongly with the original publication's values
  (Spearman rho = 0.965, n = 5,450 amino acid substitutions matched;
  rho = 0.932, n = 285 positions).
- The choice of synonymous codon measurably affects fitness, especially
  in the first 16 positions of the gene.
 
![Missense fitness of the 15 least and 15 most tolerant positions](heatmap_tolerance.png)
 
*Median missense fitness (w) for the 15 least and 15 most tolerant positions of TEM-1. The four catalytic residues (Ser70, Lys73, Ser130, Glu166) are among the five least tolerant. The color scale is centered on w = 1, the wild-type fitness. Gray cells are the wild-type amino acid or variants below the count threshold.*
 
### What it does
 
- Loads and validates the raw MaveDB count file, then computes normalized
  fitness scores (`w`) relative to wild-type
- Applies a count-based quality filter, justified on this dataset's own
  noise-versus-count trade-off, and checks internal controls (synonymous
  and nonsense variants)
- Validates the scores and the per-position tolerance against the values
  published in the original paper
- Builds a position-by-amino-acid fitness heatmap and identifies the least
  and most tolerant positions, cross-referenced with known catalytic
  residues and UniProt secondary structure
- Tests whether intolerant and beneficial positions cluster along the
  sequence, with a permutation test
- Compares the fitness of synonymous codons, and the predicted mRNA folding
  (ViennaRNA) around the translation start site
 
The "Key results" section at the top of the notebook summarises the main
findings. Full results, statistical tests, and their interpretation are
detailed step by step throughout the notebook, with limitations discussed
both inline and in the dedicated "Limitations" section near the end.
 
## Part 2: Predicting fitness with machine learning
 
Predicts the fitness of the missense variants of 286 positions from their
position, their amino acids and their structural environment, then asks
how many variants a model needs to see.
 
### Key results
 
- The mean fitness of the other variants at the same position already
  explains more than half of the variance (R² = 0.565).
- A tree-based model (HGBDT) that also sees the wild-type and the mutant
  amino acid reaches R² = 0.723. The structural environment of the position
  brings it to 0.753.
- Adding amino acid properties (volume, hydropathy, chemical group) does not
  help the trees, but it raises a model with a nonlinear kernel (Nystroem
  with Ridge) from 0.686 to 0.741.
- The published measurement errors set a ceiling of at least 0.928 for any
  model.
- Measuring about two thirds of the substitutions, spread over all positions,
  gives a model within about 0.02 of the score reached with 90% of the
  library.
- On positions where nothing was measured, R² falls to 0.280 with the
  structural columns and 0.105 without them.
 
![R² of all models](summary.png)
 
*Mean R² over five cross-validation splits, with the standard deviation as a
bar. The three upper rows hold out variants at positions seen in training.
The two lower rows hold out whole positions. The dashed line is the ceiling
set by the measurement noise. The dotted lines are the two baselines: the
mean per position (upper rows) and the mean per mutant amino acid (lower
rows).*
 
### What it does
 
- Builds a baseline from the mean fitness of the other variants at a
  position
- Compares Ridge, Bagging and HGBDT on position, wild-type and mutant amino
  acid, with nested cross-validation for the hyperparameters
- Adds amino acid properties (chemical group, residue volume, hydropathy
  and their change at the mutation), and runs Ridge with Nystroem
- Adds structural columns computed from the crystal structure 1M40
  (neighbor counts and distances to the four catalytic residues)
- Estimates the library size needed with a learning curve (fewer variants per
  position) and with held-out positions (a library that skips positions)
 
Every score comes with its spread between splits. The "Limitations" section
at the end of the notebook lists what the numbers do not show: no
independent test set, grids whose best values sit at an edge, no
description of solvent exposure, and single substitutions only.
 
## Requirements
 
Python with pandas, numpy, matplotlib, scipy and openpyxl for both
notebooks, plus:
 
- Part 1: scikit-posthocs and ViennaRNA. It queries the UniProt REST API for
  secondary structure, so it needs an internet connection.
- Part 2: scikit-learn and biopython.
 
Both notebooks need matplotlib 3.5 or later, and part 2 needs scikit-learn
1.2 or later. Part 1 was run with Python 3.14 and part 2 with Python 3.13.
 
```
pip install pandas numpy matplotlib scipy openpyxl scikit-posthocs ViennaRNA scikit-learn biopython
```
 
## Data
 
The data files are not included in this repository. Download them and place
them in the same directory as the notebooks.
 
1. The MaveDB count file (part 1), from
   https://www.mavedb.org/score-sets/urn:mavedb:00000070-a-3/
   Save it as `urn_mavedb_00000070-a-3_counts.csv`.
 
2. The original publication's supplementary data, Data S1-S4 (both parts),
   from the article's page on Oxford Academic
   (https://doi.org/10.1093/molbev/msu081, link "Supplementary Data", a ZIP
   archive). Save the workbook as `Data_S1-S4.xlsx`.
 
3. The crystal structure 1M40 (part 2), from the Protein Data Bank:
   https://www.rcsb.org/structure/1M40 (direct file:
   https://files.rcsb.org/download/1M40.pdb). Save it as `1M40.pdb`.
 
## Usage
 
Open a notebook and run all cells in order. Steps depend on variables
defined in earlier cells.
 
## References
 
Firnberg E, Labonte JW, Gray JJ, Ostermeier M. A comprehensive,
high-resolution map of a gene's fitness landscape. Mol Biol Evol.
2014;31(6):1581-1592. doi:10.1093/molbev/msu081
 
MaveDB. urn:mavedb:00000070-a-3.
https://www.mavedb.org/score-sets/urn:mavedb:00000070-a-3/
 
See each notebook's own References section for the remaining sources.
 
