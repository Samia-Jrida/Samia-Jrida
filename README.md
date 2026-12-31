<h1 align="center">Hi 👋, I'm Samia Jrida</h1>

<h3 align="center">AI & Data Science Engineering Student · LLM, RAG & Data Engineering</h3>

<p align="center">
  I build AI assistants that cite their sources, and the data pipelines behind them.
</p>

<p align="center">
  🎯 <b>Looking for a final-year internship (PFE) in AI / Data, starting February 2027</b><br/>
  📍 Casablanca, Morocco · 🗣️ Arabic, French, English
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/samia-jrida"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Connect-blue?style=for-the-badge&logo=linkedin" /></a>
  <a href="mailto:samiajrida08@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-Contact-red?style=for-the-badge&logo=gmail" /></a>
</p>

---

## 🚀 Featured Projects

### 🔭 [AstroCrew](https://github.com/Samia-Jrida/AstroCrew_RAG) · Multimodal agentic RAG assistant
*Individual project*

Answers astronomy questions in French and English from 25 documents, cites its sources, and says "I don't know" when the answer is not in the corpus.

- Multi-agent orchestration with LangGraph, a custom MCP server, and human approval before any action
- Hybrid search (BGE-M3 + BM25) with a fine-tuned reranker: **MRR from 0.916 to 0.965**
- Role-based access control and prompt-injection protection

`LangGraph` `MCP` `Qdrant` `Ollama` `CLIP` `LangSmith` `Gradio` `Docker`

### ✈️ [FlightDelay Analytics](https://github.com/Samia-Jrida/FlightDelay_Analytics) · Big Data platform
*Team of 3 · My role: data engineering and batch processing*

Analyses **38.3 million US flights** (2020–2025) and predicts the risk of arrival delay.

- Lambda architecture with a Medallion lakehouse (Bronze / Silver / Gold) on Delta Lake
- Batch pipeline from raw files to PostgreSQL, with automated data quality checks

`Spark` `Delta Lake` `Kafka` `Airflow` `Great Expectations` `MLflow` `Superset` `Docker`

📊 [See the dashboard](https://github.com/Samia-Jrida/FlightDelay_Analytics/blob/HEAD/docs/dashboard/performance_des_vols.jpg)

### 🧬 [ThesisGraph-RAG](https://github.com/Samia-Jrida/ThesisGraph-RAG) · RAG with a knowledge graph
*4th-year project (PFA)*

Ask a question about a thesis and get an answer with its source passage.

- Hybrid search (FAISS + BM25) combined with a Neo4j knowledge graph and Louvain communities
- Q-learning agent that chooses between vector and graph retrieval
- Built-in comparison of seven retrieval methods

`FastAPI` `Neo4j` `FAISS` `Sentence-Transformers` `Docker` `Kubernetes`

<img alt="Knowledge graph extracted from the thesis" src="https://raw.githubusercontent.com/Samia-Jrida/ThesisGraph-RAG/HEAD/docs/graphe.png" width="700" />

### 🧠 [ArchMind AI](https://github.com/Samia-Jrida/ArchMind_AI) · Software architecture assistant
*Team of 3 · My role: data contract, architecture engine and MLOps*

Turns a project description into a justified software architecture, with diagrams and a report.

- Rule-based architecture engine with a controlled technology catalogue
- Automated tests, MLflow tracking, Docker image and CI with GitHub Actions

`Python` `Pydantic` `Ollama` `scikit-learn` `MLflow` `GitHub Actions` `Streamlit`

**Also:** [cell nuclei detection](https://github.com/wissalhlm/Vision_Artificielle_Project) (team of 3; I built detection, counting and evaluation) · [deep learning in PyTorch](https://github.com/Samia-Jrida/Deeplearning_project) (MLP, CNN, RNN)

---

## 💼 Experience

### Data Analyst & AI Developer Intern · CIMR
*July – August 2026 · Casablanca · Company data is confidential*

**📊 Recouvrement IA** · Collection tracking platform

- Automated the import and validation of monthly Excel files, with a full history of each case
- Built a dashboard with KPIs, month-to-month comparison and anomaly alerts
- Added automatic PowerPoint reports and an assistant that answers questions in French from SQL queries

`Python` `FastAPI` `PostgreSQL` `React` `pandas` `Docker`

**📰 BO Analyzer** · Legal notice analysis with an AI agent

- Extracted legal notices from long Arabic PDF bulletins with a four-column, right-to-left layout
- Matched companies against a watchlist by registration number and name similarity
- Developed an LLM agent that queries the results through a dedicated MCP server with 10 tools

`Python` `Flask` `MCP` `LLM` `pdfplumber` `RapidFuzz` `Docker`

**🔎 RC-ICE Scraper** · Company identifier search and matching

- Finds the trade register (RC) and common company identifier (ICE) numbers of Moroccan companies from an Excel or CSV list of names
- Searches several configurable websites, with rate limiting and `robots.txt` compliance
- Merges the results, gives each match a confidence score, and leaves only doubtful cases for manual review

`TypeScript` `Node.js` `Express` `React` `Web scraping` `GitHub Actions`

### Full-Stack Developer Intern · Maroc Météo
*July 2025 · Casablanca · Company code and data are private*

**🎫 [TicketFlow](https://github.com/Samia-Jrida/TicketFlow)** · IT support ticket management

- Gathered requirements, wrote the specifications, and built the platform end to end with test scenarios
- Designed three role-based workspaces: employees report issues, technicians handle them, admins assign and monitor
- Added ticket history, search and filters, statistics, and CSV reports

**Internship version:** `React` `Node.js` `Express.js` `MongoDB`<br/>
**Public front-end demo:** `Next.js` `React` `TypeScript` `Tailwind CSS`

---

## 🛠️ Main Skills

| Area | Tools |
|---|---|
| **GenAI / NLP** | LangGraph, LangChain, MCP, Hugging Face, FAISS, Qdrant, Ollama |
| **Machine Learning** | PyTorch, TensorFlow, scikit-learn, MLflow |
| **Data Engineering** | Spark, Delta Lake, Kafka, Airflow, Great Expectations |
| **Databases** | PostgreSQL, Neo4j, MongoDB, SQL Server |
| **Backend & DevOps** | Python, SQL, FastAPI, Docker, Kubernetes, GitHub Actions |

## 📜 Certifications & Courses

**Oracle certifications**
- [Oracle Fusion AI Agent Studio Certified Foundations Associate](https://catalog-education.oracle.com/ords/certview/sharebadge?id=401454cae50b10e178fed6ae24dbe88a01993519ae7ad2e4ed28644aa00099fa) · October 2026
- [Oracle AI Database Certified Foundations Associate](https://catalog-education.oracle.com/ords/certview/sharebadge?id=acba16e33c66753b84e62c7438bf92102fac2c3f1c05febeeb92f2ba0259d254) · October 2026
- Oracle Cloud Infrastructure Certified AI Foundations Associate · August 2026

**Selected courses**
- [Building Generative AI-Powered Applications with Python](https://coursera.org/verify/KJGQBTWPXZ23) · IBM, November 2026
- [Introduction to Big Data with Spark and Hadoop](https://coursera.org/verify/X6OT4SD05GBQ) · IBM, November 2026
- [Neural Networks and Deep Learning](https://coursera.org/verify/6RQ3ZVAX3U86) · DeepLearning.AI, July 2025
