

# 📦 AI-Powered Supply Chain Intelligence Platform

An end-to-end **AI-driven decision support system** that helps businesses **forecast demand, prevent stockouts, optimize reorders, rebalance inventory across warehouses, and query operations using natural language** — all in one unified platform.

This is a **real enterprise system**, not a toy ML demo.

---

## 🧠 Core Problem Solved

> **How can a business predict demand, avoid stockouts, optimize reorders, rebalance warehouses, and query all this naturally — in one system?**

This platform addresses real operational challenges faced by:
- E-commerce companies  
- D2C brands  
- Retail & logistics firms  
- Manufacturing & warehousing platforms  

---

## 🧩 High-Level System Architecture


This follows **classic enterprise backend architecture**.

---

## 🧠 Key Technical Components

### 1️⃣ Proper Data Modeling (Foundation)

Modeled **real supply-chain entities** with normalized relationships:

- `Warehouse`
- `SKU`
- `Inventory` (many-to-many resolution)
- `OrderHistory`
- `Transfer`

✔ Clean schema  
✔ Scalable relationships  
✔ Business-aligned modeling  

> This alone puts the project above most CRUD-based Flask apps.

---

### 2️⃣ Demand Forecasting Layer (Applied ML)

- **Model**: Support Vector Regression (SVR)
- **Features**:
  - Warehouse ID
  - SKU ID
  - Historical demand statistics
  - Temporal features (year / month)
- **Engineering practices**:
  - Feature scaling
  - Model persistence (`joblib`)
  - Fallback logic if model fails
  - Non-negative predictions enforced

This is **production-aware ML**, not notebook-only experimentation.

---

### 3️⃣ Stockout Risk Intelligence

For each SKU × warehouse:
- Calculates **days until stockout**
- Assigns **risk tiers**:
  - `High`
  - `Medium`
  - `Safe`
- Uses **real calendar dates**, not abstract scores

Outputs are **decision-ready**, not raw metrics.

---

### 4️⃣ Reorder Optimization Logic

Reorder planning incorporates:
- 7-day demand forecasts
- Safety buffer multiplier
- Lead-time awareness
- Urgency classification

This reflects **inventory policy modeling**, not just mathematical prediction.

---

### 5️⃣ Warehouse Transfer Planner (Optimization Thinking)

One of the strongest components.

The system:
- Detects surplus vs deficit warehouses
- Uses **days-of-stock** as the balancing metric
- Computes transferable quantities
- Ranks transfers by priority

This is **multi-node inventory optimization**, rarely attempted in typical ML projects.

---

### 6️⃣ LLM Assistant — Grounded Operational AI

This is **not a generic chatbot**.

The LLM assistant:
- Pulls **live operational data** from the database
- Injects structured JSON into the system prompt
- Answers **only from real, current data**
- Produces executive-level insights and summaries

> This is a **closed-world, database-grounded LLM system**.

---

### 7️⃣ Important Clarification: Not RAG (By Design)

This assistant is:
- ✅ Tool-augmented LLM
- ✅ Database-grounded
- ❌ Not vector-search RAG

Correct framing:
> **“LLM grounded on real-time structured operational data.”**

This distinction is important and intentional.

---

### 8️⃣ Decision-Focused Dashboard (UX for Ops)

The dashboard answers:
- What is selling?
- What is at risk?
- Where is capital blocked?
- What reorder budget is required?

This reflects **founder / operations-head thinking**, not just developer UX.

---

## 📊 Project Category

This system falls under:

- ✅ AI for Supply Chain & Operations
- ✅ Decision Support Systems (DSS)
- ✅ Applied Machine Learning
- ✅ LLM-Augmented Business Intelligence
- ✅ Enterprise Backend Engineering

---

## 🧠 Skills Demonstrated

This project proves the ability to:
- Design real-world **business data models**
- Combine **ML + rules + heuristics**
- Build **safe, grounded LLM systems**
- Think in terms of **cost, risk, urgency**
- Architect **end-to-end production systems**
- Ship software a company could actually use

---

## 🛠 Tech Stack

- Python
- Flask
- PostgreSQL / SQL
- scikit-learn (SVR)
- NumPy / Pandas
- Groq API (LLM)
- Joblib (model persistence)

---

## 🧾 Resume Bullet (Recommended)

> Built an AI-powered supply chain intelligence platform with demand forecasting, stockout risk detection, reorder optimization, warehouse transfer planning, and a Groq-based LLM assistant grounded in real-time operational data.

---

## 🚀 Future Extensions

- Add true RAG over SOPs & policy documents
- Cost-aware transfer optimization
- Multi-horizon forecasting
- Reinforcement learning for reorder policies
- Role-based dashboards (ops / finance / exec)

---

## 📄 License
MIT License

## Technical Project Knowledge

### Q1. Architecture & Workflow

BoldFit is a Flask supply-chain management application. It uses Flask
application factories, SQLAlchemy, migrations and route modules for warehouses,
SKUs, inventory, transfers, forecasts, dashboards and an assistant. `run.py`
and `app/__init__.py` initialize the application and database.

### Q2. Technical Decisions

Flask-SQLAlchemy and Flask-Migrate provide ORM and migrations. SQLite or the
configured production database stores supply-chain entities. A model registry
and demand pipeline support SVR/LSTM forecasting experiments, while Groq is
used by assistant routes.

### Q3. Core Implementation & Engineering

Models include warehouse, SKU, inventory, order history and transfer records.
Relationship fields connect inventory and history to warehouses and SKUs.
ML implementations exist for SVR and LSTM demand models and a model registry
selects implementations. Data pipeline code generates demand features.

### Q4. Challenges & Debugging

No project-owned test suite was found. The README and setup documentation are
minimal or inconsistent, and live database/deployment behavior was not
verified. Model quality and forecast accuracy are not reported.

### Q5. Evaluation & Improvements

Potential improvements include adding route/model tests, forecast accuracy
benchmarks, migration validation, API error handling and replacing or
documenting experimental LSTM/SVR dependencies.
