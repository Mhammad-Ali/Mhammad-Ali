<p align="center">
  <img src="banner.png" alt="Muhammad Ali: AI Engineer and Data Engineer. LLM agents, RAG, data pipelines and evaluation" width="100%" />
</p>

<p align="center">
  <a href="https://muhammadali.app"><img src="https://img.shields.io/badge/Portfolio-muhammadali.app-4A6B00?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio: muhammadali.app" /></a>
  <a href="https://www.linkedin.com/in/muhammmadali07"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://www.upwork.com/freelancers/~01fbea36da477f16a7"><img src="https://img.shields.io/badge/Upwork%20Top%20Rated%20Plus%20·%20100%25%20JSS-14A800?style=for-the-badge&logo=upwork&logoColor=white" alt="Upwork Top Rated Plus, 100% Job Success" /></a>
  <a href="mailto:alimohammad3588@gmail.com"><img src="https://img.shields.io/badge/alimohammad3588%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email alimohammad3588@gmail.com" /></a>
</p>

I build LLM-powered agents and RAG systems, along with the data pipelines behind them. I evaluate them on real data and document the trade-offs before calling them done.

- 🎓 BS Computer Science, FAST-NUCES Islamabad (2026)
- ⭐ Upwork Top Rated Plus · 100% Job Success · 428+ hours on Upwork · 40+ projects delivered across my freelance work
- 📄 Research manuscript submitted to Preprints.org: Roman Urdu–English retrieval for RAG

---

## ◆ Featured projects

Six of these projects are connected and share one real-world problem: South Asian air quality. The warehouse feeds the forecasting models, Airflow runs both, and the data lake feeds the streaming alerts and the knowledge graph. Together they cover ingestion, data lakes, warehousing, stream processing, forecasting, orchestration and graph analytics.

| Project | What it does | Result | Built with |
|---|---|---|---|
| [**Complaint Intelligence Agent**](https://github.com/Mhammad-Ali/complaint-intelligence-agent) | LangGraph agent that explains why customers complain, from 99k real orders and 41k reviews, with cited reports and human approval before any action | Text-to-SQL 20/20 · retrieval P@5 0.88, MRR 1.00 · 80/80 claims supported | `LangGraph` `FastAPI` `PostgreSQL` `pgvector` `Next.js` |
| [**Air Quality Data Warehouse**](https://github.com/Mhammad-Ali/pakistan-air-quality-warehouse) | Star-schema warehouse of hourly weather and modelled PM2.5 (CAMS) for 8 Pakistani cities | 70,272 city-hours · 26 dbt data tests | `Python` `PostgreSQL` `dbt` `Docker` |
| [**South Asia Air Quality Data Lake**](https://github.com/Mhammad-Ali/south-asia-air-quality-lake) | Bronze/silver/gold Parquet lake from the OpenAQ ground-sensor archive, compared with CAMS model values | 74.6M readings · queries 260–1,400× faster than raw CSV | `PySpark` `Parquet` `PostgreSQL` |
| [**PM2.5 Streaming Alerts**](https://github.com/Mhammad-Ali/pm25-streaming-alerts) | Replays real station readings through Kafka and Flink SQL to raise smog alerts, with late and duplicate events added on purpose | 933 stations replayed · waiting 1 h instead of 6 h for late data gave alerts ~5 h sooner, with only 1.2% fewer alert-hours | `Kafka` `Flink SQL` `PostgreSQL` `Docker` |
| [**24-Hour PM2.5 Forecasting**](https://github.com/Mhammad-Ali/pakistan-pm25-forecasting) | Next-day forecasts compared honestly against simple baselines | Best realistic model 3% better than a "same as today" baseline · all models under-forecast severe smog | `scikit-learn` `MLflow` `pandas` |
| [**South Asia Airshed Knowledge Graph**](https://github.com/Mhammad-Ali/south-asia-airshed-graph) | Graph of air-quality stations in Pakistan, India, Nepal and Bangladesh, linked into airsheds that share the same air | 627 stations · 42 cross-border links (32 Pakistan–India, 10 India–Nepal) | `Neo4j` `Python` |
| [**Air Quality Pipeline Orchestration**](https://github.com/Mhammad-Ali/pakistan-air-quality-orchestration) | Daily load → dbt build → quality gate, plus weekly model retraining | Daily run ~37 s · 26 tests passing | `Airflow` `dbt` `MLflow` |

**Coursework repositories:** DevOps with Docker [part 1](https://github.com/Mhammad-Ali/devops-with-docker-part1) · [part 2](https://github.com/Mhammad-Ali/devops-with-docker-part2) · [part 3](https://github.com/Mhammad-Ali/devops-with-docker-part3) · [deployment pipeline](https://github.com/Mhammad-Ali/express-app-pipeline) (University of Helsinki × Eficode)

## ◆ Research

**How Pakistani Users Really Ask: Real vs. LLM-Generated Code-Switched Queries for Retrieval-Augmented Generation**
Manuscript submitted to Preprints.org (Dec 2026, screening in progress) · [code and data](https://github.com/Mhammad-Ali/pk-codeswitch-rag)

Real and LLM-generated Roman Urdu–English queries differ sharply in language mixing (Code-Mixing Index 7.3 vs 39.5), and BGE-M3's 18.9-point Recall@5 lead over BM25 on real queries disappears on synthetic ones.

## ◆ Final year project

**NextShot: AI-powered cricket batting analysis** (FAST-NUCES, 2026)

A mobile app prototype that uses computer vision and pose estimation to analyze cricket batting technique. The idea is a professional batting coach available 24/7 on your own smartphone, for players who don't have access to one. Built in a team of three.

`Computer Vision` `Pose Estimation` `Android`

## ◆ Client work

- **SaaS subscription platform:** built end to end for a client who invested $2,600 in development. The product took in $11,700 in customer payments in its first 45 days and reached 216+ paying users on a $40/month plan (client name withheld)
- **AI agents, RAG apps and automation** for businesses: chatbots, document Q&A and n8n / HubSpot workflows

Most client repositories are private; I'm happy to walk through their architecture.

## ◆ Tech stack

**Core: used in my public projects**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![pgvector](https://img.shields.io/badge/pgvector-336791?style=flat-square)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white)
![Apache Spark](https://img.shields.io/badge/PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![Apache Flink](https://img.shields.io/badge/Flink%20SQL-E6526F?style=flat-square&logo=apacheflink&logoColor=white)
![Apache Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j-4581C3?style=flat-square&logo=neo4j&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![RAG](https://img.shields.io/badge/RAG%20·%20Hybrid%20search-0F766E?style=flat-square)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

**Also worked with** (client work, courses and earlier projects)

![LangChain](https://img.shields.io/badge/LangChain-3B434D?style=flat-square&logo=langchain&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-3B434D?style=flat-square&logo=openai&logoColor=white)
![Anthropic](https://img.shields.io/badge/Anthropic-3B434D?style=flat-square&logo=anthropic&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-3B434D?style=flat-square&logo=googlegemini&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-3B434D?style=flat-square&logo=huggingface&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-3B434D?style=flat-square)
![PyTorch](https://img.shields.io/badge/PyTorch-3B434D?style=flat-square&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-3B434D?style=flat-square&logo=tensorflow&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-3B434D?style=flat-square&logo=opencv&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-3B434D?style=flat-square&logo=mediapipe&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-3B434D?style=flat-square&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-3B434D?style=flat-square&logo=redis&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3B434D?style=flat-square&logo=supabase&logoColor=white)
![Pinecone](https://img.shields.io/badge/Pinecone-3B434D?style=flat-square)
![Qdrant](https://img.shields.io/badge/Qdrant-3B434D?style=flat-square)
![TypeScript](https://img.shields.io/badge/TypeScript-3B434D?style=flat-square&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-3B434D?style=flat-square&logo=nodedotjs&logoColor=white)
![React](https://img.shields.io/badge/React-3B434D?style=flat-square&logo=react&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-3B434D?style=flat-square&logo=kotlin&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-3B434D?style=flat-square&logo=kubernetes&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-3B434D?style=flat-square&logo=jenkins&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-3B434D?style=flat-square&logo=amazonwebservices&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-3B434D?style=flat-square&logo=microsoftazure&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-3B434D?style=flat-square&logo=n8n&logoColor=white)

## ◆ Currently exploring

Multi-agent orchestration · Model Context Protocol (MCP) · hybrid search and reranking · LLM evaluation and observability

---

<p align="center">Open to AI engineering and data engineering roles, research collaborations, and conversations about building intelligent systems.</p>
