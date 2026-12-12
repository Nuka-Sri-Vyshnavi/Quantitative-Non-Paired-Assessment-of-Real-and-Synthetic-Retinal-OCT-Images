🧠 Quantitative Non-Paired Assessment of Real and Synthetic Retinal OCT Images

A project that checks how close synthetic retinal OCT images are to real ones, without needing matching image pairs.

📌 Table of Contents
Overview
Why This Project
Datasets
Workflow
Tech Stack
Getting Started
Results
Future Work
Author
🔍 Overview

OCT (Optical Coherence Tomography) is an imaging technique used to scan the retina. Real OCT data is limited because of privacy rules and labeling cost, so synthetic (AI-generated) images are often used to fill the gap.

The big question: are these synthetic images actually realistic?

Real and synthetic images don't come in pairs, so this project compares them at the dataset (distribution) level using quantitative metrics instead of one-to-one comparison.

💡 Why This Project
🏥 Medical data is scarce and hard to share
🤖 Synthetic images can help train better models
📏 But they're only useful if they're close to real data
❌ Paired comparison isn't possible, so a non-paired assessment is needed
📂 Datasets
Type	Dataset	Source
🧪 Synthetic	serag-ai/Synthetic-Ophthalmology-Images	Hugging Face
🩻 Real	Kermany2018 Retinal OCT	Kaggle
⚙️ Workflow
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
Step by step
Load data: synthetic images from Hugging Face datasets, real images from Kaggle via kagglehub
Sample: randomly pick 2000 synthetic images (shuffle(seed=42)) for a fixed, reproducible subset
Resize: all images to 224 x 224
Normalize: convert to float32 and scale pixel values to the 0-1 range
Match real data: apply the same preprocessing to real images
Compare: compute quantitative metrics between the real and synthetic sets
🛠️ Tech Stack
Language: Python
Deep learning: TensorFlow
Data: Hugging Face datasets, kagglehub
Processing: NumPy, Pillow
Analysis and plots: scikit-learn, Matplotlib, Seaborn
Environment: Google Colab
🚀 Getting Started

1. Clone the repo

bash
git clone https://github.com/Nuka-Sri-Vyshnavi/Quantitative-Non-Paired-Assessment-of-Real-and-Synthetic-Retinal-OCT-Images.git
cd Quantitative-Non-Paired-Assessment-of-Real-and-Synthetic-Retinal-OCT-Images

2. Install dependencies

bash
pip install datasets huggingface_hub tensorflow scikit-learn matplotlib seaborn kagglehub

3. Run the notebook

Open the notebook in Google Colab or Jupyter and run the cells in order.

🔑 The Kaggle dataset downloads through kagglehub. You may need Kaggle credentials set up.

📊 Results

Add your metric values, tables, and sample image comparisons here.

Metric	Value
metric name	value
🔮 Future Work
Use the full real and synthetic datasets
Add more metrics and compare them
Test on class-wise subsets (e.g., CNV, DME, Drusen, Normal)
Train a classifier on synthetic data and test it on real data

👩‍💻 Author

Sri Vyshnavi Nuka,Poojitha
