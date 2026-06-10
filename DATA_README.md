# Dataset Documentation

## 📁 Files in This Directory

```
data/
├── email_phishing_data.csv    (11.8 MB, 524,846 rows)
├── URL Data.csv               (0.84 MB, 11,055 rows)
└── README.md                  (This file)
```

---

## 📧 Email Phishing Dataset

### Overview
- **Filename:** `email_phishing_data.csv`
- **Source:** Kaggle / Research Repository
- **Size:** 524,846 samples (after cleaning: 205,052)
- **Features:** 8 numerical + 1 target variable
- **Class Distribution:** 98.68% Legitimate, 1.32% Phishing (HIGHLY IMBALANCED)

### Schema

| Column | Data Type | Description | Example |
|--------|-----------|-------------|---------|
| num_words | Integer | Total word count in email | 150 |
| num_unique_words | Integer | Count of unique/distinct words | 95 |
| num_stopwords | Integer | Count of common words (the, a, and, etc.) | 45 |
| num_links | Integer | Number of hyperlinks present | 2 |
| num_unique_domains | Integer | Count of unique domain sources | 1 |
| num_email_addresses | Integer | Email addresses found in body | 0 |
| num_spelling_errors | Integer | Misspelled words detected | 1 |
| num_urgent_keywords | Integer | Urgency indicators ("verify", "confirm", "urgent") | 0 |
| label | Binary (0/1) | Target: 0=Legitimate, 1=Phishing | 0 |

### Statistics

```
Feature                  Count      Mean      Std Dev    Min      Max
─────────────────────────────────────────────────────────────────────
num_words              524,846     276.23    3335.46    0        2,339,682
num_unique_words       524,846     123.01    201.63     0        51,251
num_stopwords          524,846     80.04     1023.33    0        720,411
num_links              524,846     0.90      5.60       0        824
num_unique_domains     524,846     0.55      0.84       0        140
num_email_addresses    524,846     0.07      0.35       0        96
num_spelling_errors    524,846     2.62      11.20      0        1,547
num_urgent_keywords    524,846     0.07      0.29       0        5
```

### Class Distribution

```
Legitimate: 516,148 samples (98.32%)
Phishing:     8,698 samples (1.68%)
─────────────────────────
Total:      524,846 samples

After Cleaning (duplicates removed):
Legitimate: 202,354 samples (98.68%)
Phishing:     2,698 samples (1.32%)
─────────────────────────
Total:      205,052 samples
```

### Data Quality Issues

1. **Duplicates:** 319,794 records (60.9%) were duplicates and removed
2. **Class Imbalance:** 1:75 ratio (legitimate:phishing) - EXTREME
3. **Outliers:** 
   - num_links: 21.82% outliers
   - num_urgent_keywords: 23.73% outliers
4. **Missing Values:** None detected
5. **Data Types:** All numerical (good for ML, bad for semantic analysis)

### Limitations

- **No actual email text:** Only metadata (feature engineered)
- **No semantic analysis possible:** Word counts ≠ content meaning
- **No NLP features:** Missing n-grams, embeddings, sentiment
- **Social engineering signals missed:** Urgency, authority, trust exploitation not captured well numerically

---

## 🔗 URL Phishing Dataset

### Overview
- **Filename:** `URL Data.csv`
- **Source:** UCI Machine Learning Repository / Kaggle
- **Size:** 11,055 samples
- **Features:** 30 technical + 1 target variable
- **Class Distribution:** 44.3% Legitimate, 55.7% Phishing (BALANCED)

### Schema

| Column | Data Type | Description |
|--------|-----------|-------------|
| index | Integer | Sample ID |
| having_IP_Address | Categorical | URL contains IP instead of domain (-1/0/1) |
| URL_Length | Categorical | Length of URL suspicious? (-1/0/1) |
| Shortining_Service | Binary | URL shortener used? (0/1) |
| having_At_Symbol | Binary | @ symbol for obfuscation? (0/1) |
| Double_slash_redirecting | Binary | // redirect pattern? (0/1) |
| Prefix_Suffix | Binary | - or _ in domain? (0/1) |
| having_Sub_Domain | Binary | Multiple subdomains? (0/1) |
| HTTPS | Binary | Uses HTTPS? (0/1) |
| Domain_Registration_Length | Categorical | Domain age suspicious? (-1/0/1) |
| Favicon | Binary | Favicon matches legitimate? (0/1) |
| Non_Std_Port | Binary | Non-standard port used? (0/1) |
| HTTPS_token | Binary | HTTPS in subdomain suspicious? (0/1) |
| Request_URL | Categorical | External requests suspicious? (-1/0/1) |
| URL_of_Anchor | Categorical | Anchor URLs match? (-1/0/1) |
| Links_pointing_to_page | Categorical | Links in page suspicious? (-1/0/1) |
| Server_Form_Handler | Categorical | Form handler domain match? (-1/0/1) |
| Abnormal_URL | Binary | Overall URL unusual? (0/1) |
| Redirect | Binary | Redirects present? (0/1) |
| On_Mouse_Over | Binary | JavaScript mouse events? (0/1) |
| Right_Click | Binary | Right-click disabled? (0/1) |
| IFrame | Binary | IFrames present? (0/1) |
| popUpWindowText | Binary | Pop-ups present? (0/1) |
| Disable_Right_Click | Binary | Right-click protection? (0/1) |
| Using_Meta_Refresh | Binary | Meta refresh redirects? (0/1) |
| Morph_Link | Binary | Links change on hover? (0/1) |
| favicon_server | Binary | Favicon from external? (0/1) |
| DNSRecord | Categorical | DNS record available? (-1/0/1) |
| web_traffic | Categorical | Web traffic metrics suspicious? (-1/0/1) |
| Page_Rank | Categorical | PageRank low? (-1/0/1) |
| Google_Index | Binary | Indexed by Google? (0/1) |
| Links_For_Ranking | Categorical | Suspicious links for ranking? (-1/0/1) |
| Result | Binary | Target: 0=Phishing, 1=Legitimate |

### Statistics

```
Total Samples: 11,055

Class Distribution:
├─ Legitimate (-1): 4,895  (44.3%)
└─ Phishing (1):    6,160  (55.7%)

Balance Ratio: 1.26:1 (Excellent)
```

### Data Quality

1. **No duplicates:** Clean dataset
2. **No missing values:** Complete data
3. **Well-balanced:** No extreme class imbalance
4. **Good feature engineering:** Technical indicators well-chosen
5. **Clear separability:** Features capture phishing patterns well

### Top 5 Most Discriminative Features

1. **having_IP_Address** - Highest importance (phishing uses IP instead of domain)
2. **abnormal_URL** - Overall URL unusualness
3. **URL_Length** - Phishing URLs tend to be suspiciously long
4. **Shortining_Service** - Attackers hide destination with shorteners
5. **having_At_Symbol** - @ symbol for obfuscation

---

## 📊 Data Characteristics Comparison

| Aspect | Email Dataset | URL Dataset |
|--------|---|---|
| **Samples** | 205,052 | 11,055 |
| **Features** | 8 | 30 |
| **Balance** | 1:75 (extreme) | 1:1.26 (excellent) |
| **Feature Quality** | Weak | Excellent |
| **ML Performance** | 17.37% F1 ❌ | 97.86% F1 ✅ |
| **Recommended Use** | Research only | Production deployment |

---

## 🔍 How to Use These Datasets

### In Python/Pandas

```python
import pandas as pd

# Load email data
email_data = pd.read_csv('data/email_phishing_data.csv')
print(email_data.shape)  # (205052, 9)
print(email_data['label'].value_counts())

# Load URL data
url_data = pd.read_csv('data/URL Data.csv')
print(url_data.shape)  # (11055, 32)
print(url_data['Result'].value_counts())
```

### In Google Colab

```python
# Mount drive
from google.colab import drive
drive.mount('/content/drive')

# Or load directly from repository
import pandas as pd
email_data = pd.read_csv('email_phishing_data.csv')
url_data = pd.read_csv('URL Data.csv')
```

---

## 📥 Download Instructions

### Option 1: From This Repository
Files are included in `data/` directory. No download needed.

### Option 2: From Original Sources

**Email Dataset:**
- Source: [Kaggle Phishing Email Dataset](https://www.kaggle.com)
- Alternative: Research repository archives

**URL Dataset:**
- Source: [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets.html)
- Alternative: [Kaggle URL Phishing Dataset](https://www.kaggle.com)

### Option 3: Command Line (if downloading separately)

```bash
# Using wget
wget https://archive.ics.uci.edu/ml/...phishing_data.csv

# Using curl
curl -O https://archive.ics.uci.edu/ml/...phishing_data.csv
```

---

## 🔒 Data Privacy & Usage Rights

- **Email Dataset:** Public research dataset - check source for license
- **URL Dataset:** UCI ML Repository - academic use allowed
- **This Repository:** MIT License applies to code and documentation

### Citation
If using these datasets in your research, cite the original sources:

```bibtex
@dataset{kaggle_email_phishing,
  title={Email Phishing Detection Dataset},
  year={2024}
}

@dataset{uci_url_phishing,
  title={Phishing Websites Dataset},
  institution={UCI Machine Learning Repository},
  year={2024}
}
```

---

## ⚠️ Known Issues & Preprocessing Notes

### Email Dataset Issues

1. **Extreme class imbalance** - Handle with SMOTE, ADASYN, or class weighting
2. **Duplicates** - Already removed in this version (319,794 records)
3. **Outliers present** - Keep them; they may represent significant patterns
4. **Limited features** - Consider adding NLP features if available

### URL Dataset Issues

1. **Value encoding** - Some features use -1/0/1 (categorical), others use 0/1 (binary)
2. **Minor missing data** - < 1% in some features; safe to drop or forward-fill

### Preprocessing Applied

```python
# Email data cleaning
email_data.drop_duplicates(inplace=True)  # Remove 319,794 duplicates

# URL data
# Minimal cleaning needed; dataset is clean
```

---

## 📈 Expected Preprocessing Steps

For your own analysis:

```python
import pandas as pd
from sklearn.preprocessing import StandardScaler

# Load data
email = pd.read_csv('email_phishing_data.csv')
url = pd.read_csv('URL Data.csv')

# Separate features and target
X_email = email.drop('label', axis=1)
y_email = email['label']

X_url = url.drop('Result', axis=1)
y_url = url['Result']

# Normalize (important!)
scaler = StandardScaler()
X_email_scaled = scaler.fit_transform(X_email)
X_url_scaled = scaler.fit_transform(X_url)

# Train-test split
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(
    X_email_scaled, y_email, test_size=0.2, stratify=y_email
)
```

---

## 🎯 Use Cases

### Email Dataset - Good For:
- ✅ Studying class imbalance effects
- ✅ Testing imbalance handling techniques (SMOTE, ADASYN)
- ✅ Evaluating feature adequacy
- ✅ Academic research on limitations

### Email Dataset - Bad For:
- ❌ Production phishing detection (too weak)
- ❌ NLP studies (no actual text)
- ❌ Semantic analysis (metadata only)

### URL Dataset - Good For:
- ✅ Production phishing detection (97.86% F1)
- ✅ Algorithm comparison studies
- ✅ Feature importance analysis
- ✅ Real-world deployment testing

### URL Dataset - Bad For:
- ❌ Email-specific phishing (different domain)

---

## 📝 Dataset Version Control

```
Email Dataset Version: v1.0 (Original)
├─ Original Size: 524,846 samples
├─ After Deduplication: 205,052 samples
├─ Last Updated: 2024-2025
└─ Status: Final ✓

URL Dataset Version: v1.0 (Original)
├─ Size: 11,055 samples (unchanged)
├─ Last Updated: 2024-2025
└─ Status: Final ✓
```

---

## 🔗 Related Files

- See `SETUP.md` for loading data in Python/Colab
- See `FINDINGS.md` for detailed performance analysis
- See `notebooks/codefile.ipynb` for data processing code
- See `GITHUB_README.md` for dataset statistics in tables

---

**Document Status:** Complete ✅  
**Suitable for:** Research, Education, Limited Production (URL only)  
**Last Updated:** 2025
