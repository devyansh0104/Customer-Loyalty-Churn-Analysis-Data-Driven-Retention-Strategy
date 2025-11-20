# 💡 Customer Loyalty Churn Analysis: Data-Driven Retention Strategy

This repository contains the analysis and actionable strategy generated from customer feedback data for a high-volume loyalty program. The core objective is to move beyond generalized sentiment by using **Topic Modeling (LDA)** to isolate specific customer segments at high risk of churn (the "Friction Cluster") and provide targeted, data-driven action lists for Marketing, Tech, and Customer Support teams.

The analysis workflow goes from raw text to quantified financial risk and a prioritized, tiered retention strategy.

---

## 🛠️ Key Technologies & Libraries

* **Python 3.x**
* **pandas:** Data loading and manipulation.
* **gensim (LDA):** Latent Dirichlet Allocation for Topic Modeling.
* **pyLDAvis:** Interactive visualization of topic separation and keyword relevance.
* **nltk:** Natural Language Toolkit for efficient text preprocessing.

---

## 🚀 Analysis Workflow Overview

The Jupyter Notebook (`mid_sem - Q1.ipynb`) executes the following steps:

### Phase I: Uncovering the Problems (LDA)

1.  **Data Preprocessing:** Tokenize, lowercase, remove accents, and filter standard/custom stop words (`loyalty`, `program`, `customer`, `experience`).
2.  **Model Training:** A 4-topic LDA model is trained on the corpus.
3.  **Topic Identification:** The model successfully isolates a primary pain point:
    * **Topic 4 (The Friction Cluster):** Keywords like `sometimes`, `limited`, `slow`, `options`, `terms`, and `could`.

### Phase II: Quantifying Risk and Segmenting Churn

1.  **Dominant Topic Assignment:** Each customer comment is assigned its most probable topic.
2.  **Problem Customer Isolation:** The analysis filters for customers assigned to Topic 4 (`target_audience_for_retention.csv`).
    * The largest volume of dissatisfaction comes from the **Silver** and **Gold** tiers, particularly in **Delhi** and **Bangalore**.
3.  **Critical Risk Identification:** Keywords are used to identify customers who mention **both** App Issues (`slow`, `crash`) **AND** Policy Confusion (`term`, `expiry`, `confusing`).
    * **Result:** **267 customers** fall into this "Double Whammy" critical risk group, indicating operational failure at two contact points.

### Phase III: Actionable Strategy and Financial Impact

1.  **Financial Impact Modeling:** By mapping estimated Annual Spend to Membership Tiers, the total potential revenue loss from the 267 critical customers is calculated: **₹19,450,000**.
2.  **ROI Calculation:** A proposed 500-point apology bonus (costing $\approx$ ₹133,500 total) yields an outstanding ROI: **₹145.69 of revenue protected for every ₹1 spent**.
3.  **Operational Heatmap:** A root-cause analysis of the comments reveals that **Speed/Loading** issues are the most frequently mentioned technical complaint, followed by **Checkout/Payment**.
4.  **Final Strategy Generation:** A comprehensive strategy report is generated, segmented by:
    * **Strategy A (White Glove):** High-touch personal outreach for Diamond/Platinum VIPs.
    * **Strategy B (Simplification):** Mass communication and policy tweaks for Silver/Gold tiers.
    * **Operational Fixes:** Priority fixes for the IT team to address root causes.

---

## 📂 Repository Outputs (Generated Files)

The notebook generates the following critical files for deployment:

| Filename | Description | Target Team |
| :--- | :--- | :--- |
| `CRITICAL_RISK_Double_Whammy_Customers.csv` | **HIGH PRIORITY.** List of 267 customers reporting **both** Tech and Policy issues. | Management, CX Lead |
| `FINAL_CRM_RETENTION_BATCH.csv` | **Final Upload File.** Contains customer IDs, tier, risk value, and the instruction to send the 500-point retention email. | CRM, Marketing |
| `Action_List_Tech_App_Performance.csv` | List of customers reporting lag/crash/app issues. | Tech/Product Team |
| `Action_List_Support_Policy_Clarification.csv` | List of customers confused by terms/expiry/rules. | Customer Support |
| `loyalty_topic_map.html` | Interactive visualization of the LDA results. | Analyst |

---

## 🏃 Getting Started

### Prerequisites

You must have Python 3 installed. Run the following command to install the required dependencies:

```bash
pip install pandas gensim pyLDAvis nltk
