# 📊 TEFIA: Citation Count Prediction Model

## 🧠 Overview

This project implements a deep learning-based model for predicting the **future citation counts of scientific papers** using the **TEFIA (Temporal Evolution and Fine-Grained Information Aggregation)** framework.

The model leverages:

* 📈 Citation network structure
* ⏳ Temporal evolution of papers
* 🔍 Fine-grained metadata (authors, keywords, venue)

to improve prediction accuracy.

---

## 🎯 Objective

To predict the **future citation count** of scientific papers by modeling:

* Network relationships between papers
* Evolution of citations over time
* Importance of different attributes

---

## ⚙️ Model Architecture

The model consists of four major components:

### 🔹 1. Network Representation Module

* Uses **Graph Convolutional Networks (GCN)**
* Captures relationships between papers using adjacency matrix
* Includes **Highway mechanism** for better information flow

---

### 🔹 2. Temporal Evolution Module

* Uses **Bidirectional LSTM (BiLSTM)**
* Learns how paper features evolve over time
* Processes **year-wise graph representations**

---

### 🔹 3. Fine-Grained Information Aggregation

* Uses **Multi-head Attention**
* Assigns importance to:

  * Authors
  * Keywords
  * Venue
* Combines features intelligently

---

### 🔹 4. Citation Prediction Module

* Uses **Logistic Growth Function**:

  [
  \hat{y} = \frac{L}{1 + ae^{-bt}}
  ]

* Models real-world citation growth patterns

---

## 📊 Loss Function

The model uses **MALE (Mean Absolute Logarithmic Error)**:

[
L = |\log(\hat{y}) - \log(y)|
]

✔ Handles large variation in citation counts
✔ Focuses on relative error

---

## 🗂 Dataset

* Dataset: **DBLP / AMiner citation network**
* Contains:

  * Papers
  * Authors
  * Keywords
  * Citation relationships

---

## 🚀 Installation

```bash
git clone https://github.com/your-username/tefia-citation-prediction.git
cd tefia-citation-prediction
pip install -r requirements.txt
```

---

## ▶️ Usage

```bash
python train.py
```

or run the notebook:

```bash
TEFIA_MODEL_dblp.ipynb
```

---

## 🧪 Training

* Optimizer: Adam
* Loss: MALE
* Epochs: configurable
* Batch size: configurable

---

## 📈 Results

* Improved citation prediction accuracy
* Captures:

  * Temporal patterns
  * Network structure
  * Attribute importance

---

## ⚠️ Note

This implementation is a **simplified version of TEFIA** and approximates the original paper. Some advanced components like full WGCN and multi-relation modeling are partially implemented.

---

## 📚 Reference

Zhang, Z., Yu, C., Wang, J., & An, L. (2025).
**A Temporal Evolution and Fine-Grained Information Aggregation Model for Citation Count Prediction.**
Scientometrics.

---

## 👩‍💻 Author

Siddhi Datri

---

## ⭐ Future Improvements

* Full WGCN implementation
* Better memory optimization
* Improved temporal graph construction
* Multi-relation modeling

---

## 🤝 Contributions

Contributions are welcome! Feel free to fork and improve the model.

---

## 📄 License

This project is for academic and educational purposes.
