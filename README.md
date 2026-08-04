# 📊 Mobile Money (MoMo) Analytics & Product Strategy

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458.svg)](https://pandas.pydata.org/)
[![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-3776AB.svg)](https://seaborn.pydata.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626.svg)](https://jupyter.org/)

An end-to-end data analytics and product strategy audit evaluating Mobile Money (MoMo) transaction logs ($N = 60,000$ cleaned records) and user profiles ($N = 4,000$ users). This repository cleanses dirty logs, evaluates volume skewness, diagnoses application release bottlenecks, and delivers data-backed recommendations for executive leadership.

---

## 📌 Table of Contents
- [Project Overview](#-project-overview)
- [Executive Summary](#-executive-summary)
- [Core Task Analyses & Business Findings](#-core-task-analyses--business-findings)
  - [1. Data Integrity & Duplicate Resolution](#1-data-integrity--duplicate-resolution)
  - [2. Imputation Strategy for Missing Durations](#2-imputation-strategy-for-missing-durations)
  - [3. Statistical Skewness Analysis (Mean vs. Median)](#3-statistical-skewness-analysis-mean-vs-median)
  - [4. Product Failure Drivers & Leadership Action Plan](#4-product-failure-drivers--leadership-action-plan)
- [Deep-Dive Exploratory Insights](#-deep-dive-exploratory-insights)
  - [Demographic Revenue Asymmetry](#demographic-revenue-asymmetry)
  - [Channel Adoption Bottlenecks](#channel-adoption-bottlenecks)
- [Dataset Architecture & Data Dictionary](#-dataset-architecture--data-dictionary)
- [Repository Structure](#-repository-structure)
- [Setup & Execution Guide](#-setup--execution-guide)

---

## 🔎 Project Overview

Mobile Money platforms are the financial backbone of emerging African urban markets. However, platform growth is often hampered by system timeouts, inefficient USSD menu routing, release regression in mobile apps, and under-monetized transaction segments.

This project merges transactional events across 7 major African cities (**Lagos, Nairobi, Accra, Kampala, Abuja, Mombasa, Kumasi**) with demographic profiles to isolate operational friction, recover lost transaction fee revenue, and inform product roadmap decisions.

---

## ⚡ Executive Summary

| Analytical Domain | Key Observation | Business Impact & Action |
| :--- | :--- | :--- |
| **Data Hygiene** | Removed 60 duplicate records; imputed 421 missing `session_seconds` entries. | Preserved revenue accounting accuracy and eliminated duration metric skew. |
| **Volume Skewness** | **Savings** transactions exhibit the largest mean-median gap (**8,003.26**). | High-value whale transfers skew mean deposit sizes far above typical micro-savings medians. |
| **App Performance** | **App Version A** suffers from severe failure rate spikes across USSD & App routes. | Immediate sunset of Version A; mandatory rollout of patch Version B. |
| **Channel Efficiency** | Over **6,900 transactions** by smartphone owners still occur via USSD. | High USSD session latency (90–120s) increases network costs and failure risks. |

---

## 🎯 Core Task Analyses & Business Findings

### 1. Data Integrity & Duplicate Resolution
* **Finding:** Scanning `momo_transactions` revealed **60 exact duplicate rows** corresponding to duplicated `txn_id` records.
* **Resolution:** All 60 redundant entries were dropped during preliminary data cleaning, reducing the dataset from 60,060 to **60,000 clean transaction records**.

### 2. Imputation Strategy for Missing Durations
* **Finding:** **421 transactions** lacked recorded `session_seconds` values.
* **Methodology & Justification:** Missing durations were imputed with `0` under the domain assumption that unlogged durations represent instant automated pings, backend automated retries, or unrecorded USSD handshakes. Imputing with `0` explicitly flags unlogged interactions without artificially inflating active session duration metrics.

### 3. Statistical Skewness Analysis (Mean vs. Median)
To pinpoint transaction types with extreme distribution skewness, absolute gaps ($\vert{} \text{Mean} - \text{Median} \vert{}$) were evaluated across all payment types:

$$\text{Disparity} = \vert{} \text{Mean Amount} - \text{Median Amount} \vert{}$$

| Transaction Type | Mean Amount ($) | Median Amount ($) | Absolute Disparity ($) | Skew Direction |
| :--- | :---: | :---: | :---: | :--- |
| **Savings** | **15,331.22** | **7,327.96** | **8,003.26** | Extreme Right-Skew |
| **Merchant Pay** | 6,241.51 | 2,941.34 | 3,300.17 | Moderate Right-Skew |
| **Send Money** | 8,927.03 | 4,190.53 | 4,736.50 | Moderate Right-Skew |

> **Real-World Business Context:**
> **Savings** transactions demonstrate the highest disparity. While everyday retail customers save modest amounts (~$7,328 median), a small cohort of commercial or high-net-worth clients make large lump-sum deposits (reaching up to ~$2.08M max), pulling the mean arithmetic average dramatically upward.

### 4. Product Failure Drivers & Leadership Action Plan
* **Diagnostic Finding:** Transaction failures (overall ~3.86%) correlate strongly with prolonged session durations (>90 seconds) and specific release versions. **App Version A** users experience significantly higher failure rates across both USSD and App channels compared to **App Version B**.
* **Airtime Friction:** Airtime purchases represent the largest total failure volume (**805 failed transactions** out of 18,713 total airtime attempts).

```text
[Failure Rates by Release & Channel]
  App Version A  ██████████████████ (Elevated Failure Rate across USSD/App)
  App Version B  ██████ (Optimized Routing & Reduced Failure Rate)
