# MRI Brain Tumor Detection with CNN

A learning project that explores binary classification of brain MRI images using a Convolutional Neural Network (CNN) implemented with PyTorch. The model predicts one of two labels: **Tumor** or **No Tumor**.

> **Important medical disclaimer:** This repository is an educational experiment, not a clinically validated system. It must not be used to diagnose, screen, or make treatment decisions. Predictions require review by qualified medical professionals.

## Repository structure

```text
MRI-Brain-Tumor-Detection/
├── data/
│   └── BR/
│       ├── yes/       # MRI images labelled as tumor
│       └── no/        # MRI images labelled as no tumor
├── MRI_Brain_Tumor_Detection.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

## Dataset

The supplied dataset contains **252 images**: 154 in `yes` and 98 in `no`. The notebook loads JPG, JPEG, and PNG files from these folders. The original dataset source/licence was not identified in the supplied project archive. Before public redistribution, add the original dataset URL, citation, and licence here, and verify that redistribution is permitted. If not, remove `data/` from the repository and provide download instructions instead.

## Setup

Python 3.10 or 3.11 is recommended. From the repository root:

```bash
python -m venv .venv
```

Activate the environment, then install dependencies:

**Windows PowerShell**
```powershell
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

**macOS / Linux**
```bash
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Launch Jupyter:

```bash
jupyter notebook
```

Open `MRI_Brain_Tumor_Detection.ipynb` and run the cells in order. The notebook selects CUDA when available and otherwise uses the CPU.

## Method overview

1. Read MRI images from the two class folders using OpenCV.
2. Resize images to 128 × 128 pixels and convert them to RGB.
3. Build a custom PyTorch dataset and scale pixel values to [0, 1].
4. Define a CNN with convolution, pooling, and fully connected layers.
5. Train the network using the Adam optimizer and binary cross-entropy loss.
6. Run a prediction on a sample MRI image.

## Current limitations

- This is a small dataset (253 images), so results may not generalize.
- The original notebook's workflow does not provide a proper independent train/validation/test evaluation. Training and evaluating on the same images can produce misleadingly high accuracy.
- Class balance, patient-level separation, external validation, calibration, and explainability should be addressed before making any performance claims.
- No clinical validation has been performed.

Do not report an accuracy value as test performance unless it comes from a correctly separated, untouched test set.

## Future improvements

- Create stratified train/validation/test splits (ideally patient-level).
- Add precision, recall, F1-score, ROC-AUC, and a confusion matrix on the held-out test set.
- Compare against transfer-learning baselines.
- Add Grad-CAM visualizations and error analysis.
- Document dataset provenance and licensing.

## Author

Add your name, GitHub profile, and contact details here.
