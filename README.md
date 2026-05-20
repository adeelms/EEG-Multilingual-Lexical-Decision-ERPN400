# EEG-Multilingual-Lexical-Decision-ERPN400

This repository contains the MNE-Python preprocessing and statistical analysis pipeline utilized for a methodological pilot study investigating multilingual visual word recognition. The study utilizes Event-Related Potentials (ERPs) to compare the neural processing costs of an earlier-acquired non-native language (English, L2) against a less proficient, later-acquired language (Spanish, L3).

## Project Overview: Neural Correlates of Visual Lexical Decision in L2 and L3: A Single-Subject ERP Analysis
Visual word recognition requires resolving cross-language activation. This analysis targets three specific ERP components to evaluate lexical-semantic access and processing efficiency:
* **N250 (200–300 ms):** Indexing early orthographic processing and sublexical mapping.
* **N400 (300–500 ms):** Indexing lexical-semantic integration costs.
* **Late Positivity Complex / LPC (500–800 ms):** Associated with late-stage decision-making and post-lexical integration.

## Repository Contents
* `ERPN400-N250-LPC-Bilingual-Word-Recognition.ipynb`: The primary Jupyter Notebook containing the complete data processing pipeline.

## Methodology & Pipeline
The analysis is conducted using `mne-python` and includes the following automated steps:
1. **Filtering:** 0.1 - 40.0 Hz bandpass and 50 Hz notch filter.
2. **Artifact Rejection (ICA):** Independent Component Analysis isolating and excluding ocular blink components.
3. **Epoching:** -200 ms to 800 ms relative to stimulus onset, with a 150 µV peak-to-peak automated rejection threshold.
4. **Single-Trial Statistics:** Extraction of mean voltage amplitudes per trial, analyzed via Welch's independent samples t-tests. 

## Dependencies
To execute this notebook, the following Python libraries are required:
* `mne`
* `numpy`
* `scipy`
* `matplotlib`

## Data Availability
The raw continuous EEG data (`.eeg`, `.vhdr`, `.vmrk`) analyzed in this script is withheld from this public repository due to file size constraints and standard data privacy practices. The code is provided for methodological transparency and reproducibility.
