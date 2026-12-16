# Hi, I'm Avanti Patil 👋

Senior Software Engineer with 9+ years of experience in backend systems, search, and recommendation engines. My focus now is search and information retrieval: how to store, index, rank, and measure results that users can trust.

<p align="left">
  <a href="https://www.linkedin.com/in/avantipatil/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:patilavanti16@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white" alt="Email"/></a>
</p>

- 🔭 I build search and recommendation systems from the storage layer up to the ranking, and I measure each change against a baseline.
- 💞️ Open to new search and backend engineering roles.
- ⚡ I have led hackathons, founded a women-in-tech organization, and scaled systems that handle millions of trades and search requests.

---

## Search engineering

My public projects cover the full search stack. Each one has an evaluation and a written record of its decisions.

| Layer | What I built | Project |
|---|---|---|
| Storage and indexing | A vector database: write-ahead log, immutable segments, crash recovery, HNSW graphs, int8 quantization, a metadata index for filters | [vectordb-java](https://github.com/techbyavanti/vectordb-java) |
| Retrieval | BM25, dense vector search, and hybrid search with Reciprocal Rank Fusion | [vectordb-java](https://github.com/techbyavanti/vectordb-java), [search](https://github.com/techbyavanti/search) |
| Ranking | Cross-encoder and LambdaRank neural reranking | [search](https://github.com/techbyavanti/search) |
| Recommendation | Popularity, collaborative filtering, bandit exploration, neural ranking | [recommendation-engine](https://github.com/techbyavanti/recommendation-engine) |
| Evaluation | Recall@k, nDCG@10, and P@1 on public data sets (SIFT-1M, GloVe, BEIR), with same-run baselines | All of the above |

### Featured: [vectordb-java](https://github.com/techbyavanti/vectordb-java)

A vector database in Java 25 with a Spring Boot HTTP API and a React web UI. I wrote the storage engine, the index, and the search code myself, so that I can show how a search engine works below the library level.

What it shows:

- **Correct storage.** A write is acknowledged only after its log record is on disk. A test stops the process at each of 6 crash points, then reopens the data and checks every record.
- **Fast approximate search.** HNSW on SIFT-1M (1,000,000 vectors) gives recall@10 0.961 at 1.81 ms per query, 18.5 times faster than exact search in the same run.
- **Filters that stay fast.** A metadata index makes a filter that keeps 1% of 1,000,000 records 27 times faster (35.9 ms to 1.32 ms), with the same recall.
- **Hybrid search tuned on data.** Standard fusion (RRF, k = 60) was worse than vector search on three BEIR sets. A tuned setting, selected on two sets and checked on the third, is better than vector search on all three.
- **Smaller embeddings, measured.** Int8 codes are 4 times smaller than float32 in the scan, with recall@10 of 1.0000 on SIFT after a float32 rerank, and cold reads 2.7 to 2.8 times faster.
- **Writes that do not stall.** Background compaction cut the longest write wait during a 1,000,000-vector load from 380.8 s to 0.55 s.
- **When you do not need a vector database.** An exact scan of 57,638 vectors with 768 dimensions takes 18.2 ms on one thread, with no index to build. Each index report measures this exact baseline in the same run, so an index must show its gain against it.
- **Engineering process.** 12 architecture decision records, each with a comparison of open-source systems (Lucene, Qdrant, Weaviate, RocksDB, SQLite), 34 written lessons, and negative results kept in the reports. CI runs a zero-warning build, the tests, and a browser test of the web UI against the Docker image.

### Other projects

- **[search](https://github.com/techbyavanti/search)**: product search over the WANDS furniture catalog in Java, with BM25, dense, HNSW, hybrid RRF, cross-encoder, and LambdaRank neural reranking, and offline evaluation.
- **[recommendation-engine](https://github.com/techbyavanti/recommendation-engine)**: a recommendation engine over the WANDS catalog with popularity, collaborative filtering, bandit exploration, and neural ranking; hexagonal architecture, gRPC, and a GraphQL gateway that serves a React UI.
- **[netflix-personalization](https://github.com/techbyavanti/netflix-personalization)**: a demo of artwork personalization, after Netflix's MAPS blog post, built with TMDB open data and CLIP embeddings.
- **Mental-Load Copilot** *(private)*: an AI copilot for household tasks. A LangGraph agent graph runs retrieval-augmented coaching, safety detection, and task delegation over a local LLM (Ollama), on React, Spring Boot with GraphQL, and Postgres with row-level security, with its own evaluation harness for groundedness and regressions.

---

## About me

Senior Software Engineer with an entrepreneurial mindset, focused on customer and developer happiness.

**Experience in e-commerce, finance, HR, restaurant technology, and search:**

- **Possible Finance**: Senior Software Engineer. I designed loan products for new cities, grew the customer base, and built tools for customer engagement and outreach.
- **Wayfair**: I designed the first semantic vector search for Wayfair's catalog, from start to finish, to find relevant products for users.
- **Toast**: I built the pipeline for the company's first Spark-based data analytics platform, which cut report processing time by 90%. I also built and scaled REST APIs.
- **NSE (National Stock Exchange)**: I built scalable systems that handle millions of derivatives trades.
- **VMware**: I worked on enterprise disaster recovery and won a poster session award for the Availability Zones project.
- **Northeastern University**: I led agile teams that delivered web projects, including an MBTA group-orders automation tool and a social networking feed (1010).

I have worked in self-organizing teams of 2 to 20 people, kept code quality high with CI and code reviews, and contributed to a paper on *Programming Models for Distributed Computing: Futures and Promises*.

**Education:** M.S. in Computer Science (Software Engineering), Northeastern University, Boston, 2016, GPA 3.79/4.0

---

## Community and leadership

- **Founder and President, NU Grad Women Coders**: resources for women in tech at Northeastern to learn and lead
- **Founder and Director, HackNEU**: a student-led hackathon for graduate and PhD students at Northeastern
- **Volunteer, Boston AR/MR Meetup**: I help organize monthly community events

---

## Tech stack

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Spring](https://img.shields.io/badge/Spring-6DB33F?style=flat&logo=spring&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![gRPC](https://img.shields.io/badge/gRPC-4285F4?style=flat&logo=googlecloud&logoColor=white)
![GraphQL](https://img.shields.io/badge/GraphQL-E10098?style=flat&logo=graphql&logoColor=white)
![Elasticsearch](https://img.shields.io/badge/Elasticsearch-005571?style=flat&logo=elasticsearch&logoColor=white)
![Apache Solr](https://img.shields.io/badge/Solr-D9411E?style=flat&logo=apachesolr&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Spark-E25A1C?style=flat&logo=apachespark&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white)
![REST APIs](https://img.shields.io/badge/REST%20APIs-02569B?style=flat&logo=fastapi&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonaws&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat&logo=langchain&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat&logo=ollama&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat&logo=grafana&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat&logo=prometheus&logoColor=white)
