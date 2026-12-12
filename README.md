# 🧠 Quantitative Non-Paired Assessment of Real and Synthetic Retinal OCT Images

A project that checks **how close synthetic retinal OCT images are to real ones**, without needing matching image pairs.

---

## 📌 Table of Contents
- [Overview](#-overview)
- [Why This Project](#-why-this-project)
- [Datasets](#-datasets)
- [Workflow](#-workflow)
- [Tech Stack](#-tech-stack)
- [Getting Started](#-getting-started)
- [Results](#-results)
- [Future Work](#-future-work)
- [Author](#-author)

---

## 🔍 Overview

OCT (Optical Coherence Tomography) is an imaging technique used to scan the retina. Real OCT data is limited because of privacy rules and labeling cost, so synthetic (AI-generated) images are often used to fill the gap.

The big question: **are these synthetic images actually realistic?**

Real and synthetic images don't come in pairs, so this project compares them at the **dataset (distribution) level** using quantitative metrics instead of one-to-one comparison.

---

## 💡 Why This Project

- 🏥 Medical data is scarce and hard to share
- 🤖 Synthetic images can help train better models
- 📏 But they're only useful if they're close to real data
- ❌ Paired comparison isn't possible, so a **non-paired assessment** is needed

---

## 📂 Datasets

| Type | Dataset | Source |
|------|---------|--------|
| 🧪 Synthetic | [serag-ai/Synthetic-Ophthalmology-Images](https://huggingface.co/datasets/serag-ai/Synthetic-Ophthalmology-Images) | Hugging Face |
| 🩻 Real | [Kermany2018 Retinal OCT](https://www.kaggle.com/datasets/paultimothymooney/kermany2018) | Kaggle |

---

## ⚙️ Workflow

```
Load datasets
     │
     ▼
Random sampling (2000 synthetic images, seed = 42)
     │
     ▼
Resize to 224 x 224
     │
     ▼
Normalize pixels to [0, 1]
     │
     ▼
Same preprocessing for real images
     │
     ▼
Non-paired quantitative comparison
```

### Step by step

1. **Load data**: synthetic images from Hugging Face `datasets`, real images from Kaggle via `kagglehub`
2. **Sample**: randomly pick 2000 synthetic images (`shuffle(seed=42)`) for a fixed, reproducible subset
3. **Resize**: all images to `224 x 224`
4. **Normalize**: convert to `float32` and scale pixel values to the `0-1` range
5. **Real images**: randomly sample 2000 images from the Kermany2018 train set (`seed = 42`) and apply the same preprocessing
6. **Features**: extract 2048-dim features from both sets using a pretrained InceptionV3 (ImageNet)
7. **Metrics**: compute FID and KID on the features, plus pixel-intensity statistics

---

## 🛠️ Tech Stack

- **Language:** Python
- **Deep learning:** TensorFlow
- **Data:** Hugging Face `datasets`, `kagglehub`
- **Processing:** NumPy, Pillow
- **Analysis and plots:** scikit-learn, Matplotlib, Seaborn
- **Environment:** Google Colab

---

## 🚀 Getting Started

**1. Clone the repo**
```bash
git clone https://github.com/Nuka-Sri-Vyshnavi/Quantitative-Non-Paired-Assessment-of-Real-and-Synthetic-Retinal-OCT-Images.git
cd Quantitative-Non-Paired-Assessment-of-Real-and-Synthetic-Retinal-OCT-Images
```

**2. Install dependencies**
```bash
pip install datasets huggingface_hub tensorflow scikit-learn matplotlib seaborn kagglehub
```

**3. Run the notebook**

Open the notebook in Google Colab or Jupyter and run the cells in order.

🔗 [Open the notebook in Colab](https://colab.research.google.com/drive/1e0McaJxk8gncX9vgzrMf89gFLKktKj9T#scrollTo=pxwmeeamDbVZ)

> 🔑 The Kaggle dataset downloads through `kagglehub`. You may need Kaggle credentials set up.

---

## 📊 Results

### Quantitative comparison (2000 real vs 2000 synthetic images)

| Metric | Value | Meaning |
|--------|-------|---------|
| FID | 54.07 | Distance between real and synthetic features (lower = more similar) |
| KID | 0.0398 +/- 0.0021 | Same idea as FID, more stable on small sets (lower = more similar) |
| Mean intensity | Real 0.194, Synthetic 0.237 | Average brightness per image |
| Std intensity | Real 0.196, Synthetic 0.205 | Average contrast per image |
| Wasserstein distance (mean intensity) | 0.0493 | Difference between the two brightness distributions (lower = more similar) |

### Key findings

- FID and KID show a **moderate gap**: the synthetic images are not identical to the real ones in feature space.
- Synthetic images are **slightly brighter** on average (0.237 vs 0.194) and their brightness is more spread out, while contrast is similar (0.205 vs 0.196).
- The intensity histograms overlap but are not the same: real images cluster around 0.1-0.2, synthetic images have a wider spread.

### Limitations

- Only 2000 images per set were used, not the full datasets.
- Features come from an ImageNet-trained InceptionV3, not an OCT-specific model, so the FID here is not directly comparable to FID values from other papers.
- Real images were sampled from all four classes together, not class by class.

### Dataset summary

| Item | Value |
|------|-------|
| Synthetic images available | 26,848 |
| Synthetic image size (original) | 512 x 512, RGB |
| Synthetic images sampled | 2,000 (seed = 42) |
| Real images available (train) | 83,484 |
| Real images sampled | 2,000 (seed = 42) |
| Size after preprocessing | 224 x 224 x 3 |
| Pixel range after normalization | 0 to 1 (float32) |
| Real dataset classes | CNV, DME, DRUSEN, NORMAL |
| Real dataset splits | train, val, test (OCT2017) |

---

## 🔮 Future Work

- Use the full real and synthetic datasets
- Add more metrics and compare them
- Test on class-wise subsets (e.g., CNV, DME, Drusen, Normal)
- Train a classifier on synthetic data and test it on real data

---

## 👩‍💻 Author

**Sri Vyshnavi Nuka**,Poojitha
