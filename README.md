# 🧬 Embryo Stage Classification using CNN + LSTM

> A deep learning pipeline for **temporal embryo development stage prediction** using sequence modeling.

---

## 🚀 Overview

This project predicts **embryo developmental stages** from time-lapse image sequences using a hybrid architecture:

- 🧠 CNN extracts spatial features
- 🔁 LSTM captures temporal progression
- 🎯 Multi-objective loss improves classification + ordinal consistency

---

## 🧩 Problem Statement

Embryo development is a **time-dependent biological process**.  
Single-frame models ignore temporal context → poor performance.

👉 Goal:
- Predict correct stage
- Respect **ordered progression** (t2 → t3 → t4 ...)

---

## 🏗️ Model Architecture

---

## 🧠 Key Improvements (v2)

### ⚠️ Problems in v1
- Loss exploding due to ordinal scale
- Frozen CNN → poor feature adaptation
- Weak temporal learning

### ✅ Fixes in v2

- ✔ Ordinal labels normalized → stable loss
- ✔ Partial CNN fine-tuning (last 2 blocks)
- ✔ Differential learning rates:
  - CNN → `1e-4`
  - LSTM → `1e-3`
- ✔ LayerNorm before LSTM
- ✔ Sequence length increased → `10`
- ✔ Early stopping on classification signal
- ✔ ReduceLROnPlateau scheduler

---

## 📊 Loss Function

We use a **combined objective**:

\[
L = L_{WCE} + \lambda_{ord} \cdot L_{ord}
\]

- `L_WCE` → Weighted Cross Entropy (classification)
- `L_ord` → MSE on stage order (ordinal constraint)

### 💡 Why this matters

Embryo stages are **not independent classes**  
They follow a progression → model must learn order.

---

## 🗂️ Dataset

- Time-lapse embryo images
- Annotated with developmental stages:

---

## 🧠 Key Improvements (v2)

### ⚠️ Problems in v1
- Loss exploding due to ordinal scale
- Frozen CNN → poor feature adaptation
- Weak temporal learning

### ✅ Fixes in v2

- ✔ Ordinal labels normalized → stable loss
- ✔ Partial CNN fine-tuning (last 2 blocks)
- ✔ Differential learning rates:
  - CNN → `1e-4`
  - LSTM → `1e-3`
- ✔ LayerNorm before LSTM
- ✔ Sequence length increased → `10`
- ✔ Early stopping on classification signal
- ✔ ReduceLROnPlateau scheduler

---

## 📊 Loss Function

We use a **combined objective**:

\[
L = L_{WCE} + \lambda_{ord} \cdot L_{ord}
\]

- `L_WCE` → Weighted Cross Entropy (classification)
- `L_ord` → MSE on stage order (ordinal constraint)

### 💡 Why this matters

Embryo stages are **not independent classes**  
They follow a progression → model must learn order.

---

## 🗂️ Dataset

- Time-lapse embryo images
- Annotated with developmental stages:

- Total classes: **16**

---

## 🔄 Data Pipeline

- Video-wise splitting (avoids leakage)
- Sequence generation (length = 10)
- Sampling strategy for imbalance

---

## ⚙️ Training Configuration

| Parameter        | Value        |
|-----------------|-------------|
| Epochs          | 50          |
| Batch Size      | 8–16        |
| Sequence Length | 10          |
| Optimizer       | AdamW       |
| Scheduler       | ReduceLROnPlateau |
| Early Stopping  | Patience = 8 |

---

## 🧪 Data Augmentation

- Resize → 224x224
- Grayscale → 3 channels
- Random horizontal flip
- Color jitter

---

## 📈 Why This Model Works

### 🔍 Key Insight

Embryo development is:
- Sequential
- Ordered
- Visually subtle

👉 So we combine:
- CNN → spatial understanding
- LSTM → temporal evolution
- Ordinal loss → biological correctness

---

## ⚡ Performance Strategy

- Avoid feature caching → supports fine-tuning
- Balanced sampling → handles class imbalance
- Multi-loss training → improves robustness

---

## 🛠️ Tech Stack

- PyTorch
- MobileNetV2
- NumPy, Pandas
- Matplotlib, Seaborn

---

## 📌 Future Improvements

- 🚀 Transformer-based temporal modeling
- 🎯 Attention over frames
- 📉 Better imbalance handling (Focal Loss)
- 🔍 Explainability (Grad-CAM)

---

## 💬 Final Takeaway

This is not just classification —  
it’s **sequence-aware biological modeling**.

Most models ignore time.  
This one doesn’t.

---
