 # Ethiopia Financial Inclusion Forecasting (2025-2030)

## 📌 Project Overview
This project aims to analyze and forecast financial inclusion trends in Ethiopia. Using a unified dataset (2011-2024), we identify growth drivers and provide data-driven projections to help reach the target of 70% financial inclusion by 2030.

## 🚀 Interim Status (Feb 1, 2026)
Successfully completed **Task 1** and **Task 2** initialization.

### Key Achievements:
- **Unified Data Pipeline**: Established a robust loading script to process the unified schema (Findex + GSMA data).
- **Schema Verification**: Confirmed record types including `observations`, `events`, and `targets`.
- **Exploratory Data Analysis (EDA)**: Visualized the historic trajectory of account ownership in Ethiopia.

### 📊 Key Insight: The "3% Mystery"
Our analysis confirms that while mobile money has expanded rapidly, overall account ownership grew by only **3 percentage points** (from 46% to 49%) between 2021 and 2024. This plateau suggests that current expansion strategies are reaching a saturation point among existing digital users, requiring new intervention strategies.

## 📂 Project Structure
```text
ethiopia-fi-forecast/
├── .venv/               # Virtual environment
├── data/
│   └── raw/
│       └── data/        # Source Excel files
├── notebooks/
│   └── task1_check.ipynb # Main EDA and Data Loading notebook
├── data_enrichment_log.md # Documentation of added indicators
├── requirements.txt     # Python dependencies
└── README.md            # Project documentation

# Ethiopia Financial Inclusion: 2030 Strategic AI Forecast

## 📌 Project Overview
This project analyzes the historical trajectory of financial inclusion in Ethiopia and uses AI-driven forecasting to predict whether the nation will meet its **70% inclusion target by 2030**. This study highlights the 2021 "Digital Pivot" caused by the launch of Telebirr and policy liberalization.

## 🚀 Key Findings
- **Historical Growth:** Financial inclusion has grown significantly from its 2011 baseline.
- **The 2021 Pivot:** The launch of Telebirr and entry of M-Pesa acted as a "Big Bang" moment, accelerating digital account ownership.
- **AI Forecast:** Using Meta's **Prophet** model with logistic growth constraints, Ethiopia is projected to reach **[INSERT YOUR % FROM CELL 4]** by 2030.
- **Verdict:** [Target Achieved / Policy Acceleration Needed]

## 🛠️ Project Structure
- `data/raw/`: Original Excel datasets.
- `data/processed/`: Standardized CSV files used for modeling.
- `notebooks/`: Final analysis and visualization cells.
- `requirements.txt`: Necessary Python libraries.

## 💻 Installation & Usage
1. Clone this repository.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
