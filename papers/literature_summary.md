# Literature Summary: Explainable Deep Learning on Fetal Brain MRI (FeTA)

## The two main papers from the project brief

| | **Asma-ull et al. 2025** *Developmental Brain Age Estimation From MRI Data: A Systematic Review of Deep Learning Approaches and Open Datasets* (J. Magn. Reson. Imaging) | **Subbarao et al. 2025** *AI-Driven Clinical Decision Support System for Automated Ventriculomegaly Classification from Fetal Brain MRI* (J. Imaging) |
|---|---|---|
| **Type** | Systematic review (PRISMA), 26 studies | Original research, end-to-end pipeline |
| **Age group / data** | Fetus to 2 years; structural MRI (mostly T2w / T1w); also reviews open datasets (FeTA, dHCP, etc.) | FeTA 2024 dataset, 80 T2w super-resolution volumes, 21–36 weeks GA |
| **Task** | Predict brain age (regression); brain age gap as biomarker | Segment ventricles → measure ventricle width → label VM severity → classify (Normal / Mild / Moderate / Severe) |
| **Main methods** | 2D/3D CNNs, ResNets, attention, transformers, graph CNNs; segmentation-first + volume features; saliency maps / Grad-CAM | nnU-Net v2 (2D + 3D), rule-based labelling (width thresholds 10 / 12.5 / 15 mm), 2D CNNs (ResNet18, MobileNetV2, EfficientNet-B0, DenseNet121) with ImageNet transfer learning, LLM (Gemini) text explanations |
| **Key results** | Fetal models reach MAE < 1 week (best 0.3 weeks); fetal MAE lowest of all age groups; none of the 26 studies shared training code | Dice 0.89 (2D) / 0.875 (3D) for ventricles; best classifier EfficientNet-B0: accuracy 86.7%, macro F1 0.84, AUC 0.94–0.98 |
| **Main limitations** | Small, mostly single-site datasets; poor reproducibility; geographic bias | Only FeTA, few subjects, single source; labels are auto-generated (≈90% confirmed by radiologist); slice-level data |
| **Why it matters for us** | Shows what works on small fetal datasets (lightweight 3D CNN + attention, saliency maps), and that GA is the dominant signal in fetal MRI → **GA is a key confounder** | Same dataset as ours; gives a ready **preprocessing + feature (ventricle width / volume) pipeline**, augmentation, class weighting, transfer learning, and metrics |

---

## The four extra papers

| | **Payette et al. 2021** *FeTA dataset* (Scientific Data) | **Zalevskyi et al. 2026** *FeTA 2024 challenge* (Medical Image Analysis) | **Selvaraju et al. 2020** *Grad-CAM* (IJCV) | **Zech et al. 2018** *Variable generalization of pneumonia CNN* (PLoS Medicine) |
|---|---|---|---|---|
| **Type** | Dataset paper + segmentation benchmark | Challenge results paper (multi-center) | Explainability method | Generalization / confounder study |
| **Data** | 50 fetal brains from Kispi Zurich (18 NT, 32 SB pre/post surgery), 20–33 weeks GA, 1.5T/3T GE, 7 tissue labels | 120 training + 180 test cases, 5+ sites (incl. new 0.55T low-field), NT + pathological | ImageNet, captioning, VQA datasets | 158,323 chest X-rays from 3 hospitals (NIH, Mount Sinai, Indiana) |
| **Method** | Super-resolution (SR) reconstruction of motion-corrupted 2D stacks → 3D 0.5 mm volume; manual 7-class segmentation; tested atlas-based + U-Net methods | Ranked segmentation + new biometry task; new Euler-characteristic topology metric; SHAP analysis of domain-shift sources | Gradients of the class score flowing into the last conv layer → weighted sum of feature maps → ReLU → heatmap; Guided Grad-CAM for high resolution | Trained ResNet / DenseNet-121 on different hospitals, tested internally vs externally; trained CNN to predict the hospital itself |
| **Key results** | First public multi-tissue fetal brain dataset; pathological and young-GA cases are harder and lower quality | Best Dice ≈ 0.82 (≈ human level); ensembles of 3D nnU-Net + synthetic data + augmentation win; image quality > site/SR method > GA > pathology as sources of domain shift; most biometry models did **not** beat a simple GA-only baseline | Better weakly-supervised localization than previous methods; more faithful to the model; helps humans trust the right model; found gender bias in "doctor vs nurse" classifier | Hospital could be predicted with 99.95–99.98% accuracy; just "sorting by hospital" gave AUC 0.861; models were worse on external data in 3 of 5 comparisons |
| **Why it matters for us** | **This is our data source**: tells us what the images are, how they were made, and which metadata (GA, SB pre/post surgery, SR quality) can confound | Shows **site + SR method + image quality** are real confounders in FeTA; reminds us to always compare to a **simple baseline** | **The explainability tool we will use** (in 3D) | Shows how a CNN can learn **shortcuts** (site, scanner) instead of disease → we must test for this |

---

## Short summaries of all six papers

### 1. Asma-ull et al. 2025 Developmental brain age review

- **Problem:** Brain age (how "old" the brain looks on MRI) can show whether a child's brain develops normally. Most reviews focus on adults; little is known about deep learning brain age models for fetuses and babies (0–2 years).
- **Solution:** A systematic review (PRISMA) of 26 deep learning studies on fetal, neonatal and infant MRI, plus an overview of open datasets (e.g. FeTA, dHCP). They compare architectures, MAE (mean absolute error) and clinical uses.
- **Results:** CNNs are the most common model. Fetal models have the lowest errors (often < 1 week; best 0.3 weeks), because the fetal brain changes very fast with age. 3D models capture spatial info better but need more compute and data. Attention models and saliency maps / Grad-CAM showed the cortex, ventricles and subcortical regions are important. A fetal study found ventriculomegaly fetuses have a larger brain age gap. Big problems: small single-site datasets, no training code shared, geographic bias. Future directions: **lightweight 3D networks + attention**, synthetic data, Grad-CAM for interpretability.
- **Relevance:** (1) Gestational age is a very strong signal in fetal MRI, so our classifier could accidentally learn GA instead of spina bifida if GA differs between groups. (2) It supports our choice of a small 3D CNN + heatmaps. (3) Optional extension: a "brain age gap" (predicted GA − real GA) as an extra feature.

### 2. Subbarao et al. 2025 Ventriculomegaly classification

- **Problem:** Ventriculomegaly (VM, enlarged brain ventricles, ≥ 10 mm) is a common fetal brain abnormality (and very common in spina bifida). Manual measurement is slow and varies between doctors, and there are no public VM labels.
- **Solution:** A full pipeline on FeTA 2024 data: (1) intensity normalization (clip to 0.5–99.5 percentiles); (2) **slice selection** – find the axial slice with the largest deep grey matter area (≈ the clinical measurement plane) and take ±12 neighbouring slices; (3) segment ventricles with **nnU-Net v2** (2D and 3D); (4) automatically measure ventricle width and volume and assign a severity label using clinical thresholds; (5) train 2D CNN classifiers (ImageNet-pretrained) with augmentation (flips, rotations, affine), class weights and focal loss; (6) Gemini LLM writes a text explanation for doctors.
- **Results:** Ventricle Dice 0.889 (2D) and 0.875 (3D). EfficientNet-B0 was best: accuracy 86.7%, macro F1 0.839, per-class AUC 0.938–0.980. Mild/Moderate classes are confused most. About 90% of automatic labels were confirmed by a radiologist. *Small critical note:* the text says MobileNetV2 was "selected", but the results show EfficientNet-B0 was best; the classifier is trained on slices from a 70/30 split, so results are slice-level (they say subject-level splitting was used, but this is described unclearly).
- **Relevance:** Same dataset, so their preprocessing and **ventricle width / volume measurement** can directly become features for our **feature-based baseline**. Their training tricks (transfer learning, augmentation, class weights, early stopping) are useful for our small dataset. Their limitation section (few subjects, single source, limited metadata) is exactly what we must discuss too.

### 3. Payette et al. 2021 FeTA dataset

- **Problem:** To study fetal brain development (normal and abnormal) we need automatic tissue segmentation, but there were no public, manually segmented fetal brain MRI datasets.
- **Solution:** They released 50 fetal brain MRIs from University Children's Hospital Zurich (18 neurotypical, 32 spina bifida before or after fetal surgery), 20–33 weeks GA, scanned at 1.5T or 3T. Several fast 2D T2w scans were combined with **super-resolution reconstruction** into one 3D 0.5 mm volume (removes fetal motion). Each brain was manually labelled into 7 tissues (external CSF, grey matter, white matter, ventricles, cerebellum, deep grey matter, brainstem). They also benchmarked 10 segmentation algorithms.
- **Results:** First public dataset of its kind. Image quality varies (rated 1–3); younger and pathological brains tend to have lower quality. Inter-rater agreement is far from perfect (e.g. grey matter Dice ≈ 0.71). Combining U-Nets trained on different orientations worked best.
- **Relevance:** This is where our data comes from. Important facts for confounders: SB cases are mixed **pre- and post-surgery**, **image quality differs** and is linked to GA and pathology, and the scans used **different SR methods**. The 7 tissue labels let us compute **tissue volumes** for the baseline model and check **where Grad-CAM focuses**.

### 4. Zalevskyi et al. 2026 FeTA 2024 challenge

- **Problem:** Segmentation methods for fetal brain MRI are reaching a plateau on standard metrics, and it is unclear how well they work across sites, scanners and pathologies, or how good automatic biometry is.
- **Solution:** The FeTA 2024 challenge (120 training, 180 test cases, many sites). New things: a topology metric (Euler characteristic difference), a 0.55T low-field test set, and a biometry task. They also used **SHAP** to measure which factors (image quality, site + SR method, GA, pathology) affect performance.
- **Results:** Top teams reach Dice ≈ 0.82, about human level. Best approach: **ensembles of 3D nnU-Net** trained on real + **synthetic data** with strong image- and anatomy-level augmentation. Low-field 0.55T data worked surprisingly well. In biometry, most models did **not beat a simple GA-only linear regression**. Domain shift: **image quality** had the largest effect (~0.10 Dice), then **site/SR method** (~0.075), then GA (~0.05); pathology the least. The Kispi training data itself has 2 SR methods (MIALSRTK and IRTK, 40 each), and they behave differently.
- **Relevance:** Strong evidence that **site / SR method and image quality** are real confounders in FeTA data, so we must record them and check that they are not mixed up with the NT vs SB label. Also the lesson: **always report a simple baseline** (e.g. GA-only) to show the deep model actually adds something.

### 5. Selvaraju et al. 2020 Grad-CAM

- **Problem:** CNNs are "black boxes". To trust them (especially in medicine) we need to see *why* they make a decision, but older methods either needed architecture changes (CAM) or were not class-specific.
- **Solution:** **Grad-CAM**: take the gradient of the class score with respect to the feature maps of the last convolutional layer, average the gradients to get one weight per feature map, make a weighted sum of the maps, apply ReLU → coarse heatmap of the regions that support the class. Works for any CNN without retraining. **Guided Grad-CAM** multiplies it with guided backpropagation for sharper detail.
- **Results:** Better weakly-supervised localization on ImageNet than earlier methods, more faithful to the model (correlation with occlusion), helps non-experts tell a better model from a worse one, and helped explain failure cases. In a "doctor vs nurse" example, Grad-CAM showed the model looked at faces/hair (gender bias); after fixing the training data, the model looked at stethoscopes and coats instead.
- **Relevance:** This is our main explainability method. The 2D idea extends easily to **3D Grad-CAM** (3D feature maps, upsample to the MRI volume). Most important lesson: use heatmaps not just as pretty pictures but to **detect bias / shortcuts** (e.g. is the model looking at the ventricles and posterior fossa, or at the background / brain edges / image artifacts?).

### 6. Zech et al. 2018 Variable generalization of a pneumonia CNN

- **Problem:** Medical CNNs often look great on internal tests, but do they still work on data from other hospitals? And do they learn the disease or something else?
- **Solution:** Trained pneumonia CNNs on chest X-rays from 3 hospital systems (158k images) and tested them internally and externally. They also trained a CNN to predict the **hospital** and the **department** from the image alone, and made activation heatmaps.
- **Results:** Internal performance was better than external in 3 of 5 comparisons. The CNN recognised the hospital with **99.95–99.98% accuracy** (and even the department). Because pneumonia prevalence was very different between hospitals, simply guessing "which hospital" already gave **AUC 0.861**. Models trained on mixed data with different disease rates scored higher internally but did not generalize. Heatmaps showed the model used image corners and the metal laterality token that technicians put on the patient.
- **Relevance:** A warning for us: with only 70 scans, a 3D CNN can easily learn a **shortcut** (SR method, scanner, image quality, GA, post-surgery changes) that happens to correlate with the label. We should test this explicitly (e.g. can a model predict SR method or GA from the images? Does a "confounder-only" model already reach a high AUC?).

---

## Which methods can we adopt for our project?

### A. Data and preprocessing
- Use the FeTA (Kispi) 3D super-resolution T2w volumes and their 7-class segmentations.
- **Save metadata for every subject:** GA, diagnosis, SB **pre/post surgery**, **SR method** (MIALSRTK vs IRTK), image quality rating if available. *(Payette 2021, Zalevskyi 2026)*
- Preprocessing: brain masking (we can use the provided labels), intensity normalization with percentile clipping (0.5–99.5) *(Subbarao 2025)*, crop / resample from 256³ to something smaller (e.g. 96³–128³) so a 3D CNN fits in GPU memory.

### B. Feature-based baseline model
- **Segmentation-first approach** *(Asma-ull 2025, Subbarao 2025)*: compute **volumes of the 7 tissues** from the labels, normalised by total brain volume.
- Add **ventricle width and ventricle volume** using Subbarao's simple algorithm (slice with largest deep grey matter → bounding box → width).
- Classifier: **logistic regression / random forest / SVM** (simple, interpretable; feature importance or SHAP gives a second kind of explanation to compare with Grad-CAM).
- *(Our own hypothesis, not from these papers:)* in spina bifida we expect enlarged ventricles and a small posterior fossa, so ventricles, cerebellum and brainstem features are likely to be important. We can check if the baseline and Grad-CAM agree on this.

### C. 3D CNN
- A **small / lightweight 3D CNN** (e.g. 4–5 conv blocks or a 3D ResNet-10/18), because we have only 70 subjects *(Asma-ull 2025: lightweight 3D networks, attention; risk of overfitting)*.
- Optional: an attention module (e.g. attention gate / squeeze-and-excitation) as the "attention" alternative to Grad-CAM.
- Training tricks for small data *(Subbarao 2025)*: data augmentation (flips, small rotations, affine, intensity changes), class weights, early stopping, Adam optimizer, fixed random seeds. Pretrained 3D weights (e.g. medical 3D pretraining) if available.
- Optional comparison: a 2D slice-based CNN with ImageNet weights using Subbarao's slice selection, **but** splitting must still be by subject.

### D. Explainability
- **3D Grad-CAM** on the last conv layer, upsampled to the MRI size and overlaid on axial/coronal/sagittal slices *(Selvaraju 2020)*.
- **Quantify** the heatmaps: what % of the Grad-CAM "mass" falls in each FeTA tissue label (ventricles, cerebellum, …) and how much falls outside the brain. This turns pictures into numbers we can compare between NT and SB and with the baseline feature importances.
- Use heatmaps to **look for shortcuts** (background, edges, artifacts) *(Selvaraju 2020 bias example, Zech 2018)*.
- Optional sanity check: occlusion sensitivity on a few subjects (Grad-CAM paper uses it to measure faithfulness).
- We will **not** use the LLM explanation module from Subbarao (out of scope for the course).

### E. Evaluation
- **Subject-level stratified k-fold cross-validation** (e.g. 5-fold, repeated with different seeds); one scan = one subject so no leakage. Use **nested CV** (or a fixed inner validation split) for hyperparameters and early stopping.
- Report **sensitivity, specificity, ROC-AUC, F1** as mean ± SD over folds (plus confusion matrix and ROC curves) *(Subbarao 2025)*.
- **Simple baselines** to beat *(Zalevskyi 2026, Zech 2018)*: (1) majority class, (2) **GA-only** logistic regression, (3) **SR-method-only** model. If these already reach a high AUC, the confounder is a problem.

### F. Confounder analysis
- **Gestational age:** compare GA distributions of NT vs SB (t-test / plots); add GA as a covariate in the baseline; check performance in GA bins; optional GA-matched subset *(Asma-ull 2025, Zalevskyi 2026)*.
- **Site / SR method / image quality:** check if SR method is balanced between classes; try to predict SR method from the images or CNN features (Zech-style shortcut test); report metrics per SR method *(Zech 2018, Zalevskyi 2026)*.
- **Surgery status:** report results separately for SB pre- vs post-surgery, because post-surgery brains may look different and the model could learn "surgery" instead of "spina bifida" *(Payette 2021)*.
- Discuss honestly that everything is from **one hospital** with a small sample, so we cannot claim generalization to other sites *(Subbarao 2025, Zech 2018)*.

### G. Optional extension (if time allows)
- **Brain age gap:** train a GA regressor on NT subjects only, predict GA for SB subjects, and use (predicted − true GA) as an extra feature or analysis *(Asma-ull 2025)*.
- Share code with fixed seeds and clear splits for reproducibility *(Asma-ull 2025 criticises the lack of this)*.
