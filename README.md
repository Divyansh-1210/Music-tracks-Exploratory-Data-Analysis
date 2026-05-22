# 🎵 Spotify Music Tracks — Exploratory Data Analysis (EDA)

A data science project that performs **Exploratory Data Analysis** on the Spotify Most Streamed Songs 2023 dataset. This project uncovers patterns in music tracks including streaming trends, artist performance, playlist reach, and feature relationships.

---

## 👥 Team

> **Group 4** — EDA Project

---

## 📁 Project Structure

```
EDA Project/
│
├── data/
│   └── spotify-2023.csv          ← Dataset (Spotify Most Streamed Songs 2023)
│
├── notebook/
│   └── Group4_eda.ipynb          ← Main Jupyter Notebook with full EDA
│
├── .gitignore                    ← Git ignore rules
└── README.md                     ← Project documentation (this file)
```

---

## 📊 Dataset

| Property | Details |
|----------|---------|
| **File** | `spotify-2023.csv` |
| **Source** | Spotify Most Streamed Songs 2023 |
| **Key Columns** | `track_name`, `artist(s)_name`, `artist_count`, `released_year`, `released_month`, `released_day`, `in_spotify_playlists`, `in_spotify_charts`, `streams` |

---

## 🔍 Analysis Performed

- ✅ **Data Loading & Inspection** — Shape, columns, data types
- ✅ **Feature Selection** — Selecting relevant columns for analysis
- ✅ **Data Type Validation** — Identifying non-numeric columns
- ✅ **Statistical Analysis** — Mean and standard deviation of numeric features
- ✅ **Distribution Visualization** — Histograms using subplots (2×2 grid)
- ✅ **Scatter Plots** — Finding linear relationships between features and streams
- ✅ **Linearity Analysis** — Visualizing relationships of independent vs dependent variables

---

## 🛠️ Libraries Used

| Library | Purpose |
|---------|---------|
| `pandas` | Data loading and manipulation |
| `numpy` | Numerical computations |
| `matplotlib` | Data visualization |
| `seaborn` | Statistical plots |
| `os` | File path handling |

---

## 🚀 How to Run

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/EDA-Project.git
cd EDA-Project
```

### 2. Install Dependencies
```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### 3. Launch Jupyter Notebook
```bash
jupyter notebook notebook/Group4_eda.ipynb
```

---

## 📂 Loading the Dataset (Path Info)

The notebook uses a **relative path** to load the CSV, so it works on **any machine** after cloning:

```python
import pandas as pd
import os

notebook_dir = os.path.dirname(os.path.abspath("__file__"))
csv_path = os.path.join(notebook_dir, "..", "data", "spotify-2023.csv")
csv_path = os.path.normpath(csv_path)

df = pd.read_csv(csv_path)
```

---

## 📌 Requirements

```
pandas
numpy
matplotlib
seaborn
jupyter
```

Install all at once:
```bash
pip install pandas numpy matplotlib seaborn jupyter
```

---

## 📜 License

This project is for **educational purposes** only.
