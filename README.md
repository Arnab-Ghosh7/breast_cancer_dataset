# 🩺 Breast Cancer Detection using Machine Learning

This repository contains a **machine learning project** that uses the Breast Cancer dataset to classify tumors as **Malignant (M)** or **Benign (B)** based on various cell nucleus features computed from digitized images of fine needle aspirates (FNA) of breast masses.  

The goal is to **build, train, and evaluate** classification models to assist in early breast cancer detection.

---

## 📂 Project Structure
breast_cancer_dataset-main/
│
├── breast-cancer-data-set.ipynb 

├── archive.zip # Zipped dataset folder

│ └── Breast_cancer_dataset.csv # Main dataset file

├── README.md # Project documentation



---

## 📊 Dataset Information
The dataset (`Breast_cancer_dataset.csv`) includes **30 features** computed from a digitized image of a breast mass, describing characteristics such as:

- **Radius** (mean of distances from center to points on the perimeter)
- **Texture** (standard deviation of gray-scale values)
- **Perimeter**
- **Area**
- **Smoothness**
- **Compactness**
- **Concavity**
- **Symmetry**
- **Fractal Dimension**

**Target variable:**
- `M` → Malignant
- `B` → Benign


## ⚙️ Installation
Clone this repository and install required dependencies:

```bash
git clone https://github.com/yourusername/breast_cancer_dataset.git
cd breast_cancer_dataset-main
pip install -r requirements.txt
```
