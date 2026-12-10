# Brain Regions Associated with Fear

**Author:** Josephine Jense

**Date:** December 10, 2026

**Data Source:** [Neurosynth - Fear](https://neurosynth.org/analyses/terms/fear/)

## Project Description
This project visualizes brain regions associated with fear using meta-analytic fMRI data obtained from Neurosynth. The functional statistical map is overlaid on a structural MRI scan using Nilearn. Additionally, a histogram is created to visualize the distribution of positive Z-scores across voxels.

## Table of Contents
| File | Description |
| --- | --- |
| fear_fmri.ipynb | Jupyter Notebook containing the Python code, documentation, brain map and histogram. | 
| anatomical.nii.gz | Structural MRI scan used as the anatomical background. |
| fear_uniformity-test_z_FDR_0.01.nii.gz | Functional Statistical map containing Z-scores associated with fear. |
| README.md | Project description and documentation. |

## Python Packages
- Nilearn: Visualization of brain data
- Nibabel: Loading MRI images and extracting voxel values
- Matplotlib: Plotting the histogram
- Pathlib: Locating MRI files
