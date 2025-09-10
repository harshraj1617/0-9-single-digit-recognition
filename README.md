# 🖋️ Digit Recognizer (MNIST) with CNN + XGBoost Ensemble

This project is a solution to the **[Kaggle Digit Recognizer competition](https://www.kaggle.com/c/digit-recognizer)**.  
It predicts handwritten digits (0–9) from the **MNIST dataset** using **Deep Learning (CNN)** and **XGBoost**, combined in an **ensemble model** for higher accuracy.

---

## 📂 Dataset
- Train: **42,000 images** (28×28 pixels, labeled)  
- Test: **28,000 images** (28×28 pixels, unlabeled)  
- Each image is a **flattened 784-length vector** in CSV format.

---

## ⚙️ Preprocessing
- Normalized pixel values (`0–255 ➝ 0–1`).  
- Reshaped to **(28, 28, 1)** for CNN.  
- Train–Validation–Test split: **60% train, 20% val, 20% test**.  
- Data Augmentation applied:
  - Random rotation (±15°)  
  - Width/height shift (±10%)  
  - Zoom (±10%)  

---

## 🏗️ Model Architectures

### 🔹 1. Convolutional Neural Network (CNN)
```
Conv2D(32, kernel_size=3, padding="same") → BatchNorm → LeakyReLU → MaxPool(2) → Dropout(0.25)
Conv2D(64, kernel_size=3, padding="same") → BatchNorm → LeakyReLU → MaxPool(4) → Dropout(0.25)
Conv2D(128, kernel_size=3, padding="same") → LeakyReLU → MaxPool(2) → Dropout(0.25)
Flatten → Dense(256, relu, l2) → Dropout(0.5)  
Dense(128, relu, l2) → Dense(64, relu, l2) → Dense(10, softmax)
```

- Optimizer: **Adam**  
- Loss: **Sparse Categorical Crossentropy**  
- Regularization: **Dropout + L2**  

📊 **CNN Performance**  
- Train Accuracy: ~97.8%  
- Validation Accuracy: ~98.9%  
- Test Accuracy: **98.8%**

---

### 🔹 2. XGBoost Classifier
- Input: Flattened 784-pixel vectors  
- Objective: `multi:softprob`  
- Used default hyperparameters (can be tuned with grid search).  

📊 **XGBoost Performance**  
- Accuracy ~97.2%  

---

### 🔹 3. Ensemble (CNN + XGBoost)
- Predictions from both models combined.  
- Final class = average of CNN + XGB outputs.  

📊 **Ensemble Performance**  
- Accuracy: **~99% on validation/test**  
- Submission ready for Kaggle leaderboard.  

---

## 🚀 Training Logs (CNN)

| Epoch | Train Acc | Val Acc | Val Loss |
|-------|-----------|---------|----------|
| 1     | 48%       | 95.6%   | 0.387    |
| 5     | 95.7%     | 98.1%   | 0.136    |
| 10    | 97.2%     | 98.5%   | 0.104    |
| 15    | 97.8%     | 98.9%   | 0.083    |

---

## 📊 Results
- Test Accuracy: **98.9% (CNN)**  
- Ensemble Accuracy: **~99%**  
- Kaggle Submission: CSV + ZIP format generated.  

---

## 📦 Submission File
The submission file is generated as:

```csv
ImageId,Label
1,2
2,0
3,9
...
28000,4
```

Saved at:  
```
/kaggle/working/submission.csv  
/kaggle/working/submission.zip  
```

---

## 🖼️ Visualization
Random predictions plotted for test images with predicted labels.  

```python
plt.imshow(img, cmap='gray')
plt.title(f"Pred: {predicted_labels[idx]}")
```

---

## ✅ Future Improvements
- Hyperparameter tuning for XGBoost.  
- Use CNN with deeper architecture (ResNet-like).  
- Try CNN + Random Forest ensemble.  
- Experiment with learning rate schedules & early stopping.  

---

## 📌 Requirements
- Python 3.x  
- TensorFlow / Keras  
- XGBoost  
- NumPy, Pandas, Matplotlib  

---

## 🤝 Acknowledgements
- [Kaggle Digit Recognizer Competition](https://www.kaggle.com/c/digit-recognizer)  
- MNIST Dataset  
- TensorFlow & XGBoost teams  

---

## 👤 Author
**Harsh Raj Singh**  
🚀 Passionate about Computer Vision & Deep Learning  
