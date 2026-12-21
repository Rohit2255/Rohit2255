<div align="center">

<img src="./atlas-ai-engineer.svg" width="100%" alt="Atlas of an AI Engineer — an animated map of Rohit Yadav's journey from data science to RAG systems and AI applications"/>

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Crimson+Text&size=19&duration=3200&pause=1000&color=8B6520&center=true&vCenter=true&width=720&height=45&lines=AI+Engineer+%C2%B7+RAG+systems+%C2%B7+LLM+applications;Hybrid+search+%C2%B7+reranking+%C2%B7+evals+that+actually+measure;Data+Scientist+turned+AI+Engineer+%C2%B7+Mumbai%2C+Bharata;Climbed+Tungnath+%C2%B7+Kedarkantha+%C2%B7+the+Sahyadri)](https://git.io/typing-svg)

[![RepoLens Live Demo](https://img.shields.io/badge/%F0%9F%94%AD_RepoLens-Live_Demo-8B6520?style=for-the-badge)](https://repolens--ai.streamlit.app/)

</div>

---

## 📜 The Explorer's Codex

```
  Cartographer   →  Rohit Yadav
  Port of origin →  Mumbai, Maharashtra, Bharata 🇮🇳
  Craft          →  AI Engineering · RAG & LLM apps · Data Science
  Strong ground  →  Python · retrieval pipelines · evaluation · Streamlit
  Background     →  Test automation & API testing → data science → AI engineering
  Fuel           →  chai · 90s Bollywood · ghazals ☕🎧
  Summits        →  Tungnath · Kedarkantha · Sahyadri 🏔️
  Next expedition→  Agents · fine-tuning · MLOps
```

> *Every expedition below is a personal or portfolio build. I label what is finished, what is live, and what is still on the workbench.*

---

## 🔭 Flagship Expedition — RepoLens

**Chat with any GitHub codebase.** Paste a repo, ask questions in plain English, get answers grounded in the actual code.
**[Try the live demo →](https://repolens--ai.streamlit.app/)**

```mermaid
flowchart LR
  A[GitHub repo] --> B[tree-sitter<br/>function and class chunks]
  B --> C[(ChromaDB<br/>vector search)]
  B --> D[BM25<br/>keyword search]
  C --> E{RRF fusion}
  D --> E
  E --> F[Cross-encoder rerank<br/>top 20 to 8]
  F --> G[Groq LLM]
  G --> H[Grounded answer]
```

I did not just build it, I measured it. A hand-built **20-question benchmark on `psf/requests`** compares each retrieval upgrade:

| Retrieval strategy | Hit@8 | MRR |
|---|---|---|
| Baseline RAG | 85% | 0.61 |
| + AST chunking (tree-sitter) | 95% | 0.68 |
| + Hybrid BM25 + vector (RRF) | 90% | 0.62 |
| + Cross-encoder reranker | **95%** | **0.76** |

**What the numbers taught me:** chunking by whole functions fixed the biggest failure, and the reranker pushed the right answer to the top of the list (MRR 0.62 → 0.76). The eval set is small, so I treat the results as directional, not as a leaderboard.

**Stack:** Python 3.12 · tree-sitter · ChromaDB · BM25 · fastembed cross-encoder · Groq · Streamlit · Docker · Streamlit Community Cloud

---

## 🗺️ Click a Territory to Explore It

<details>
<summary><b>🔴 The RAG Citadel</b> — <i>LangChain · FAISS · ChromaDB · Groq</i></summary>

<br>

| Expedition | What it does |
|---|---|
| **RepoLens** | Chat with a codebase: AST chunking, hybrid search, reranking, evaluated, [live](https://repolens--ai.streamlit.app/) |
| **QuickCart AI Support Chatbot** | Policy-grounded support bot: LangChain, FAISS, MiniLM embeddings, Llama 3.3 70B via Groq, Streamlit |
| **Financial Document Q&A** | Retrieval-augmented question answering over financial documents |

</details>

<details>
<summary><b>🟡 The AI Application Harbour</b> — <i>where I am building now</i></summary>

<br>

| Expedition | Status | What it does |
|---|---|---|
| **Pattern Radar** | 🔄 building | Live chart pattern and breakout detection, auto-marked Plotly charts, Telegram alerts |
| **IndiaViz** | 🔄 building | A Finviz-style heatmap and screener for NSE/BSE, powered by the Groww API |
| **JobPilot AI** | 🔄 building | Parses a resume, matches live jobs with a score, tailors the resume per job description |
| **openGRC** | 🧪 workbench | AI-assisted internal audit app: Django, HTMX, pgvector, Groq |

</details>

<details>
<summary><b>🔴 The NLP Archipelago</b> — <i>spaCy · Word2Vec · LDA</i></summary>

<br>

**[Amazon Review Analysis](https://github.com/Rohit2255/Amazon-Review-Analysis)**, a full pipeline on 50,000 real reviews:

| Stage | Result |
|---|---|
| Text cleaning | 49.1% vocabulary noise removed |
| TF-IDF + Logistic Regression | 89% accuracy, positive F1 0.93, negative F1 0.71 |
| LDA topic modelling | 8 named themes, lowest-rated: Packaging and Delivery (3.31★) |
| Word2Vec | `dog + food − treat` → purina, orijen, iams, canidae |
| spaCy NER | Brands extracted from raw review text |

</details>

<details>
<summary><b>🔴 The Kingdom of Classical ML</b> — <i>fraud · credit · churn</i></summary>

<br>

| Expedition | What it does |
|---|---|
| [Credit Card Fraud Detection](https://github.com/Rohit2255/Credit_Card_Fraud_Detection) | Imbalanced classification, Logistic Regression + SMOTE |
| [Customer Churn Prediction](https://github.com/Rohit2255/Customer_Churn_Prediction) | Logistic Regression and Random Forest, SMOTE, feature importance |
| [Credit Risk Scoring System](https://github.com/Rohit2255/credit_risk_scoring_system) | German Credit dataset, creditworthiness classification |
| [Stock Price Trend Classifier](https://github.com/Rohit2255/stock_price_trend_classifier) | SMA, EMA, RSI, MACD features |
| [Customer Segmentation](https://github.com/Rohit2255/Customer_segmentation_using_k-means_clustering-) | K-Means clustering |

</details>

<details>
<summary><b>🔴 The Finance Frontier</b> — <i>ESG · NPA · BNPL</i></summary>

<br>

| Expedition | What it does |
|---|---|
| [BNPL Risk Model](https://github.com/Rohit2255/Buy-Now-Pay-Later-BNPL-Risk-Model) | Borrower default prediction |
| [NPA Risk Analysis](https://github.com/Rohit2255/NPA-Risk-Analysis-for-Bank-Loan-Portfolio) | Non-performing asset risk in a loan portfolio |
| [ESG Score Predictor](https://github.com/Rohit2255/ESG-Score-Predictor-for-Companies) | Company sustainability scoring |
| [Stock Market Sentiment Analyzer](https://github.com/Rohit2255/Stock-Market-Sentiment-Analyze) | XGBoost + NLP on financial headlines |
| [Insurance Claim Approval](https://github.com/Rohit2255/Insurance-Claim-Approval-Prediction) | Streamlit-deployed claim prediction |

</details>

<details>
<summary><b>🟢 The Deep Learning Foothills</b> — <i>climbing</i></summary>

<br>

```
  PyTorch fundamentals        [ in progress 🔄 ]
  TensorFlow neural networks  [ in progress 🔄 ]
```

</details>

<details>
<summary><b>⬛ Hic Svnt Dracones</b> — <i>the unknown lands</i></summary>

<br>

```
  Agents (LangGraph · CrewAI) · fine-tuning · MLOps at scale
  observability and guardrails for LLM apps
  The old maps just say: here be dragons. I am on my way.
```

</details>

---

## 🐉 The Bestiary — Dragons I Have Slain

| Dragon | Where I met it | How it was slain |
|---|---|---|
| 🧩 **The Wrong-Chunk Golem** | RepoLens kept retrieving half a function | tree-sitter chunking by whole functions and classes, Hit@8 from 85% to 95% |
| 🦉 **The Keyword-Blind Sphinx** | Vector search missed exact identifiers | BM25 + vector hybrid search fused with RRF |
| 🌫️ **The Buried-Answer Fog** | The right chunk was retrieved but ranked low | Cross-encoder reranking, MRR 0.62 → 0.76 |
| 🚪 **The Paywall Gate** | Hugging Face Spaces turned out to be a paid tier | Moved the deploy to free Streamlit Community Cloud |
| 🐙 **The Imbalance Hydra** | 64% of Amazon reviews were 5-star | Stratified splits and per-class F1 |
| 🪞 **The Accuracy Mirage** | 89% accuracy hid a negative F1 of 0.71 | Never trust accuracy alone |

---

## 🧭 The Navigator's Instruments

```
  Language of maps  →  Python · R · Rust · SQL
  LLM & RAG         →  Groq · Llama 3 · LangChain · FAISS · ChromaDB · MiniLM
  Retrieval         →  BM25 · vector search · RRF · cross-encoder reranking · tree-sitter
  Classical ML      →  scikit-learn · XGBoost · SMOTE
  NLP               →  spaCy · NLTK · Gensim · Word2Vec · LDA
  Camp building     →  Streamlit · Docker · Git · Streamlit Cloud
  Measuring tools   →  Pandas · NumPy · Matplotlib · Plotly · eval harnesses
  Quality           →  Selenium · Playwright · Postman · API testing · SQL validation
  Deep cartography  →  PyTorch · TensorFlow (learning)
```

---

## 📡 Expedition Records

<div align="center">

<img height="160em" src="https://github-readme-stats.vercel.app/api?username=Rohit2255&show_icons=true&theme=github_dark&include_all_commits=true&count_private=true&hide_border=true&bg_color=1a0f00&title_color=c8a050&icon_color=a07030&text_color=d4b870&ring_color=8b6520"/>
<img height="160em" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Rohit2255&layout=compact&langs_count=6&theme=github_dark&hide_border=true&bg_color=1a0f00&title_color=c8a050&text_color=d4b870"/>

[![GitHub Streak](https://github-readme-streak-stats.herokuapp.com/?user=Rohit2255&theme=github-dark-blue&hide_border=true&background=1a0f00&ring=c8a050&fire=a07030&currStreakLabel=c8a050)](https://git.io/streak-stats)

</div>

---

## 📖 From the Explorer's Journal

<div align="center">

```
  ┌────────────────────────────────────────────────────────────┐
  │                                                            │
  │   I spent years breaking software on purpose.              │
  │   Now I build systems and measure whether they work.       │
  │                                                            │
  │   Tungnath taught me to keep walking.                      │
  │   Kedarkantha taught me patience.                          │
  │   Retrieval taught me to distrust a demo without an eval.  │
  │                                                            │
  │   The map is not finished. That is the point.              │
  │                                                            │
  │                          — Rohit, somewhere uphill         │
  └────────────────────────────────────────────────────────────┘
```

</div>

---

## 🕊️ Send a Carrier Pigeon

<div align="center">

[![Twitter](https://img.shields.io/badge/Twitter-@ashwathama56-1a0f00?style=for-the-badge&logo=twitter&logoColor=c8a050)](https://twitter.com/ashwathama56)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Rohit_Yadav-1a0f00?style=for-the-badge&logo=linkedin&logoColor=c8a050)](https://www.linkedin.com/in/rohit-kumar-yadav-b97360194/)
[![Kaggle](https://img.shields.io/badge/Kaggle-rohit2255-1a0f00?style=for-the-badge&logo=kaggle&logoColor=c8a050)](https://www.kaggle.com/rohit2255)
[![Email](https://img.shields.io/badge/Email-ry661432@gmail.com-1a0f00?style=for-the-badge&logo=gmail&logoColor=c8a050)](mailto:ry661432@gmail.com)

<br>

*"A demo shows it can work. An eval shows when it does not."*

![Profile Views](https://komarev.com/ghpvc/?username=Rohit2255&color=8b6520&style=flat-square&label=fellow+travellers+passed+by)

**~ Atlas of an AI Engineer · Mumbai · MMXXVI ~**

</div>
