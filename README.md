# EOG-Based Calculator

This project presents an **Electrooculography (EOG) based calculator system** that enables users to perform calculator operations using eye movement signals.  
The system processes EOG signals, extracts meaningful features, and classifies eye movements using machine learning techniques to control a calculator interface.

---

## 🚀 Project Overview

- **Domain**: Biomedical Signal Processing / Human–Computer Interaction  
- **Signal Type**: Electrooculography (EOG)  
- **Classification Model**: Support Vector Machine (SVM)  
- **Application**: Eye-controlled Calculator Interface  
- **Programming Language**: Python  

---

## 🧠 System Workflow

1. EOG signal acquisition  
2. Signal preprocessing  
3. Feature extraction (frequency domain)  
4. Classification using SVM  
5. Calculator control via classified eye movements  

---

## 📊 Data Preparation and Preprocessing

The raw EOG signals were preprocessed to remove noise and make them suitable for feature extraction and classification.

### Preprocessing Steps:
- **Band-pass filtering**
  - Low cut frequency: **0.5 Hz**
  - High cut frequency: **20 Hz**
  - Filter order: **5**
- **Down-sampling**
  - Signals down-sampled to **50 samples/second**

These steps enhance signal quality and reduce computational complexity. :contentReference[oaicite:1]{index=1}

---

## 🔍 Feature Extraction

Feature extraction was performed in the **frequency domain** using the **Power Spectral Density (PSD)** of the EOG signals.

### Extracted Features:
For both **horizontal** and **vertical** EOG channels:
- Mean
- Variance
- Energy
- Standard Deviation

### Feature Vector Structure:
The final dataset has the shape **100 × 9**, where each row represents one sample:


These features capture the statistical and energy characteristics of eye movements. :contentReference[oaicite:2]{index=2}

---

## 🤖 Classification Model

### Support Vector Machine (SVM)

The primary classifier used in this project is **Support Vector Machine (SVM)**.

### Hyperparameter Tuning:
A grid search approach was used to optimize model performance.

- **C (Regularization Parameter)**:  
  Values tested: `[0.1, 1, 10, 100]`  
  **Best value**: `100`

- **Gamma**:  
  Values tested: `[0.1, 0.01, 0.001]`  
  **Best value**: `0.1`

- **Kernel Types Tested**:  
  `linear`, `rbf`, `poly`, `sigmoid`  
  **Best kernel**: `linear`

:contentReference[oaicite:3]{index=3}

---

## 📈 Classification Results

### Model Performance Comparison:

| Classifier        | Accuracy | Precision | Recall | F1-Score |
|------------------|----------|-----------|--------|----------|
| **SVM**          | **90%**  | 0.90      | 0.88   | 0.68     |
| Decision Tree    | 65%      | 0.65      | 0.66   | 0.63     |

The SVM classifier significantly outperformed the Decision Tree model and was selected as the final model. :contentReference[oaicite:4]{index=4}

---

## 🖥 User Interface

The system includes a **graphical calculator interface** that allows users to:

- Enter calculations using eye movements
- Perform basic arithmetic operations
- View results in real time

The interface layout is designed to be simple and accessible, making it suitable for assistive technology applications. :contentReference[oaicite:5]{index=5}

---

## 🛠 Technologies Used

- Python
- NumPy
- SciPy
- scikit-learn
- Signal Processing Techniques
- EOG Sensors (Data Source)

---

## 🎯 Applications

- Assistive technologies for users with motor disabilities  
- Human–Computer Interaction systems  
- Biomedical signal-based control systems  

---

## 📌 Future Improvements

- Real-time EOG signal acquisition
- Deep learning-based classification
- Wireless EOG sensors integration
- Enhanced GUI design
- Multi-command expansion

---

## 📜 License

This project is intended for **educational and research purposes**.
