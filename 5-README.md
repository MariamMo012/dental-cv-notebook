# Dental CV Notebook

`Dental_CV_Notebook_FIXED.ipynb` is the computer-vision part (CV-01) of a multimodal dental assistant project: a notebook-only baseline that takes a dental photograph and returns a structured, evidence-linked analysis.

## What it does

Pipeline: image validation -> preprocessing -> image-quality checks -> transfer-learned lightweight CNN (ResNet18) over a verified label set -> patient-level evaluation -> Grad-CAM visual explanation -> JSON result from `CVAnalyzer`.

- Preprocessing and inference live in one shared module (`cv_module.py`) so training and serving cannot drift.
- Data-side tooling (`cv_data.py`) does inventory, duplicate-aware grouping, a leakage assertion and the photo-to-label mapping check.
- Splits are grouped by patient: the dataset's official train/test split leaks 245 patients across both sides, so the notebook re-splits by duplicate-linked patient group.

## Data

- Dataset: `zirak-ai/COde` on Hugging Face (DOI `10.57967/hf/6421`), licence CC BY 4.0, not gated.
- The notebook downloads `COde-Dataset.zip` (about 963 MB: `complete_dataset.csv`, 49,938 photographs, 8,056 radiographs, 5 JSON files) and unpacks it itself.
- Labels (`anomalies_en`) are checkup-level and multi-label, keyword-matched from the dentist's note, so supervision is weak: a missing label means "not mentioned", not "healthy". Every result says so.

## Running it

- Colab: `Runtime > Change runtime type > T4 GPU`, then `Runtime > Run all`.
- Kaggle: `Settings > Accelerator = GPU T4 x2` and `Settings > Internet = On`, then `Run all`.
- Expect about 1 GB to download, about 1 GB unpacked, then training: budget 20 to 30 minutes on a T4.

## Scope and privacy

- Out of scope by design: API/router, NLP, tooth numbering, evidence fusion, diagnosis, and any clinical-accuracy claim.
- Step 4 renders real patient photographs. This copy is committed with outputs cleared. Keep sharing restricted, and clear outputs (`Edit > Clear all outputs`) before sharing or presenting.
- The dataset's Data Usage Agreement forbids any attempt to re-identify a patient.
