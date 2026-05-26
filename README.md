# Flipkart Customer Support EDA — CSAT & Agent Performance Analysis

An Exploratory Data Analysis of Flipkart's customer support operations using 85,907 support interaction records. The project analyzes customer satisfaction scores (CSAT), agent performance across tenure and shift, issue category distribution, and channel effectiveness — delivering insights to improve service quality and reduce customer churn.

**Author:** Ashwin Suryawanshi | **Type:** Individual Project

---

## Files in This Repository

| File | Description |
|------|-------------|
| `EDA_On_Flipkart_Dataset_By_Ashwin_Suryawanshi.ipynb` | Full EDA notebook — 3-step data wrangling, 20+ Plotly charts across UBM framework |

---

## Tools & Technologies

- **Python** — Pandas, NumPy
- **Visualization** — Plotly Express, Plotly Graph Objects, Matplotlib, Seaborn
- **Jupyter Notebook** — Google Colab

---

## Dataset

**Source:** `Customer_support_data.csv`
**Size:** 85,907 rows × 20 columns | 0 duplicate rows

| Column | Description |
|--------|-------------|
| `Unique id` | Unique identifier for each support interaction |
| `channel_name` | Communication channel (Inbound, Outcall, etc.) |
| `category` | Broad issue classification (Returns, Order Related, Refunds, etc.) |
| `Sub-category` | Specific issue sub-type |
| `Customer Remarks` | Customer feedback text — 66.53% missing |
| `Order_id` | Order linked to the support request — 21.22% missing |
| `order_date_time` | Order placement timestamp — 79.96% missing |
| `Issue_reported at` | Timestamp of complaint raised |
| `issue_responded` | Timestamp of agent response |
| `Survey_response_Date` | Date of CSAT survey completion |
| `Customer_City` | Customer location — 80.12% missing |
| `Product_category` | Product category linked to issue — 79.98% missing |
| `Item_price` | Price of item in the support request — 79.97% missing |
| `connected_handling_time` | Time taken to handle issue — 99.72% missing |
| `Agent_name` | Agent who handled the request |
| `Supervisor` | Supervising agent's name |
| `Manager` | Manager overseeing the support team |
| `Tenure Bucket` | Agent experience level (On Job Training, 31–60 days, 61–90 days, >90 days) |
| `Agent Shift` | Shift worked (Morning, Evening, Night, etc.) |
| `CSAT Score` | Customer satisfaction score (1–5) — fully available |

---

## Data Wrangling

| Step | Action |
|------|--------|
| 1 | Dropped 6 columns with >70% missing values: Customer Remarks, order_date_time, Customer_City, Product_category, Item_price, connected_handling_time |
| 2 | Filled remaining missing string values with 'Unknown'; filled numerical missing values with column mean |
| 3 | Converted `CSAT Score` to numeric type; imputed remaining NaN values with mean |

---

## Charts (20+ — UBM Framework)

### Univariate Analysis
| Chart | Type | Key Insight |
|-------|------|-------------|
| Distribution of CSAT Scores | Histogram | Highly polarised — majority scores are 5 (very satisfied) or 1 (very dissatisfied); scores 2–4 are rare |
| Count of Issues by Category | Bar Chart | Returns and Order-Related issues dominate — highest complaint volume |
| Agent Shift Distribution | Bar Chart | Morning shift handles the largest volume of support interactions |
| Tenure Bucket Distribution | Bar Chart | Most agents are in the >90 days or On-Job Training buckets |

### Bivariate Analysis
| Chart | Type | Key Insight |
|-------|------|-------------|
| CSAT Score Distribution by Channel | Pie Chart | Single channel dominates 79.5% of CSAT interactions; one channel contributes only 3.2% |
| CSAT Scores by Issue Category | Box Plot | Returns, Cancellations, and Refunds show widest spread; Offers & Cashback most consistent |
| CSAT Score vs Agent Tenure | Violin Plot (by shift) | On-Job Training agents show inconsistent scores; agents >60 days concentrate around 4–5 |
| Issue Count by Sub-category | Bar Chart | Identifies specific sub-issues driving the most complaints within top categories |
| Agent Performance by CSAT | Bar Chart | Top-performing agents consistently score higher; significant variance in lower-performing agents |
| Issues Reported by Hour | Line Chart | Reveals peak complaint hours for staffing optimization |

### Multivariate Analysis
| Chart | Type | Key Insight |
|-------|------|-------------|
| CSAT Score vs Tenure vs Shift | Violin Plot (multi) | Shift timing does not significantly impact CSAT; tenure is the dominant factor |
| Category vs Channel Heatmap | Heatmap | Certain channels handle specific issue categories disproportionately |
| Manager vs Team CSAT Average | Grouped Bar | Team-level performance variation reveals management effectiveness differences |

---

## Key Insights

- **CSAT scores are polarised** — customers give 5 or 1, rarely in between; no neutral experiences
- **Returns and Order-Related issues** are the #1 pain point — together they represent the majority of complaints
- **On-Job Training agents** (new joiners) show the most inconsistent CSAT scores — training gap is clear
- **Agent experience stabilises after 60 days** — scores concentrate around 4–5 after 60+ day tenure
- **Agent shift has no significant impact** on CSAT — time of day is not a service quality driver
- **One channel dominates 79.5%** of support interactions — over-concentration creates a single point of failure
- **Refund and cancellation categories** produce the most low-score outliers — process improvement needed

---

## Business Recommendations

1. **Improve onboarding training** — On-Job Training agents have inconsistent CSAT; structured 30-day coaching reduces early-stage poor ratings
2. **Fix returns and cancellations process** — top 2 complaint categories; reducing friction here would most directly improve overall CSAT
3. **Diversify support channels** — 79.5% reliance on one channel is a risk; develop multi-channel support capacity
4. **Deploy experienced agents for high-value categories** — Route refund and cancellation cases to >60-day tenure agents
5. **Track agent-level CSAT scores** — significant agent variance suggests individual coaching opportunities

---

## Topics

`eda` `python` `plotly` `customer-support` `csat` `data-analysis` `pandas` `flipkart` `agent-performance` `e-commerce`
