# MedVision AI
### Deep Learning for Medical Image Analysis

MedVision AI is an academic computer vision project that explores deep learning applications in medical image analysis through two main tasks: **Skin Lesion Classification** and **Brain Tumor Segmentation**.

The project demonstrates how deep learning models can analyze medical images, identify visual patterns, and perform automated classification and segmentation.

---

## Project Objectives

- Classify skin lesion images into seven diagnostic categories.
- Segment brain tumor regions from multi-modal MRI scans.
- Apply deep learning architectures to medical image analysis.
- Evaluate model performance using classification and segmentation metrics.

---

# 1. Skin Lesion Classification

This task focuses on classifying dermatoscopic images into seven skin lesion categories using the HAM10000 dataset.

**Dataset:** HAM10000  
**Model:** EfficientNetB0 with Transfer Learning and Fine-Tuning.

### Dataset Samples

![Skin Lesion Dataset Samples](Screenshots/Skin_Lesion_Dataset_Samples.png)

### Image Preprocessing

![Skin Lesion Image Preprocessing](Screenshots/Skin_Lesion_Image_Preprocessing.png)

### ROC Curves

![Skin Lesion ROC Curves](Screenshots/Skin_Lesion_ROC_Curves.png)

### Confusion Matrix

![Skin Lesion Confusion Matrix](Screenshots/Skin_Lesion_Confusion_Matrix.png)

### Classification Results

| Metric | Result |
|---|---:|
| Test Accuracy | 71.80% |
| Macro F1-Score | 0.5323 |
| Weighted F1-Score | 0.7420 |
| Macro ROC-AUC | 0.9195 |

### Classification Categories

- AKIEC – Actinic Keratoses and Intraepithelial Carcinoma
- BCC – Basal Cell Carcinoma
- BKL – Benign Keratosis-like Lesions
- DF – Dermatofibroma
- MEL – Melanoma
- NV – Melanocytic Nevi
- VASC – Vascular Lesions

---

# 2. Brain Tumor Segmentation

This task focuses on segmenting brain tumor regions from multi-modal MRI scans using the Medical Segmentation Decathlon dataset.

**Dataset:** MSD Task01_BrainTumour  
**Model:** 2D U-Net  
**Input Modalities:** FLAIR, T1w, T1gd, and T2w.

### Segmentation Prediction

![Brain Tumor Segmentation Prediction](Screenshots/Brain_Tumor_Segmentation_Prediction.png)

### MRI and Ground Truth Comparison

![Brain Tumor MRI Ground Truth Comparison](Screenshots/Brain_Tumor_MRI_GroundTruth_Comparison.png)

### Segmentation Results

| Class | Validation Dice Score |
|---|---:|
| Edema | 0.8181 |
| Non-enhancing Tumor | 0.6632 |
| Enhancing Tumor | 0.8621 |
| **Mean Foreground Dice** | **0.7812** |

*Note: Segmentation scores are reported on the validation set.*

---

## Datasets

### HAM10000 – Skin Lesion Classification
- [Kaggle Dataset](https://www.kaggle.com/datasets/kmader/skin-cancer-mnist-ham10000)
- [Harvard Dataverse](https://doi.org/10.7910/DVN/DBW86T)

### Medical Segmentation Decathlon – Brain Tumor
- [Official Website](https://medicaldecathlon.com/)
- [Dataset Download](https://medicaldecathlon.com/dataaws/)

---

## Technologies and Tools

- Python
- TensorFlow / Keras
- EfficientNetB0
- U-Net Architecture
- Convolutional Neural Networks (CNNs)
- NumPy and Pandas
- Matplotlib
- Scikit-learn
- Google Colab
- Jupyter Notebook

---

## Project Structure

```text
MedVision-AI/
│
├── README.md
├── MedVision_AI_Final_Cleaned.ipynb
│
└── Screenshots/
    ├── Brain_Tumor_Segmentation_Prediction.png
    ├── Brain_Tumor_MRI_GroundTruth_Comparison.png
    ├── Skin_Lesion_Dataset_Samples.png
    ├── Skin_Lesion_Image_Preprocessing.png
    ├── Skin_Lesion_ROC_Curves.png
    └── Skin_Lesion_Confusion_Matrix.png
```

---

## Team Members

- **Shaden Bawazir** — [GitHub Profile](https://github.com/ShadenBawazir)
- **Layal Alsulaimani** — [GitHub Profile](https://github.com/layalbs)

---

## Disclaimer

This project was developed for academic and educational purposes. It is a research prototype and is not intended to replace professional medical judgment, clinical diagnosis, or medical examination.
