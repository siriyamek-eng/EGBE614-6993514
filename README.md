# Synthetic Thai Districts with a Variational Autoencoder
 
EGBE 614 Deep Learning for Biomedical Engineering
 
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/siriyamek-eng/EGBE614-6993514/blob/main/EGBE614_Synthetic_Districts.ipynb)
 
## Overview
 
District-level health data in Thailand are difficult to share and limited in size. This tutorial evaluates whether a deep generative model can produce synthetic districts that preserve the statistical relationships of the real data closely enough to train a classifier that generalises to real, unseen districts.
 
The notebook covers:
 
1. Preparing district-level data from HDC open data (fiscal year 2568, 851 districts, 12 features grouped by the Levesque access framework).
2. A spatial train/test split by health region (test: regions 3, 9 and 12).
3. A tabular variational autoencoder (VAE) implemented in PyTorch.
4. Comparison with Gaussian Copula, TVAE and CTGAN from the Synthetic Data Vault (SDV).
5. Evaluation on four axes: fidelity, utility (TSTR), privacy (distance to closest record) and feature-importance agreement.
6. An interactive Gradio demonstration.
## Repository contents
 
| File | Description |
| --- | --- |
| `EGBE614_Synthetic_Districts.ipynb` | Main notebook with code, explanations and outputs |
| `requirements.txt` | Package versions used in the final run |
| `summary.pdf` | Project summary (1 to 2 pages) |
| `data/amphoe_features.csv` | District health indicators (HDC open data) |
| `data/geo_features.csv` | District geographic attributes |
| `figures/` | Figures produced by the notebook |
 
## How to run
 
1. Click **Open in Colab** above (CPU runtime is sufficient).
2. Create the folder `EGBE614_Final_Project/data/` in your Google Drive and copy the two CSV files from `data/` into it.
3. Select **Runtime → Run all**. The run takes approximately 3 to 5 minutes; the final cell launches the Gradio demonstration and prints a public link.
To run locally instead, install the dependencies with `pip install -r requirements.txt`, remove the Google Drive cell, and set `PROJECT` in the setup cell to the folder that contains `data/`.
 
## Main results
 
| Training data | Mean KS ↓ | TSTR AUROC, logistic ↑ | TSTR AUROC, random forest ↑ | Records too close, % (≈ 5 expected) | Importance agreement, Spearman ρ ↑ |
| --- | --- | --- | --- | --- | --- |
| Real data (TRTR) | 0 | 0.769 | 0.787 | 5.0 | 1.00 |
| VAE (this work) | 0.110 | 0.772 | 0.758 | 44.8 | 0.73 |
| Gaussian Copula | 0.076 | 0.698 | 0.690 | 2.5 | 0.52 |
| TVAE | 0.157 | 0.824 | 0.744 | 13.8 | 0.44 |
| CTGAN | 0.234 | 0.543 | 0.370 | 0.0 | 0.18 |
 
The VAE achieved utility comparable to real data and the highest importance agreement, but placed the largest share of synthetic records close to real training districts, illustrating a privacy–utility trade-off. See `summary.pdf` for details and limitations.
 
## Data note
 
Input data are derived from the Ministry of Public Health HDC open data portal and aggregated to district level. No individual-level patient data are included.
 
