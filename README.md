# Bernardo Sampaio

**Backend Developer | AI & Automation Engineering**

Belo Horizonte, Brazil · [LinkedIn](https://www.linkedin.com/in/bernardo-sampaiodev/)

I work at Acuracce and study Computer Science at PUC Minas. My focus is building APIs, integrating services, and translating business requirements into reliable software. I also work with Python, AI integrations, and cloud infrastructure.

My work projects are private. The repositories below are independent projects where I explore practical engineering problems, document my decisions, and test the behavior of the systems I build.

## Selected projects

| Project | What I built |
| --- | --- |
| [OrderFlow API](https://github.com/bernardosampaiosousa/orderflow-api) | TypeScript, Express and MySQL checkout API with inventory transactions, idempotency, cancellation, schema migrations and concurrent load tests. |
| [RelayForge API](https://github.com/bernardosampaiosousa/relayforge-api) | Fastify and PostgreSQL webhook service with signed delivery, concurrent workers, bounded retries, lease recovery and per-attempt history. |
| [FlowPilot Engine](https://github.com/bernardosampaiosousa/flowpilot-engine) | FastAPI workflow engine with a persistent queue, account-scoped jobs, optional LLM providers, usage estimates and an operations dashboard. |
| [ML Systems Lab](https://github.com/bernardosampaiosousa/ml-systems-lab) | Reproducible PyTorch training, four-model comparison, CPU benchmarks, FastAPI inference and live in-process metrics. |
| [RetailPulse Pipeline](https://github.com/bernardosampaiosousa/retailpulse-pipeline) | Python and SQLite ETL with bounded batches, versioned schemas, import history, file fingerprints, monthly KPIs and a Streamlit dashboard. |
| [Cloud Infrastructure Lab](https://github.com/bernardosampaiosousa/cloud-infrastructure-lab) | Terraform design for Cloud Run, IAM, Artifact Registry and Secret Manager, with staged rollouts, structured logs and a local rollback drill. |

## Engineering results

- **OrderFlow:** [sustained checkout benchmark](https://github.com/bernardosampaiosousa/orderflow-api/actions/runs/50884251495) — 480 purchase flows in 60 seconds, 2,503 HTTP requests, all 2,023 checks passed and no HTTP failures. Overall p95 request latency was 6.36 ms. MySQL confirmed 480 distinct orders, 96 cancellations and the expected inventory.
- **RelayForge:** [PostgreSQL integration and quality checks](https://github.com/bernardosampaiosousa/relayforge-api/actions/runs/50882349327) — 36 unit/API tests and seven PostgreSQL integration tests passed. Delivery attempts record outcomes, latency and HTTP status; retries remain at-least-once.
- **FlowPilot:** [account isolation and Docker validation](https://github.com/bernardosampaiosousa/flowpilot-engine/actions/runs/50883476830) — 44 Python tests and three JavaScript tests passed. User-scoped history, idempotency and model usage are verified; provider responses are mocked and cost tracking is an estimate.
- **ML Systems Lab:** [HTTP inference and monitoring](https://github.com/bernardosampaiosousa/ml-systems-lab/actions/runs/50885244838) — 32 tests passed; 41 successful predictions and one intentionally rejected input, with no server errors. Inference p95 was 2.32 ms in the container smoke test. The [baseline experiment](https://github.com/bernardosampaiosousa/ml-systems-lab/blob/main/reports/baseline.md) reached 97.78% held-out accuracy.
- **RetailPulse:** [100,000-row ETL benchmark](https://github.com/bernardosampaiosousa/retailpulse-pipeline/actions/runs/50888308591) — imported in 4.82 seconds and reimported in 4.75 seconds. All 100,000 records and integer-cent totals were verified; 47 tests passed, including migration, concurrency and rollback.
- **Cloud Infrastructure Lab:** [Terraform and rollout checks](https://github.com/bernardosampaiosousa/cloud-infrastructure-lab/actions/runs/50886240080) — 14 mocked Terraform tests passed. A local HTTP drill verified staged traffic, a deliberately stopped candidate and 100 successful requests after rollback to the stable process. No GCP deployment was performed.

Each project has a GitHub Actions workflow, reproducible instructions and documented tradeoffs. These results come from controlled CI workloads, not production capacity or service-level guarantees.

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
