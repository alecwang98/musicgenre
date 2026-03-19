# Music Genre Classification on FMA-small

A reproducible baseline-to-CNN workflow for music genre classification using time-frequency audio representations.

## Overview
This repository contains the notebooks used for an MSDS 458 project.  
The workflow compares a classical baseline against Keras CNN models on the same stratified split.

## Notebooks
- `notebooks/00_fma_end_to_end_preprocessing_and_baseline.ipynb`
  - metadata loading/filtering
  - custom stratified split generation (70/15/15)
  - mel-spectrogram extraction
  - baseline evaluation (LinearSVC feature baseline + mel-stat baseline)

- `notebooks/03_fma_keras_cnn_training_and_evaluation.ipynb`
  - Keras CNN training runs (Run1/Run2/Run3)
  - validation/test evaluation
  - confusion matrix generation
  - final run comparison

Additional project notebooks are retained for intermediate workflow steps:
- `notebooks/01_data_preprocessing_fma.ipynb`
- `notebooks/02_modern_baseline_and_cnn_prep.ipynb`

## Dataset
Primary dataset: **FMA-small** (8 genres, 30-second clips).

Please cite:
- Defferrard, Michaël, Kirell Benzi, Pierre Vandergheynst, and Xavier Bresson. 2017. “FMA: A Dataset for Music Analysis.” ISMIR 2017. https://arxiv.org/abs/1612.01840

## Method Summary
- Audio standardization: mono, 22,050 Hz, fixed-length clip window
- Feature extraction: mel-spectrograms (log-power scale)
- Classical anchor baseline: LinearSVC on selected `features.csv` families
- Deep model: Keras CNN on mel-spectrogram tensors
- Metrics: accuracy, macro-F1, confusion matrices

## Current Results
- **LinearSVC baseline (test):**
  - Accuracy: `0.5392`
  - Macro-F1: `0.5310`

- **Final Keras CNN Run3 (test):**
  - Accuracy: `0.6384`
  - Macro-F1: `0.6343`

## Reproducibility Notes
- Split policy: custom stratified `70/15/15` (`random_state=42`)
- Unreadable/corrupted audio files are logged during extraction
- Baseline and CNN comparisons use the same split for fairness

## Environment
Install dependencies with:

```bash
pip install -r requirements.txt
```

## Repo Structure
- `notebooks/` — project notebooks
- `data/processed/` — split CSVs, mel `.npy` arrays, logs
- `artifacts/` — saved metrics, confusion matrices, trained model files
- `reports/` — project report drafts/exports

## License / Usage
This repository is for academic/research use.  
Audio rights remain with original FMA artists/licensors.
