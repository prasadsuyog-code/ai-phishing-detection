# AI-Powered Phishing Detection through Multi-Modal Analysis

**Author:** Suyog Prasad Hulikunte Raviprasad  
**Institution:** University of Salford, Manchester  
**Supervisor:** Olayinka Adeboye  
**Student ID:** 00791456

---

## 📋 Overview

This repository contains the complete implementation of an AI-powered phishing detection system that investigates whether combining multiple detection methods (multi-modal analysis) improves accuracy compared to single-vector approaches.

The system analyses both **email metadata** and **URL features** using:
- Neural Networks (TensorFlow)
- Traditional ML classifiers (Random Forest, XGBoost, SVM)
- Ensemble learning techniques

**Dataset:** 205,052 email samples + 11,055 URL samples  
**Code:** Google Colab notebook (Python 3.8 with TensorFlow 2.x, scikit-learn)

---

## 🎯 Key Findings

### Performance Summary

| Modality | Best Algorithm | F1-Score | Accuracy | Matthews CC |
|----------|---|----------|----------|---------|
| **Email** | XGBoost | 0.1737 | 97.24% | 0.269 |
| **URL** | XGBoost | **0.9786** ✓ | 97.60% | 0.9514 |
| **Multi-Modal** | Voting Classifier | 0.9523 ❌ | 95.21% | — |

### Major Insights

1. **URL analysis is highly effective** — achieved 97.86% F1-score, proving technical indicators are strong phishing signals
2. **Email analysis failed significantly** — only 17.37% F1-score due to:
   - Extreme class imbalance (only 1.32% phishing samples)
   - Insufficient feature representation (numerical metadata only, no NLP)
3. **Multi-modal integration paradox** — combining email + URL resulted in **2.68% performance drop**
   - Feature importance: URL = 90.1%, Email = 9.9%
   - Poor-performing modules contaminate ensemble decisions
4. **Performance threshold principle** — modules with F1 < 70% should be excluded from ensembles

---

## 📊 Datasets

### Email Phishing Dataset
- **Samples:** 205,052 (after cleaning)
- **Features:** 8 numerical
- **Class distribution:** 
  - Legitimate: 98.68% (202,354)
  - Phishing: 1.32% (2,698)

**Features:**
```
- num_words              (word count)
- num_unique_words       (unique word count)
- num_stopwords          (common words)
- num_links              (number of hyperlinks)
- num_unique_domains     (distinct domains)
- num_email_addresses    (email addresses found)
- num_spelling_errors    (misspellings)
- num_urgent_keywords    (urgency indicators: "urgent", "verify", "confirm")
```

### URL Phishing Dataset
- **Samples:** 11,055
- **Features:** 30 technical
- **Class distribution:**
  - Legitimate: 44.3% (4,895)
  - Phishing: 55.7% (6,160)

**Key Features:**
```
- having_IP_Address      (IP instead of domain)
- URL_Length             (suspiciously long URLs)
- Shortining_Service     (URL shorteners)
- having_At_Symbol       (@symbol obfuscation)
- having_Double_Slash    (// in suspicious positions)
- abnormal_URL           (domain mismatch patterns)
... and 24 more lexical, host-based, and content-based indicators
```

---

## 🏗️ System Architecture

### Multi-Modal Neural Network

```
┌─────────────────────────────────────────────────────────┐
│                   INPUT LAYER                           │
├─────────────────────────────────────────────────────────┤
│  Email Features (8)          │  URL Features (30)        │
│  - Words, Links, Domains     │  - IP, Length, Symbols    │
└──────────────┬───────────────┴──────────────┬────────────┘
               │                              │
         ┌─────▼──────┐              ┌───────▼────────┐
         │   Email    │              │   URL Branch   │
         │   Branch   │              │  (512-256-128) │
         │ (256-128-  │              │                │
         │   64)      │              └───────┬────────┘
         └─────┬──────┘                      │
               │                             │
               └──────────────┬──────────────┘
                              │
                     ┌────────▼────────┐
                     │  Concatenation  │
                     │  Layer (192D)   │
                     └────────┬────────┘
                              │
                     ┌────────▼────────┐
                     │ Dense Layers    │
                     │ (256-128-64-32) │
                     └────────┬────────┘
                              │
                     ┌────────▼────────┐
                     │    Output       │
                     │  (Phishing?)    │
                     └─────────────────┘
```

**Total Parameters:** 321,857

### Training Details
- **Optimizer:** Adam
- **Loss Function:** Binary Crossentropy
- **Epochs:** 30 (both modules)
- **Batch Size:** Optimized for GPU memory (Google Colab)
- **Validation Split:** 20%

---

## 🛠️ Technologies

```
Python 3.8
├── TensorFlow 2.x        (Deep Learning)
├── Keras                 (Neural Networks)
├── scikit-learn          (ML Algorithms)
├── XGBoost               (Gradient Boosting)
├── pandas                (Data processing)
├── NumPy                 (Numerical operations)
├── Matplotlib            (Visualizations)
└── Seaborn               (Statistical plots)
```

**Environment:** Google Colab (GPU: Tesla T4/V100)

---

## 📁 Repository Structure

```
phishing-detection/
├── README.md                          (This file)
├── SETUP.md                           (Installation & usage guide)
├── LICENSE                            (MIT)
│
├── notebooks/
│   └── codefile.ipynb                 (Complete implementation notebook)
│       ├── Phase 1: Data Acquisition & Exploration
│       ├── Phase 2: Exploratory Data Analysis (EDA)
│       ├── Phase 3: Data Cleaning & Preprocessing
│       ├── Phase 4: Feature Engineering
│       ├── Phase 5: Email Analysis Module
│       ├── Phase 6: URL Analysis Module
│       ├── Phase 7: Multi-Modal Integration
│       ├── Phase 8: Ensemble Models
│       ├── Phase 9: Performance Evaluation
│       └── Phase 10: Results & Analysis
│
├── data/
│   ├── email_phishing_data.csv        (205,052 samples, 8 features)
│   ├── URL Data.csv                   (11,055 samples, 30 features)
│   └── README.md                      (Dataset documentation)
│
├── results/
│   ├── model_performance.txt          (F1-scores, accuracy, etc.)
│   ├── feature_importance/            (Plots for each modality)
│   ├── confusion_matrices/            (Classification matrices)
│   └── ensemble_analysis/             (Multi-modal results)
│
└── docs/
    ├── DISSERTATION.pdf               (Full academic paper)
    ├── FINDINGS.md                    (Key results summary)
    └── FUTURE_WORK.md                 (Next steps & improvements)
```

---

## 🚀 Quick Start

### Option 1: Google Colab (Recommended)
1. Open `notebooks/codefile.ipynb` in Google Colab
2. Datasets load automatically from the repo
3. Run all cells sequentially

### Option 2: Local Environment
```bash
# Clone repository
git clone https://github.com/yourusername/phishing-detection.git
cd phishing-detection

# Install dependencies
pip install -r requirements.txt

# Run Jupyter notebook
jupyter notebook notebooks/codefile.ipynb
```

See [SETUP.md](SETUP.md) for detailed instructions.

---

## 📈 Model Performance

### Email Module (Poor Performance ❌)
```
Algorithm         Precision  Recall   F1-Score  MCC
─────────────────────────────────────────────────
Neural Network    0.0000     0.0000   0.0000    0.0000  (Complete Failure)
Random Forest     0.8636     0.0312   0.0603    0.1611
XGBoost          0.7727     0.0979   0.1737    0.2690  (Best, Still Poor)
SVM              0.0000     0.0000   0.0000    0.0000  (Complete Failure)
```

**Reasons for failure:**
- Extreme class imbalance (1.32% phishing)
- 8 numerical features insufficient for semantic analysis
- No actual NLP/text analysis (only metadata)

### URL Module (Excellent Performance ✓)
```
Algorithm         Precision  Recall   F1-Score  MCC      Time (train)
─────────────────────────────────────────────────────────────────
Neural Network    0.9552     0.9521   0.9536    0.8956   ~5 min
Random Forest     0.9680     0.9838   0.9758    0.9451   ~45 sec
XGBoost          0.9727     0.9846   0.9786    0.9514   ~60 sec ⭐
Gradient Boost   0.9689     0.9878   0.9783    0.9506   ~2 min
```

**Key discriminative features:**
1. `having_IP_Address` (highest importance)
2. `abnormal_URL`
3. `URL_Length`
4. `Shortining_Service`
5. `having_At_Symbol`

### Multi-Modal Ensemble (Paradoxical Result ⚠️)
```
Approach              F1-Score   Change from URL-Only
─────────────────────────────────────────────
Email Only           0.1737     -82.24% ❌
URL Only            0.9786     Baseline ✓
Multi-Modal         0.9523     -2.68% ⚠️ DEGRADATION
```

**Feature Contribution:**
- URL features: 90.1% (dominant)
- Email features: 9.9% (noise)

---

## 🔍 Experimental Validation

### Cross-Validation Results
- **5-Fold CV on URL data:** 
  - Mean F1: 0.9342
  - Std Dev: ±0.0089
  - **Conclusion:** Stable, good generalization

### Ablation Studies Performed
- ✓ Individual model performance (NN vs RF vs XGB vs SVM)
- ✓ Email feature importance analysis
- ✓ URL feature importance analysis
- ✓ Multi-modal fusion strategies (early, intermediate, late)
- ✓ Ensemble weighting schemes

### Testing on Imbalanced Data
- Original email data: 1.32% phishing
- **Standard techniques failed:** Class weighting ineffective at this extreme ratio
- **Recommendation:** Use SMOTE, ADASYN, or anomaly detection frameworks

---

## 💡 Key Takeaways

### For Practitioners
1. **Focus on URL analysis** — highly reliable, computationally efficient, 97.86% F1
2. **Email analysis needs NLP** — numerical features alone are insufficient
3. **Don't assume multi-modal is better** — validate component quality first
4. **Deploy URL module standalone** — faster, cheaper, more effective than multi-modal

### For Researchers
1. **Performance threshold principle** — exclude components with F1 < 70% from ensembles
2. **Dataset quality matters more than quantity** — balanced, well-featured data beats massive imbalanced data
3. **Feature engineering is critical** — 30 good URL features > 8 weak email features
4. **Class imbalance requires special methods** — standard techniques fail at 1:75 ratios

### For Security Teams
1. **Invest in technical URL analysis** — IP addresses, length, symbols are strong indicators
2. **Use full-text NLP for emails** — simple word counts miss social engineering
3. **Real-time inference capable** — 3ms per URL sample allows deployment at scale
4. **Interpretable models (Random Forest) useful** — helps debug and train analysts

---

## 🔮 Future Work

### Short-term Improvements
- [ ] Implement SMOTE/ADASYN for email class imbalance
- [ ] Add transformer-based NLP (BERT/GPT) for email analysis
- [ ] Test adaptive weighting in ensemble (confidence-aware)
- [ ] Evaluate on more recent/diverse phishing campaigns

### Medium-term Research
- [ ] Federated learning for privacy-preserving email analysis
- [ ] Graph neural networks for URL-domain relationships
- [ ] Generative adversarial networks (GANs) for synthetic phishing data
- [ ] Adversarial robustness testing against evasion attacks

### Long-term Directions
- [ ] One-class classification / anomaly detection frameworks
- [ ] Real-time multi-modal fusion with drift detection
- [ ] Explainability/interpretability for security analysts
- [ ] Cross-organizational ensemble deployment

See [FUTURE_WORK.md](docs/FUTURE_WORK.md) for detailed discussion.

---

## 📚 Citation

**If you use this work, please cite:**

```bibtex
@mastersthesis{hulikunte2025phishing,
  author = {Hulikunte Raviprasad, Suyog Prasad},
  title = {AI-Powered Phishing Detection through Multi-Modal Analysis},
  school = {University of Salford, Manchester},
  year = {2025},
  supervisor = {Olayinka Adeboye},
  studentid = {00791456}
}
```

Or in plain text:
```
Hulikunte Raviprasad, S. P. (2025). AI-Powered Phishing Detection through 
Multi-Modal Analysis. University of Salford, Manchester. 
Supervisor: Olayinka Adeboye.
```

---

## 📄 License

This project is licensed under the **MIT License** — see [LICENSE](LICENSE) file for details.

You're free to use this code for academic research, commercial projects, and open-source contributions with proper attribution.

---

## 🤝 Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit changes with clear messages
4. Push to branch and open a Pull Request

---

## 📞 Contact & Questions

**Author:** Suyog Prasad Hulikunte Raviprasad  
**Email:** [Your Email]  
**GitHub:** [Your GitHub Profile]  
**LinkedIn:** [Your LinkedIn]

For questions about:
- **The dissertation:** See full paper in `docs/DISSERTATION.pdf`
- **The code:** Check `notebooks/codefile.ipynb` (well-commented)
- **The datasets:** See `data/README.md`
- **The results:** See `results/` directory and `docs/FINDINGS.md`

---

## ⭐ If This Helped You

If you found this project useful, please:
- **⭐ Star the repository**
- **🔗 Share it with colleagues**
- **💬 Provide feedback or suggestions**
- **📝 Cite this work in your research**

---

## 🙏 Acknowledgements

- **Supervisor:** Olayinka Adeboye (University of Salford)
- **Institution:** University of Salford, Manchester
- **Dataset sources:** [Kaggle](https://www.kaggle.com), [UCI ML Repository](https://archive.ics.uci.edu/ml/)
- **Libraries:** TensorFlow, scikit-learn, XGBoost teams

---

**Last Updated:** 2025  
**Status:** ✅ Complete & Published
