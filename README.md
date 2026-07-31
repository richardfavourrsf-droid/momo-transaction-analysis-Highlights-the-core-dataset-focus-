# Mobile Money (MoMo) Analytics & Strategy Project

An end-to-end data analysis project examining Mobile Money transaction dynamics, user behavior across income demographics, channel usage (USSD vs. App), and failure rate drivers to optimize revenue and platform performance.

---

## 📌 Project Overview
Mobile Money platforms serve diverse demographic segments across major African urban centers. This project cleanses, merges, and analyzes **60,000 transaction records** across **4,000 distinct users** to uncover operational bottlenecks, revenue concentration risks, and product adoption gaps.

### Key Objectives
* **Data Hygiene & Cleaning:** Handle missing session durations, resolve duplicate transaction records, and account for outlier transactions.
* **Demographic Analysis:** Evaluate transaction behavior and revenue contributions across low, mid, and high-income bands.
* **Channel Performance:** Compare Mobile App vs. USSD usage, focusing on smartphone owners still relying on USSD.
* **Failure Analysis:** Identify correlations between session durations, app versions, transaction types, and failure rates.

---

## 📊 Key Findings

### 1. Channel Adoption Bottleneck
* **USSD Overhead:** Over **6,900 transactions** by smartphone owners are still executed via USSD instead of the Mobile App across high, mid, and low-income tiers.
* **Session Latency:** USSD sessions take significantly longer (~90–120 seconds) compared to app sessions, leading to higher timeout risks and increased third-party telecom costs.

### 2. Revenue Disparity & Concentration Risk
* **Revenue Drivers:** High-income users generate **~60% of total fee revenue** ($1.69M of total $3.28M fees) despite representing a lower overall transaction count.
* **Under-Monetization:** Low-income users account for high transaction volume (20,922 transactions) but generate only $467k in revenue due to fixed minimum fee structures on small transfers and airtime purchases.

### 3. Failure Rate Drivers
* **Timeout Correlation:** Transaction failures overall hover around **3.8%–4.3%**, with a strong correlation between failed transactions and prolonged session durations (>90 seconds).
* **High-Volume Failure Types:** Airtime purchases (18,713 transactions) experience the highest absolute volume of failures (805 failed txns).

---

## 🛠️ Data Architecture & Pipeline

### Datasets Used
* **`momo_transactions`**: Contains 60,000 transaction events detailing `txn_id`, `user_id`, `txn_type`, `channel`, `amount`, `fee`, `session_seconds`, and `failed` status.
* **`momo_users`**: User profile metadata covering `age`, `income_band`, `city`, `account_age_days`, `has_smartphone`, and `app_version`.

### Tech Stack
* **Language:** Python 3.x
* **Data Processing:** Pandas, NumPy
* **Data Visualization:** Matplotlib, Seaborn
* **Environment:** Jupyter Notebook / Anaconda

---

## 🚀 Recommendations for Leadership

1. **Drive App Migration for Smartphone Owners**
   * Introduce targeted fee waivers or cashback incentives for app-based transfers and airtime recharges.
   * Simplify the mobile app UI for primary use cases (`airtime` and `send_money`).

2. **Optimize USSD Menu Tree**
   * Flatten deep menu structures for frequent actions to reduce average session time below 60 seconds and minimize network timeouts.

3. **Restructure Monetization Strategy**
   * Implement tiered micro-pricing on frequent low-value transactions to better monetize high-volume segments without driving churn.

---

## 📁 Repository Structure
```text
├── MOMO_Analysis.ipynb                  # Main Jupyter Notebook with full analysis & charts
├── B3plf5CRTW3meZv8ArGw_momo_transactions.xlsx # Transactions raw dataset
├── UYjtDqhhTVGsL3smyaRy_momo_users.xlsx        # User profile raw dataset
├── .gitignore                           # Git ignore file for Jupyter checkpoints
└── README.md                            # Project documentation
