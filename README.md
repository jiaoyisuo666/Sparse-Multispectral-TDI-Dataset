# Sparse Multispectral TDI Dataset

This repository provides the multispectral remote sensing dataset used for evaluating the sparse-filter multispectral TDI imaging framework.

## Dataset Description

The dataset is constructed from Sentinel-2 Level-2A bottom-of-atmosphere reflectance imagery acquired over eastern China near the Yangtze River Delta region.

The dataset contains 3,000 image patches:

- 2,500 training patches
- 500 testing patches
- Patch size: 512 × 512 pixels
- Spatial resolution: 60 m
- Spectral bands: 11
- One synthetic panchromatic band

The 11 spectral bands are B01, B02, B03, B04, B05, B06, B07, B8A, B09, B11, and B12.

## Download

The training and testing datasets are stored as split ZIP archives on the [Releases page](https://github.com/jiaoyisuo666/Sparse-Multispectral-TDI-Dataset/releases).

Please download all parts of the required archive and place them in the same directory.

## Extraction

Use 7-Zip to open and extract the corresponding `.zip.001` file. All subsequent parts, including `.zip.002`, `.zip.003`, and the remaining files, must be present in the same directory.

## Dataset Split

- Training set: `train_2500`
- Testing set: `test_500`

## Citation

If you use this dataset, please cite the associated paper:

> Multispectral Time Delay and Integration Imaging with Sparse Spectral Filters.

## Data Availability

The dataset is publicly available through this repository for academic research.
