# Pre-Enhancement Information Recoverability Assessment of Degraded Facial Images through Multi-Factor Image Quality Characterization

## 📌 Project Overview

This research proposes a **pre-enhancement recoverability assessment** for degraded facial images.

Unlike conventional image enhancement methods that directly attempt to restore a degraded image, this research first predicts **how much facial information can realistically be recovered** before enhancement.

The proposed system analyzes multiple image quality characteristics together with facial structural information to estimate a **Recoverability Score (0–100%)**, helping determine whether image enhancement is likely to produce meaningful results.

---

# 🎯 Research Objectives

- Detect and isolate the facial region from degraded images.
- Analyze multiple image quality degradation factors.
- Extract facial structural information using facial landmarks.
- Predict a recoverability score using a neural network.
- Validate the predicted recoverability using existing face restoration models.
- Develop a decision-support system for facial image enhancement.

---

# 🏗 Proposed System Architecture

```text
Original Face Dataset
        │
        ▼
Face Detection
        │
        ▼
Face Crop
        │
        ▼
Controlled Degradation
        │
        ▼
Degraded Image
        │
 ┌──────┴────────┐
 ▼               ▼
Image Quality   Facial
Features        Landmarks
 └──────┬────────┘
        ▼
Feature Vector
        ▼
Neural Network
        ▼
Recoverability Score
        ▼
(Optional)
GFP-GAN / CodeFormer
        ▼
Enhanced Image
```

---

# 🧠 Research Contribution

The novelty of this research is **not image enhancement itself**.

Instead, this work focuses on predicting **whether a degraded facial image is recoverable before enhancement**.

This can reduce unnecessary enhancement attempts and provide a quantitative estimate of expected restoration quality.

---

# ⚙ Technologies

## Programming Language

- Python 3.11+

## Computer Vision

- OpenCV
- MediaPipe
- NumPy
- Pillow
- scikit-image

## Machine Learning

- PyTorch
- scikit-learn

## Data Processing

- Pandas

## Visualization

- Matplotlib

## Image Enhancement

- GFP-GAN
- CodeFormer

---

# 📂 Project Structure

```
Research/

│

├── dataset/
│   ├── original/
│   ├── degraded/
│   ├── restored/
│
├── metadata/
│   ├── degradation.csv
│   ├── features.csv
│   ├── landmarks.csv
│   ├── labels.csv
│
├── models/
│   └── recoverability_model.pth
│
├── scripts/
│   ├── face_detection.py
│   ├── face_crop.py
│   ├── degrade.py
│   ├── extract_features.py
│   ├── landmark.py
│   ├── train_model.py
│   ├── predict.py
│
├── graphs/
│
├── results/
│
├── requirements.txt
│
└── README.md
```

---

# 📊 Dataset

The project uses publicly available facial image datasets.

Possible datasets include:

- FFHQ
- CelebA
- LFW

A custom degraded dataset will be generated using controlled image degradation techniques.

---

# 🔬 Image Degradation Factors

The degraded dataset contains multiple controlled degradation types.

- Gaussian Blur
- Gaussian Noise
- Brightness Variation
- Contrast Variation
- JPEG Compression
- Low Resolution

Each degraded image is stored together with its degradation metadata.

---

# 📈 Extracted Features

The following image quality features are extracted.

- Blur
- Sharpness
- Noise Level
- Brightness
- Contrast
- Entropy
- Edge Density
- Resolution
- Texture Statistics

Facial features include

- Eye visibility
- Nose visibility
- Mouth visibility
- Landmark confidence
- Face geometry

---

# 🧠 Neural Network

The recoverability prediction model is implemented using PyTorch.

Input

```
Feature Vector
```

Output

```
Recoverability Score (0–100%)
```

---

# 🖼 Image Enhancement

Existing pretrained restoration models are used only for validation.

- GFP-GAN
- CodeFormer

These models generate enhanced facial images, which are compared against the original images during training.

---

# 📏 Evaluation Metrics

The system will be evaluated using

- SSIM
- PSNR
- LPIPS
- Face Similarity
- Mean Absolute Error (MAE)
- Root Mean Square Error (RMSE)
- R² Score

---

# 🚀 Installation

Clone the repository.

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
```

Move into the project.

```bash
cd YOUR_REPOSITORY
```

Create a virtual environment.

```bash
python -m venv .venv
```

Activate it.

Windows

```bash
.venv\Scripts\activate
```

Linux / macOS

```bash
source .venv/bin/activate
```

Install dependencies.

```bash
pip install -r requirements.txt
```

---

# ▶ Running the Project

Example

```bash
python scripts/train_model.py
```

or

```bash
python scripts/predict.py
```

---

# 📅 Current Progress

- [x] Research topic finalized
- [x] System architecture designed
- [ ] Dataset preparation
- [ ] Controlled image degradation
- [ ] Feature extraction
- [ ] Facial landmark extraction
- [ ] Neural network implementation
- [ ] Recoverability prediction
- [ ] Validation
- [ ] Final evaluation

---

# 📚 References

This project is based on research in

- Image Quality Assessment (IQA)
- Face Restoration
- Computer Vision
- Deep Learning
- Facial Landmark Detection

