# Deloitte_hands_on_simulation
# Daikibo Industrial Operations & Pay Equity Analytics (Deloitte Simulation)

An end-to-end data analytics project evaluating IoT telemetry machine logs and corporate compensation metrics for a manufacturing client, completed as part of the Deloitte Virtual Experience via Forage.

## 🚀 Project Overview
This repository contains a two-pronged industrial analytical audit:
1. **IoT Telemetry Analytics:** Processed over 160,000 continuous machine pings using Python (Pandas) to flatten JSON structures, calculate production downtime, and isolate systemic machinery failures.
2. **Forensic Tech Pay Equity Evaluation:** Audited employee compensation variations across global factories to automatically classify wage disparity levels using Excel logic frameworks.

## 🛠️ Tech Stack & Skills Used
- **Languages/Tools:** Python, Excel, Tableau Public
- **Python Libraries:** Pandas, NumPy, Matplotlib, Seaborn, JSON Parser
- **Core Frameworks:** Feature Engineering, Statistical Data Cleaning, Data Architecture Normalization

## 📊 Analytical Insights

### 1. Production Downtime Investigation
- **Core Finding:** `daikibo-factory-meiyo` (Tokyo, Japan) logged the maximum operational downtime, totaling **480 minutes** of production loss over a one-month observation window.
- **Root Cause Isolation:** Upon applying automated grouping, the **LaserWelder** was isolated as the singular critical failure point, accounting for nearly 100% of the entire facility's operational friction.

### 2. Wage Gap Forensic Classification
Using absolute variance normalization, compensation patterns were algorithmically sorted into progressive risk tiers:
- **Fair:** Absolute score deviation $\le 10$
- **Unfair:** Absolute score deviation between $11$ and $20$
- **Highly Discriminative:** Absolute score deviation $> 20$

## 📁 Repository Structure
- `/Data`: Contains raw corporate telemetry streams (JSON) and financial tables (XLSX).
- `/notebooks`: Complete automated data processing pipeline (`analysis.ipynb`) and saved visualization artifacts.
