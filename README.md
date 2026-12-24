<h1 align="center">Muhammad Ali</h1>
<h3 align="center">AI Engineer · Data Engineer · Full-Stack Developer</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/muhammmadali07"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://www.upwork.com/freelancers/~01fbea36da477f16a7"><img src="https://img.shields.io/badge/Upwork-Top%20Rated%20Plus%20·%20100%25%20JSS-14A800?style=for-the-badge&logo=upwork&logoColor=white" alt="Upwork Top Rated Plus" /></a>
  <a href="mailto:alimohammad3588@gmail.com"><img src="https://img.shields.io/badge/Email-alimohammad3588%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

I build **AI agents, LLM and RAG systems, and the data pipelines underneath them**, and I measure them on real data before calling them done.

- 🎓 BS Computer Science, FAST-NUCES Islamabad (2026); preparing for a master's in **Data Engineering & AI**
- 💼 AI Engineer at Logixsy Technologies (Sep 2025 – Dec 2026): AI agents, RAG over company knowledge bases, FastAPI services
- ⭐ Top Rated Plus on Upwork with 100% Job Success: 40+ projects and 428+ hours for international clients
- 📄 Research preprint on code-switched Urdu–English retrieval for RAG

---

## ◆ Featured projects

| Project | What it does | Result | Built with |
|---|---|---|---|
| [**Complaint Intelligence Agent**](https://github.com/Mhammad-Ali/complaint-intelligence-agent) | LangGraph agent that explains why customers complain, from 99k real orders and 41k reviews, with cited reports and human approval before any action | Text-to-SQL 20/20 · retrieval P@5 0.88, MRR 1.00 · 80/80 claims supported | `LangGraph` `FastAPI` `PostgreSQL` `pgvector` `Next.js` |
| [**Air Quality Data Warehouse**](https://github.com/Mhammad-Ali/pakistan-air-quality-warehouse) | Star-schema warehouse of hourly weather and PM2.5 for 8 Pakistani cities | 70,272 city-hours · 26 dbt data tests | `Python` `PostgreSQL` `dbt` `Docker` |
| [**South Asia Air Quality Data Lake**](https://github.com/Mhammad-Ali/south-asia-air-quality-lake) | Bronze/silver/gold Parquet lake from the OpenAQ ground-sensor archive, compared with CAMS model values | 74.6M readings · queries 260–1,400× faster than raw CSV | `PySpark` `Parquet` `PostgreSQL` |
| [**Real-Time PM2.5 Alerts**](https://github.com/Mhammad-Ali/pm25-streaming-alerts) | Streaming air-quality alerts that handle late and duplicate events | 933 stations replayed · alerts ~5 h sooner | `Kafka` `Flink SQL` `PostgreSQL` `Docker` |
| [**24-Hour PM2.5 Forecasting**](https://github.com/Mhammad-Ali/pakistan-pm25-forecasting) | Next-day forecasts compared honestly against simple baselines | 34 features · time-based evaluation | `scikit-learn` `MLflow` `pandas` |
| [**South Asia Airshed Knowledge Graph**](https://github.com/Mhammad-Ali/south-asia-airshed-graph) | Graph of air-quality stations linked into airsheds across Pakistan and India | 627 stations · 42 cross-border links | `Neo4j` `Python` |
| [**Air Quality Pipeline Orchestration**](https://github.com/Mhammad-Ali/pakistan-air-quality-orchestration) | Daily load → dbt build → quality gate, plus weekly model retraining | Daily run ~37 s · 26 tests passing | `Airflow` `dbt` `MLflow` |

## ◆ Research

**How Pakistani Users Really Ask: Real vs. LLM-Generated Code-Switched Queries for Retrieval-Augmented Generation**
Preprint submitted to Preprints.org (Dec 2026, under screening) · [code and data](https://github.com/Mhammad-Ali/pk-codeswitch-rag)

Real and LLM-generated Roman Urdu–English queries differ sharply in language mixing (Code-Mixing Index 7.3 vs 39.5), and BGE-M3's 18.9-point Recall@5 lead over BM25 on real queries disappears on synthetic ones.

## ◆ Client work

- **SaaS subscription platform:** built end to end for a client who invested $2,600; it earned $11,700 in its first 45 days, with 216+ paying users on a $40/month plan (client name private)
- **AI agents, RAG apps and automation** for businesses: chatbots, document Q&A and n8n / HubSpot workflows
- **NextShot** (final year project): Android app for real-time cricket batting analysis with pose estimation

Most client repositories are private; I'm happy to walk through their architecture.

## ◆ Tech stack

**Data engineering**
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Apache%20Spark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![Apache Flink](https://img.shields.io/badge/Flink%20SQL-E6526F?style=flat-square&logo=apacheflink&logoColor=white)
![Apache Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j-4581C3?style=flat-square&logo=neo4j&logoColor=white)

**AI & LLM**
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![Anthropic](https://img.shields.io/badge/Anthropic-191919?style=flat-square&logo=anthropic&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![RAG](https://img.shields.io/badge/RAG%20·%20Hybrid%20search-0F766E?style=flat-square)
![MCP](https://img.shields.io/badge/MCP-000000?style=flat-square)

**Databases & vector stores**
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![pgvector](https://img.shields.io/badge/pgvector-336791?style=flat-square)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![Pinecone](https://img.shields.io/badge/Pinecone-000000?style=flat-square)
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=flat-square)

**Machine learning**
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)

**Languages, backend & web**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)

**Cloud & DevOps**
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)

## ◆ Certifications

- CS50's Introduction to Artificial Intelligence with Python, Harvard
- CS50's Introduction to Databases with SQL, Harvard
- dbt Fundamentals, dbt Labs
- DevOps with Docker: Docker compose, University of Helsinki × Eficode ([part 1](https://github.com/Mhammad-Ali/devops-with-docker-part1) · [part 2](https://github.com/Mhammad-Ali/devops-with-docker-part2) · [part 3](https://github.com/Mhammad-Ali/devops-with-docker-part3) · [pipeline](https://github.com/Mhammad-Ali/express-app-pipeline))
- Elements of AI (2 ECTS) and Ethics of AI (2 ECTS), University of Helsinki
- AWS Academy Graduate – Cloud Foundations · Essentials with Azure Fundamentals (Microsoft) · Introduction to Cloud Computing (IBM)

## ◆ Currently exploring

Multi-agent orchestration · Model Context Protocol (MCP) · hybrid search and reranking · LLM evaluation and observability

---

<p align="center">Open to conversations about AI engineering, data engineering and research.</p>
