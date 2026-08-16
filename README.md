# Siamese Conv1D Few-Shot Bearing Fault Classification
Few-shot classification of 1D vibration signals (normal / IRF / ORF) using a shared Conv1D encoder trained with contrastive loss, then classified from embeddings via nearest-support matching.
## Overview
1. Load fixed-length (512) signals per class
2. Split into train / val / test with few labeled samples per class
3. Train a Siamese Conv1D network on similar/dissimilar pairs
4. Tune a distance threshold on validation pairs
5. Evaluate pair similarity on held-out pairs
6. Classify test signals with k-nearest support embeddings
## Classes
| ID | Name   | Description        |
|----|--------|--------------------|
| 0  | normal | Healthy bearing    |
| 1  | irf    | Inner race fault   |
| 2  | orf    | Outer race fault   |
