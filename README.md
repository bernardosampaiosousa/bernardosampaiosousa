# Bernardo Sampaio

**Backend Developer | AI & Automation Engineering**

Belo Horizonte, Brazil · [LinkedIn](https://www.linkedin.com/in/bernardo-sampaiodev/)

I work at Acuracce and study Computer Science at PUC Minas. My focus is building APIs, integrating services, and translating business requirements into reliable software. I also work with Python, AI integrations, and cloud infrastructure.

My work projects are private. The repositories below are independent projects where I explore practical engineering problems, document my decisions, and test the behavior of the systems I build.

## Selected projects

| Project | Focus | Implementation |
| --- | --- | --- |
| [FlowPilot Engine](https://github.com/bernardosampaiosousa/flowpilot-engine) | AI and workflow automation | FastAPI, persistent job queue, bounded retries, optional LLM classification, operations dashboard |
| [OrderFlow API](https://github.com/bernardosampaiosousa/orderflow-api) | Backend and database reliability | TypeScript, Express, MySQL transactions, idempotent checkout, Swagger UI, versioned migrations |
| [RelayForge API](https://github.com/bernardosampaiosousa/relayforge-api) | Asynchronous integrations | TypeScript, Fastify, PostgreSQL, signed webhooks, background workers, retry and recovery logic |
| [ML Systems Lab](https://github.com/bernardosampaiosousa/ml-systems-lab) | Machine learning engineering | PyTorch training and evaluation, saved checkpoints, CPU benchmarks, FastAPI inference, interactive digit recognition |
| [RetailPulse Pipeline](https://github.com/bernardosampaiosousa/retailpulse-pipeline) | Data engineering | Python, SQLite, Pandas, idempotent ETL, monthly KPIs, rule-based anomaly flags, Streamlit |
| [Cloud Infrastructure Lab](https://github.com/bernardosampaiosousa/cloud-infrastructure-lab) | Infrastructure as code | Terraform, Cloud Run, Artifact Registry, IAM, Secret Manager, mocked infrastructure tests |

## Engineering results

- **OrderFlow:** 39 automated tests passed, including MySQL integration tests. A [local k6 benchmark](https://github.com/bernardosampaiosousa/orderflow-api/actions/runs/47342736976) with five virtual users completed 200 read requests with no failures and a p95 latency of 10.72 ms. This is a small catalog and health-check workload, not a production capacity estimate.
- **ML Systems Lab:** the [recorded baseline](https://github.com/bernardosampaiosousa/ml-systems-lab/blob/main/reports/baseline.md) achieved 97.78% accuracy and 0.9771 macro F1 on a held-out handwritten-digit test split. These results do not measure accuracy on new browser drawings.
- **Cloud Infrastructure Lab:** Terraform validation, three mocked plan tests, and container HTTP checks passed. No live cloud deployment was performed.

All six projects have GitHub Actions workflows. Their respective repositories contain setup instructions, tests, and documented limitations.

## Technical toolkit

| Area | Technologies |
| --- | --- |
| Backend | TypeScript, JavaScript, Node.js, Express, Fastify, FastAPI, REST APIs |
| Databases | SQL, MySQL, PostgreSQL, SQLite |
| Data and AI | Python, Pandas, NumPy, PyTorch, scikit-learn, LLM integrations |
| Cloud and DevOps | Google Cloud, Docker, Terraform, Git, GitHub Actions |
| Testing | Vitest, Supertest, pytest, k6 |

Also familiar with Java, C, and C++.

## Contact

Open to backend, software engineering, AI automation, and data-oriented roles with international teams.

[Connect on LinkedIn](https://www.linkedin.com/in/bernardo-sampaiodev/)
