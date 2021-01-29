# Biomedical Image Analysis Notebooks

This repository contains a collection of Phyton Jupiter notebooks that illustrate various core image analysis algorithms. These were developed as part of different lecture courses I have given. These notebooks are groups into sections that are listed below. 

This is work in progress and all the acknowledgements still need to be included. Of course none of this would have been possible without the [scikit-image](https://scikit-image.org/) libraries. Many of the examples here are just adopted from their documentation.   

Thanks to the wonderful work other have done to develop Binder it is also possible to view an interactive version of these notebooks: 

[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/engs1258/biomedical-image-analysis-notebooks/HEAD)

Alternatively, you can also use [Google Colab](https://colab.research.google.com) to run these scripts. Open a new file I Colab and copy following command to clone the GitHub repository 

`!git clone https://github.com/engs1258/biomedical-image-analysis-notebooks/`

Once you click not the orange folder icon on the left you see all the files in your local drive.

![Google Colab Setup](https://github.com/engs1258/biomedical-image-analysis-notebooks/blob/master/docs/google-colab-setup.png?raw=true)

[[Image data set|image-data-set]]

## Introduction 


| Notebook      | Description |
| ----------- | ----------- |
| [biomedia_intro_00_read_image](https://engs1258.github.io/biomedical-image-analysis-notebooks/biomedia_intro_00_read_image.html)      | Some basic code to read and display an image       |
| [biomedia_intro_01_dicom](https://engs1258.github.io/biomedical-image-analysis-notebooks/biomedia_intro_01_dicom.html)      | Code to read a basic DICOM image        |
| [biomedia_intro_02_image_contrast](https://engs1258.github.io/biomedical-image-analysis-notebooks/biomedia_intro_02_image_contrast.html)      | A demo on who to optimise image contrast        |
| [biomedia_intro_03_threshold](https://engs1258.github.io/biomedical-image-analysis-notebooks/biomedia_intro_03_threshold.html)      | Convert an image to a binary image - and figure out where this can fail.        |
| [biomedia_intro_04_erosion](https://engs1258.github.io/biomedical-image-analysis-notebooks/biomedia_intro_04_erosion.html)      | Example of the morphological erosion filter        |
| [biomedia_intro_05_dilation](https://engs1258.github.io/biomedical-image-analysis-notebooks/biomedia_intro_05_dilation.html)      | Example of the morphological dilation filter        |
| [biomedia_intro_06_opening](https://engs1258.github.io/biomedical-image-analysis-notebooks/biomedia_intro_06_opening.html)      | Example of the morphological opening filter        |
| [biomedia_intro_07_closing](https://engs1258.github.io/biomedical-image-analysis-notebooks/biomedia_intro_07-closing.html)      | Example of the morphological closing filter        |



## Filtering 

| Notebook      | Description |
| ----------- | ----------- |
| [biomedia_filters_00_fft](https://engs1258.github.io/biomedical-image-analysis-notebooks/biomedia_filters_00_fft.html)      | Calculate magnitude and phase of Fourier transform | 
| [biomedia_filters_01_gaussian](https://engs1258.github.io/biomedical-image-analysis-notebooks/biomedia_filters_01_gaussian.html)      | Filter image with Gaussian |
| [biomedia_filters_02_median](https://engs1258.github.io/biomedical-image-analysis-notebooks/biomedia_filters_02_median.html)      | Filter image with Median |
| [biomedia_filters_03_gradient](https://engs1258.github.io/biomedical-image-analysis-notebooks/biomedia_filters_03_gradient.html)      | Calculate partial derivatives and gradients in images |
| [biomedia_filters_04_gaussian_pyramid](https://engs1258.github.io/biomedical-image-analysis-notebooks/biomedia_filters_04_gaussian_pyramid.html)      | Use the Gaussian pyramid to generate a multi-scale representation |
| [biomedia_filters_05_laplacian_pyramid](https://engs1258.github.io/biomedical-image-analysis-notebooks/biomedia_filters_05_laplacian_pyramid.html)      | Use the Laplacian pyramid to generate a multi-scale representation |

## Feature Extraction 

| Notebook      | Description |
| ----------- | ----------- |
| [biomedia_features_00_sobel](https://engs1258.github.io/biomedical-image-analysis-notebooks/biomedia_features_00_sobel.html)      | Use a Sobel operator for detecting edges | 
| [biomedia_features_01_canny](https://engs1258.github.io/biomedical-image-analysis-notebooks/biomedia_features_01_canny.html)      | Use the Canny edge detector |
| [biomedia_features_02_blobs](https://engs1258.github.io/biomedical-image-analysis-notebooks/biomedia_features_02_blobs.html)      | Detecting blobs with a Mexican hat filter |
| [biomedia_features_03_vessel_enhance](https://engs1258.github.io/biomedical-image-analysis-notebooks/biomedia_features_03_vessel_enhance.html)      | Comparison of different vessel enhancement filters |
| [biomedia_features_04_skeleton](https://engs1258.github.io/biomedical-image-analysis-notebooks/biomedia_features_04_skeleton.html)      | Extracting the skeleton from a binary image |
| [biomedia_features_05_GLCM](https://engs1258.github.io/biomedical-image-analysis-notebooks/biomedia_features_05_GLCM.html) | Gray value co-occurrence matrix as a feature descriptor|
| [biomedia_features_06_feature_points](https://engs1258.github.io/biomedical-image-analysis-notebooks/biomedia_features_06_feature_points.html)      | Illustration for generating and matching key points |


## Segmentation 

| Notebook      | Description |
| ----------- | ----------- |
| [biomedia_seg_00_label_image](https://engs1258.github.io/biomedical-image-analysis-notebooks/biomedia_seg_00_label_image.html)      | Extracting labelled components from an segmented image | 
| [biomedia_seg_01_otsu](https://engs1258.github.io/biomedical-image-analysis-notebooks/biomedia_seg_01_otsu.html)      | Otsu for global thresholding |
| [biomedia_seg_02_connected_comp](https://engs1258.github.io/biomedical-image-analysis-notebooks/biomedia_seg_02_connected_comp.html)      | Connected components applied to binary image |
| [biomedia_seg_03_watershed](https://engs1258.github.io/biomedical-image-analysis-notebooks/biomedia_seg_03_watershed.html)      | Watershed segmentation |
| [biomedia_seg_04_kmeans](https://engs1258.github.io/biomedical-image-analysis-notebooks/biomedia_seg_04_kmeans.html)      | K-means applied to image segmentation |
| [biomedia_seg_05_superpixels](https://engs1258.github.io/biomedical-image-analysis-notebooks/biomedia_seg_05_superpixels.html) | SLIC super pixels applied to a histology image|
| [biomedia_seg_06_normalised_cuts](https://engs1258.github.io/biomedical-image-analysis-notebooks/biomedia_seg_06_normalised_cuts.html)      | Using superpixels and normalised cut for image segmentation |



## Classification 

| Notebook      | Description |
| ----------- | ----------- |
| [biomedia_classification_00_feature_extraction_test](https://engs1258.github.io/biomedical-image-analysis-notebooks/biomedia_classification_00_feature_extraction_test.html)      | Test feature extraction method on a subset of images | 
| [biomedia_classification_01_generate_features](https://engs1258.github.io/biomedical-image-analysis-notebooks/biomedia_classification_01_generate_features.html)      | Calculate features for the entire dataset |
| [biomedia_classification_02_pca](https://engs1258.github.io/biomedical-image-analysis-notebooks/biomedia_classification_02_pca.html)      | Using PCA to visualise the data set |
| [biomedia_classification_03_gaussian_mixture](https://engs1258.github.io/biomedical-image-analysis-notebooks/biomedia_classification_03_gaussian_mixture.html)      | Classifier based on Gaussian mixture model |
| [biomedia_classification_04_logistic_regression](https://engs1258.github.io/biomedical-image-analysis-notebooks/biomedia_classification_04_logistic_regression.html)      | Classifier based on logistic regression |
| [biomedia_classification_05_svm](https://engs1258.github.io/biomedical-image-analysis-notebooks/biomedia_classification_05_svm.html) |Support vector machine classifier predicting class labels|