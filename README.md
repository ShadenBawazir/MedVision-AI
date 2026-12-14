# MedVision AI
### Deep Learning for Medical Image Analysis

MedVision AI is a medical image analysis project that explores the use of deep learning techniques in two computer vision tasks: **skin lesion classification** and **brain tumor segmentation**.

The project aims to demonstrate how deep learning models can analyze medical images, recognize visual patterns, and support medical image assessment through automated image classification and segmentation.

## Project Objectives

- Classify skin lesion images into seven diagnostic categories.
- Segment brain tumor regions from multi-modal MRI scans.
- Explore the application of Convolutional Neural Networks (CNNs) in medical imaging.
- Evaluate model performance using appropriate classification and segmentation metrics.

## Implemented Tasks

### 1. Skin Lesion Classification

This task uses the HAM10000 dataset to classify dermatoscopic images into seven skin lesion categories.

**Dataset:** HAM10000 – Human Against Machine with 10000 training images.

**Model:** EfficientNetB0 with transfer learning and fine-tuning.

**Classes:**
- Actinic Keratoses and Intraepithelial Carcinoma (AKIEC)
- Basal Cell Carcinoma (BCC)
- Benign Keratosis-like Lesions (BKL)
- Dermatofibroma (DF)
- Melanoma (MEL)
- Melanocytic Nevi (NV)
- Vascular Lesions (VASC)

**Evaluation Results:**
- Test Accuracy: 71.80%
- Macro F1-Score: 0.5323
- Weighted F1-Score: 0.7420
- Macro ROC-AUC: 0.9195

### 2. Brain Tumor Segmentation

This task focuses on segmenting brain tumor regions using multi-modal MRI scans from the Medical Segmentation Decathlon dataset.

**Dataset:** MSD Task01_BrainTumour.

**Model:** 2D U-Net.

**Input:** Four MRI modalities (FLAIR, T1w, T1gd, and T2w).

**Segmentation Classes:**
- Background
- Edema
- Non-enhancing Tumor
- Enhancing Tumor

**Evaluation Results:**
- Mean Foreground Dice Score: 0.7812
- Edema Dice: 0.8181
- Non-enhancing Tumor Dice: 0.6632
- Enhancing Tumor Dice: 0.8621

The reported Dice scores were obtained from the validation set.

## Datasets

The project uses the following publicly available datasets:

**HAM10000 – Skin Lesion Classification**
- [Kaggle Dataset](https://www.kaggle.com/datasets/kmader/skin-cancer-mnist-ham10000)
- [Harvard Dataverse – Original Dataset](https://doi.org/10.7910/DVN/DBW86T)

**Medical Segmentation Decathlon – Brain Tumor**
- [Official Website](https://medicaldecathlon.com/)
- [Dataset Download](https://medicaldecathlon.com/dataaws/)

## Technologies and Tools

- Python
- TensorFlow / Keras
- EfficientNetB0
- Convolutional Neural Networks (CNNs)
- U-Net Architecture
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Google Colab
- Jupyter Notebook

## Project Structure

```text
MedVision-AI/
│
├── MedVision_AI_Final_Cleaned.ipynb
├── README.md
│
└── Screenshots/
    ├── Brain_Tumor_Segmentation_Prediction.png
    ├── Brain_Tumor_MRI_GroundTruth_Comparison.png
    ├── Skin_Lesion_Dataset_Samples.png
    ├── Skin_Lesion_Image_Preprocessing.png
    ├── Skin_Lesion_ROC_Curves.png
    └── Skin_Lesion_Confusion_Matrix.png
```

## Team Members

- **Shaden Ahmed Bawazir** — [GitHub](https://github.com/ShadenBawazir)
- **Layal Alsulaimani** — [GitHub](https://github.com/layalbs)

## Disclaimer

MedVision AI is an academic project developed for educational and research purposes. It is not intended to replace professional medical judgment, clinical diagnosis, or medical examination.
