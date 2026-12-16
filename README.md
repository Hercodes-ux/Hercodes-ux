<div align="center">

# Sai Venkata Harshini Rayavarapu

### Ex-Accenture · Data Analyst · Data Science · Machine Learning · AI & LLM

*Banking data pipelines by day job. Retrieval, agents, and causal inference by build.*

[![Portfolio](https://img.shields.io/badge/Portfolio-hercodes--ux.github.io-7C3AED?style=for-the-badge)](https://hercodes-ux.github.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sai-venkata-harshini-rayavarapu/)
[![Email](https://img.shields.io/badge/Email-rayavarapu.harshini%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:rayavarapu.harshini@gmail.com)

</div>

```python
harshini = {
    "background": "Ex-Accenture — banking data pipelines, Mainframe SQL, ETL & reconciliation (14 months)",
    "education": "MS Computer Science, Cleveland State University '26",
    "focus": ["data analytics", "machine learning systems", "LLM agents", "causal inference"],
    "builds": ["Starbit Engine", "NeuralStream", "Causal Analytics"],
    "principle": "Show the real output — including where the model fails.",
}
```

## ⚡ Proof, not adjectives

<div align="center">

![NeuralStream p95](https://img.shields.io/badge/NeuralStream_p95-0.11_ms_CPU-0F766E?style=flat-square)
![Causal estimate](https://img.shields.io/badge/Causal_ATT-1.91_vs_truth_2.00-7C3AED?style=flat-square)
![Naive bias](https://img.shields.io/badge/Naive_estimate-15.44_(biased)-B45309?style=flat-square)
![Superstore](https://img.shields.io/badge/Superstore-$9M_sales_·_93.86%25_on--time-2563EB?style=flat-square)
![Accenture](https://img.shields.io/badge/Accenture-14_months_banking_pipelines-111827?style=flat-square)

</div>

## 🧠 How Starbit thinks

```mermaid
flowchart LR
    Q[Question in English] --> P[Planner agent]
    P --> S[SQL writer]
    S --> C{Critic checks<br/>the SQL}
    C -- revise, bounded retries --> S
    C -- approved --> D[(DuckDB)]
    D --> A[Answer + the query<br/>that produced it]
```

## 🚀 Featured builds

| Project | What it does | Proof |
|---|---|---|
| **[Starbit Engine](https://github.com/Hercodes-ux/starbit-engine)** · LangGraph · DuckDB · Python | Multi-agent natural-language-to-SQL: a planner, a SQL writer, and a critic that sends bad queries back for bounded retries before anything runs. | 5 real traces published, including one self-correction. [Live demo](https://hercodes-ux.github.io/starbit-demo.html) |
| **[NeuralStream](https://github.com/Hercodes-ux/Two-Tower-Neural-Retrieval-and-Ranking-System)** · PyTorch · FAISS · FastAPI | Two-tower retrieval and ranking, served as a FastAPI microservice. Exact FAISS flat inner-product search, verified score-for-score against PyTorch ground truth. | p95 0.11 ms on CPU over 1,447 items. Honest v1: trained on positives only, so the demo shows the collapse and the diagnosis. [Live demo](https://hercodes-ux.github.io/neuralstream-demo.html) |
| **[Causal Analytics](https://github.com/Hercodes-ux/Causal-Inference-Incremental-Lift-Analysis)** · scikit-learn · SciPy · Pandas | Propensity-score matching framework for incremental lift — built solo to answer "did it actually work?" instead of "did the number go up?" | Naive estimate 15.44 vs causal ATT 1.91 vs known truth 2.00 (simulated data, stated on the page). [Live demo](https://hercodes-ux.github.io/causal-demo.html) |
| **[Financial Customer EDA](https://github.com/Hercodes-ux/Financial-Customer-EDA)** · Python · Pandas · Seaborn | Exploratory analysis of financial customer data — the analytics side of the same banking world I worked in at Accenture. | Segmentation and behaviour patterns, chart-first, no black boxes. |

## 🛠️ Toolbelt

**Languages & data:** Python · SQL · Pandas · NumPy · DuckDB · Excel
**ML & AI:** PyTorch · scikit-learn · LangGraph · FAISS · FastAPI
**Analytics & BI:** Power BI · DAX · Power Query · Plotly · Seaborn · Matplotlib
**Workflow:** Git · pytest · CI/CD · Jira

## 📂 Earlier work

<details>
<summary>More projects — dashboards, utilities, coursework builds</summary>

- **[Analytics Engineering Utilities](https://github.com/Hercodes-ux/Analytics-Engineering-Utilities)** — Python utilities for analytics engineering workflows, with CI/CD.
- **[Superstore Delivery Dashboard](https://github.com/Hercodes-ux/superstore-delivery-dashboard)** — Power BI dashboard: $9M sales, ~6K orders, 93.86% on-time delivery.
- **[Inventory Demand Forecast](https://github.com/Hercodes-ux/inventory-demand-forecast)** — moving average + exponential smoothing over 20 SKUs × 3 warehouses (simulated data, labelled); median MAPE 22.16%.
- **[NLP Misinformation Detection](https://github.com/Hercodes-ux/NLP-Misinformation-Detection-System)** — TF-IDF + logistic regression with GridSearchCV over 44k+ texts.
- **[Deep Learning / Computer Vision Lab](https://github.com/Hercodes-ux/Deep-Learning-Computer-Vision-Lab)** — hands-on deep learning builds, including a CIFAR-10 calibration study.

</details>

---

<div align="center">

*I build the system, run it, and publish what it actually did — failures included.*

</div>
