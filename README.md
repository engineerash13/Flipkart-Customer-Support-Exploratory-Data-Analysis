# 🛒 Flipkart Customer Support — Exploratory Data Analysis

> **Analyzing 85,000+ customer support interactions to uncover satisfaction drivers, agent performance patterns, and operational bottlenecks**

---

## 📌 Project Overview

Customer support is the backbone of e-commerce trust. This project performs a comprehensive **Exploratory Data Analysis (EDA)** on Flipkart's customer support interaction data to understand what drives customer satisfaction, how different support channels and agent profiles perform, and what operational improvements can reduce churn and improve the overall customer experience.

---

## 🗂️ Dataset Description

| Attribute | Details |
|---|---|
| **Dataset** | `Customer_support_data.csv` |
| **Rows** | 85,907 |
| **Columns** | 20 |
| **Duplicates** | 0 |

### Key Columns

| Column | Description |
|---|---|
| `channel_name` | Support channel (Inbound, Outcall, etc.) |
| `category` | Broad issue type (Order Related, Returns, Cancellations, etc.) |
| `Sub-category` | Specific issue classification |
| `Agent_name` | Support agent who handled the interaction |
| `Supervisor` / `Manager` | Oversight hierarchy |
| `Tenure Bucket` | Agent experience level (OJT, >90 days, etc.) |
| `Agent Shift` | Morning / Evening shift |
| `CSAT Score` | Customer Satisfaction Score (1–5) |
| `Issue_reported at` | Timestamp of complaint |
| `issue_responded` | Timestamp of agent response |

---

## 🎯 Business Objective

Flipkart's support team handles millions of interactions. This EDA targets:

- Identifying **what drives CSAT scores** up or down
- Pinpointing **underperforming channels or categories**
- Understanding **agent-level performance** patterns
- Reducing **customer churn** caused by poor support experiences

---

## 🧹 Data Wrangling Highlights

### Missing Value Strategy

| Column | Missing % | Action Taken |
|---|---|---|
| `Customer Remarks` | 66.53% | Dropped |
| `Order Date & Time` | 79.96% | Dropped |
| `Customer City` | 80.12% | Dropped |
| `Product Category` | 79.98% | Dropped |
| `Item Price` | 79.97% | Dropped |
| `Connected Handling Time` | 99.72% | Dropped |
| `CSAT Score` | Small % | Imputed with mean |

> Columns with >70% missing data were removed to ensure analysis reliability. The fully-available **CSAT Score** column serves as the primary performance metric throughout.

---

## 📊 Key Visualizations & Insights

### ⭐ CSAT Score Distribution
- Customer satisfaction is **polarized** — high volumes of both 5 (delighted) and 1 (furious) ratings, with minimal neutral responses
- This bimodal pattern suggests customers either have **great or terrible** experiences — consistent mediocrity is rare
- **Actionable:** Investigate root causes of 1-star ratings, which directly threaten brand loyalty and repeat business

### 📡 Channel Performance
- A **single channel dominates 79.5%** of all interactions — a potential single point of failure
- Secondary channel handles 17.3%, remaining channels combined account for just 3.2%
- **Risk:** Over-dependence on one channel; invest in channel diversification and resilience

### 📦 Issue Category Analysis
- **Refunds and Cancellations** exhibit lower and more variable CSAT scores compared to general queries
- Order-related issues are the most frequent category of complaints
- **Actionable:** Prioritize automation and SLA improvements in refund and cancellation workflows

### 👤 Agent & Shift Analysis
- Agent experience level (Tenure Bucket) correlates with CSAT performance — **newer agents on OJT** tend to produce more variable scores
- Shift-based patterns reveal potential for **workload rebalancing** between Morning and Evening shifts

### 🔁 Issue Resolution Patterns
- Supervisor and manager oversight structures show where escalation chains are **creating delays**
- Response time analysis reveals bottlenecks between `Issue_reported at` and `issue_responded`

---

## 🛠️ Tech Stack

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
import plotly.express as px
import plotly.graph_objects as go
from plotly.subplots import make_subplots
import warnings
```

| Library | Purpose |
|---|---|
| Pandas & NumPy | Data manipulation & cleaning |
| Matplotlib & Seaborn | Static charts |
| Plotly | Interactive dashboards |

---

## 📁 Project Structure

```
Flipkart-Customer-Support-EDA/
├── EDA_On_Flipkart_Dataset_By_Ashwin_Suryawanshi.ipynb
├── Customer_support_data.csv
└── README.md
```

---

## 🔍 Analysis Workflow

```
Data Loading → Missing Value Handling → Feature Understanding
    → Univariate Analysis (CSAT, Channel)
    → Bivariate Analysis (Category vs CSAT, Agent vs CSAT)
    → Multivariate Analysis (Shift + Tenure + CSAT)
    → Business Recommendations
```

---

## 💡 Business Recommendations

- **Investigate 1-star CSAT patterns** — common triggers include delays, incorrect resolutions, and poor communication
- **Diversify support channels** — reduce dependency on the dominant single channel
- **Improve OJT agent training** — newer agents show higher score variability; targeted coaching can reduce this
- **Automate refund & cancellation workflows** — these categories consistently underperform on satisfaction
- **Balance agent shifts** — data suggests unequal workload distribution across shifts, impacting quality

---

## 👨‍💻 Author

**Ashwin Suryawanshi**
*EDA Capstone Project | Individual Contribution*

> 📌 Flipkart Customer Support — Exploratory Data Analysis on CSAT Scores, Agent Performance & Channel Insights

---

## 📜 License

This project is for educational and analytical purposes only.
