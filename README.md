# Post-augmentation split sensitivity experiment

This independent project preserves the cleaned-data, model, metric, provenance and
locked-test logic of `new-comparison/fixed_split_all_methods`, while deliberately
moving the training/validation split to *after* development-data augmentation.

## Experimental workflow

1. Read the immutable 238-row source workbook.
2. Remove 63 exact extra copies automatically, retaining 175 real observations.
3. Reserve 18 complete operating-condition groups as a locked real test set. The
   remaining 157 real observations form the development set. The flowchart value of
   161 is arithmetically inconsistent with 175 - 18 and is therefore corrected to 157.
4. For the real-only reference, reproduce the exact group-disjoint split used by
   `new-comparison`: 126 real training rows and 31 real validation rows.
5. For each augmented strategy, generate synthetic rows from all 157 real development
   rows, combine the real and generated rows, and then apply a reproducible shuffled
   80/20 row split to form post-augmentation training and validation partitions.
6. Select hyperparameters and a model by MSE on that strategy's post-augmentation
   validation partition.
7. Refit the selected configuration on the complete real-plus-synthetic development
   pool and evaluate once on the unchanged 18-row locked real test set.

## Scientific status

The real-only reference is group-disjoint and remains the primary benchmark. The
augmented branches are implemented only as a methodological sensitivity experiment.
Because augmentation is fitted before their training/validation split, validation
rows can be synthetic, duplicated, or derived from real observations that later
appear in training. GAN and CTGAN are also trained on the complete development data
before validation rows are designated. Their validation performance is therefore not
an independent generalisation estimate.

The code records validation origin counts, exact train-validation overlaps, traceable
parent leakage where available, and the unavoidable pre-split generation exposure.
The locked 18-row test set remains real and is never used to generate synthetic rows.

## Compared strategies

1. Real-only.
2. Within-stratum midpoint interpolation.
3. Constrained random interpolation.
4. Empirically calibrated noise.
5. SMOGN-inspired rare-target sensitivity.
6. GAN 1:1 exploratory analysis.
7. CTGAN 1:1 exploratory analysis.

## Additional analysis outputs

The comparison run preserves the original five-model tuning outputs and additionally
creates an MLP-only hyperparameter analysis across real-only and all six augmentation
strategies. It reports the existing three hidden-layer structures and three alpha
values without changing the search grid. Heatmaps and overall/real/synthetic
validation-component figures are written to the comparison directory.

The same directory contains implementation-derived time- and space-complexity tables
for the six augmentation generators, together with measured generation time, input
size, output size and GAN/CTGAN cache status.

## Run

```powershell
python -m unittest discover -s tests -v
python compare_approaches.py --confirm-pressure-unit --run-name post_augmentation_split_full
```

Every run creates a new output directory. Existing projects and outputs are not
modified or overwritten.
