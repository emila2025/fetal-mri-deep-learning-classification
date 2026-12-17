# fetal-mri-deep-learning-classification
Explainable 3D deep learning for classifying fetal brain MRI (FeTA) as neurotypical vs. spina bifida, with Grad-CAM and attention maps.

## Goal of the project

Classify fetal brain MRI scans as **neurotypical (NT, n = 34)** vs **spina bifida (SB, n = 36)** with a **3D CNN**, compare it with a simpler **feature-based model**, add **3D Grad-CAM / attention heatmaps**, evaluate with **sensitivity, specificity, ROC-AUC and F1**, and discuss **confounders** (gestational age, site / reconstruction method, surgery status). Small cohort → **subject-level cross-validation**.

## Project Steps

1. **Data preparation**
   Download FeTA with the refined diagnosis labels. Keep 34 neurotypical (NT) and 36 spina bifida (SB) cases and exclude other pathologies. Record gestational age (GA), acquisition site and pre/post-surgery status.

2. **Preprocessing**
   Intensity-normalize the 3D T2-weighted volumes, then resample and crop/pad them to a common size. Optionally use the tissue segmentation maps.

3. **Classification**
   - Baseline: a classical ML model (e.g. logistic regression or random forest) on MRI-derived features such as tissue volumes.
   - Deep learning: a 3D CNN trained on the full volumes.
   - Subject-level stratified cross-validation for both.

4. **Explainability**
   Generate heatmaps with 3D Grad-CAM or an attention module, overlay them on the MRI slices, and measure how much of each heatmap falls on each tissue.

5. **Evaluation**
   Report sensitivity, specificity, ROC-AUC, F1 and confusion matrices. Compare heatmaps of correct and incorrect predictions.

6. **Discussion**
   Check whether the model focuses on anatomically plausible regions or uses confounders (GA, site, surgery status, reconstruction method). Treat the results as exploratory because the cohort is small.

   Final project on 'Machine Learning Applied to NeuroScience and Neuroimaging' course.
   Work in Progress
