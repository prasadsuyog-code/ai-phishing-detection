# Setup & Installation Guide

## 🚀 Quick Start Options

### Option 1: Google Colab (No Installation Needed) ⭐ RECOMMENDED

1. Go to [Google Colab](https://colab.research.google.com/)
2. Click **"File" → "Open notebook"** → **"GitHub"**
3. Paste this repo URL: `https://github.com/yourusername/phishing-detection`
4. Select `notebooks/codefile.ipynb`
5. Click **"Run all"** (Ctrl+F9)

**Advantages:**
- ✓ Free GPU (Tesla T4/V100)
- ✓ Pre-installed libraries (TensorFlow, scikit-learn, etc.)
- ✓ No setup required
- ✓ Easy data handling
- ✓ Export results directly

---

### Option 2: Local Installation (Windows/Mac/Linux)

#### Prerequisites
- Python 3.8+ installed
- pip package manager
- 4GB+ RAM (8GB+ recommended)
- GPU optional but recommended for faster training

#### Step 1: Clone Repository

```bash
git clone https://github.com/yourusername/phishing-detection.git
cd phishing-detection
```

#### Step 2: Create Virtual Environment (Recommended)

**Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

**Mac/Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

#### Step 3: Install Dependencies

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

**Or install individually:**

```bash
pip install tensorflow==2.13.0
pip install scikit-learn==1.3.0
pip install xgboost==2.0.0
pip install pandas==2.0.0
pip install numpy==1.24.0
pip install matplotlib==3.7.0
pip install seaborn==0.12.0
pip install jupyter==1.0.0
pip install ipython==8.12.0
```

#### Step 4: Download Datasets

The datasets are included in the repo at `data/`. If you need to download them separately:

- **Email dataset:** `email_phishing_data.csv` (11.8 MB)
- **URL dataset:** `URL Data.csv` (0.84 MB)

Or download from:
- [Kaggle Phishing Email Dataset](https://www.kaggle.com/datasets/)
- [UCI ML Repository](https://archive.ics.uci.edu/ml/)

#### Step 5: Launch Jupyter Notebook

```bash
jupyter notebook
```

This opens Jupyter in your browser. Navigate to `notebooks/codefile.ipynb` and open it.

---

## 🔧 Hardware Requirements

### Minimum
- **CPU:** Dual-core processor
- **RAM:** 4 GB
- **Storage:** 2 GB (code + datasets)
- **Training Time:** ~30-45 minutes per module

### Recommended
- **CPU:** 4-core processor or better
- **RAM:** 8 GB+
- **GPU:** NVIDIA GPU with CUDA support (10GB+ VRAM)
- **Storage:** 5 GB SSD
- **Training Time:** ~5-10 minutes with GPU

### Google Colab (Best for This Project)
- Automatic GPU access (Tesla T4/V100)
- 12GB RAM
- Free tier suitable for this dataset size
- All libraries pre-installed

---

## 📦 Dependencies

See `requirements.txt`:

```
tensorflow>=2.13.0
tensorflow-gpu>=2.13.0  # Optional, for GPU acceleration
scikit-learn>=1.3.0
xgboost>=2.0.0
pandas>=2.0.0
numpy>=1.24.0
matplotlib>=3.7.0
seaborn>=0.12.0
jupyter>=1.0.0
ipython>=8.12.0
scipy>=1.10.0
```

---

## 🐍 Python Version Compatibility

- ✅ Python 3.8 (tested)
- ✅ Python 3.9
- ✅ Python 3.10
- ✅ Python 3.11
- ⚠️ Python 3.12 (may have compatibility issues with TensorFlow)

---

## 🚨 Troubleshooting

### Issue: Import Error for TensorFlow

**Windows Error:**
```
ImportError: No module named 'tensorflow'
```

**Solution:**
```bash
pip install --upgrade tensorflow
```

Or use conda:
```bash
conda install -c conda-forge tensorflow
```

---

### Issue: CUDA Not Found (GPU Users)

**Error:**
```
Could not load dynamic library 'cudart64_*.dll'
```

**Solution:**
1. Install NVIDIA CUDA Toolkit (version matching TensorFlow)
2. Install cuDNN
3. Add to system PATH
4. Or use CPU-only version:
```bash
pip install tensorflow-cpu
```

---

### Issue: Out of Memory

**Error:**
```
ResourceExhaustedError: OOM when allocating tensor
```

**Solutions:**
- Reduce batch size in notebook
- Use Google Colab (more RAM)
- Process data in smaller chunks
- Use 32-bit floats instead of 64-bit

---

### Issue: Dataset Not Found

**Error:**
```
FileNotFoundError: 'email_phishing_data.csv' not found
```

**Solution:**
Make sure you're in the correct directory:
```bash
# Check current directory
pwd  # or 'cd' on Windows

# Navigate to project root
cd phishing-detection

# Verify data exists
ls data/  # or 'dir data/' on Windows
```

---

### Issue: Jupyter Notebook Won't Start

**Error:**
```
Command 'jupyter' not found
```

**Solution:**
```bash
# Make sure virtual environment is activated
source venv/bin/activate  # Mac/Linux
venv\Scripts\activate     # Windows

# Install Jupyter
pip install jupyter

# Start Jupyter
jupyter notebook
```

---

## 📊 Running the Notebook

### In Google Colab

1. Open notebook
2. Click **Runtime → Change runtime type** → Select **GPU**
3. Run cells sequentially (Shift+Enter)
4. Each section takes 5-10 minutes

### Locally with Jupyter

1. `jupyter notebook`
2. Open `notebooks/codefile.ipynb`
3. Click **Cell → Run All** or run cells manually
4. Each section takes 10-30 minutes depending on hardware

### Monitor Progress

The notebook prints progress for each phase:
```
================================================================================
PHASE 1: DATA ACQUISITION AND INITIAL EXPLORATION
================================================================================

Loading datasets...
Dataset Loading Summary:
Email dataset shape: (524846, 9)
URL dataset shape: (11055, 32)
```

---

## 🔄 Expected Output

After running the full notebook, you should see:

1. **Data exploration plots** (class distribution, correlations)
2. **Preprocessing summary** (duplicates removed, outliers detected)
3. **Feature importance visualizations** (for each modality)
4. **Training history graphs** (loss/accuracy curves)
5. **Model performance tables** (precision, recall, F1-score)
6. **Confusion matrices** (for each classifier)
7. **ROC curves** (model comparison)
8. **Feature contribution analysis** (multi-modal ensemble)

---

## 💾 Saving Results

The notebook automatically saves visualizations. To save outputs:

**In Google Colab:**
```python
from google.colab import files
files.download('results/model_performance.csv')
```

**Locally:**
Results are saved to:
- `results/` directory
- Plots as `.png` files
- Data as `.csv` files

---

## 🆘 Getting Help

### Common Issues Resolution

1. **Check Python version:**
   ```bash
   python --version
   ```
   Should be 3.8+

2. **Verify pip is updated:**
   ```bash
   pip install --upgrade pip
   ```

3. **Test TensorFlow installation:**
   ```python
   python -c "import tensorflow as tf; print(tf.__version__)"
   ```

4. **Check GPU availability (if using GPU):**
   ```python
   python -c "import tensorflow as tf; print(tf.config.list_physical_devices('GPU'))"
   ```

### Getting Support

- 📖 Check `README.md` for overview
- 📝 Review notebook comments for explanations
- 📊 See `docs/FINDINGS.md` for results interpretation
- 📚 Read full dissertation in `docs/DISSERTATION.pdf`

---

## 🚀 Next Steps After Installation

1. **Run the notebook** — Execute all cells to train models
2. **Review results** — Check `results/` for visualizations
3. **Read findings** — See `docs/FINDINGS.md` for interpretation
4. **Explore code** — Modify hyperparameters and experiment
5. **Cite work** — Use provided citation in your research

---

## 📝 Environment Variables (Optional)

Set these for customization:

```bash
# Control GPU usage
export CUDA_VISIBLE_DEVICES=0  # Use first GPU only

# Control memory growth
export TF_CPP_MIN_LOG_LEVEL=2  # Suppress TensorFlow warnings

# Set random seeds for reproducibility
export PYTHONHASHSEED=42
```

---

## ✅ Verification Checklist

After installation, verify everything works:

- [ ] Python 3.8+ installed
- [ ] Virtual environment created & activated
- [ ] All packages installed (`pip list`)
- [ ] Jupyter working (`jupyter --version`)
- [ ] TensorFlow accessible (`python -c "import tensorflow"`)
- [ ] Datasets present (`data/*.csv` exist)
- [ ] Notebook opens in Jupyter/Colab

---

**You're all set!** 🎉

Proceed to `notebooks/codefile.ipynb` and start running the analysis.

For detailed results interpretation, see `docs/FINDINGS.md`.
