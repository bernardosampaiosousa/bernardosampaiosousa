# Bernardo Sampaio

**Backend Developer | AI & Automation Engineering**

Belo Horizonte, Brazil · [LinkedIn](https://www.linkedin.com/in/bernardo-sampaiodev/)

I work at Acuracce and study Computer Science at PUC Minas. My focus is building APIs, integrating services, and translating business requirements into reliable software. I also work with Python, AI integrations, and cloud infrastructure.

My work projects are private. The repositories below are independent projects where I explore practical engineering problems, document my decisions, and test the behavior of the systems I build.

## Selected projects

| Project | Focus | Implementation |
| --- | --- | --- |
| [FlowPilot Engine](https://github.com/bernardosampaiosousa/flowpilot-engine) | AI and workflow automation | FastAPI, persistent job queue, bounded retries, OpenAI/Gemini/Claude adapters, token and cost tracking, operations dashboard |
| [OrderFlow API](https://github.com/bernardosampaiosousa/orderflow-api) | Backend and database reliability | TypeScript, Express, MySQL transactions, idempotent checkout, concurrent k6 workload, Swagger UI, versioned migrations |
| [RelayForge API](https://github.com/bernardosampaiosousa/relayforge-api) | Asynchronous integrations | TypeScript, Fastify, PostgreSQL, signed webhooks, bounded concurrent workers, retry and lease recovery |
| [ML Systems Lab](https://github.com/bernardosampaiosousa/ml-systems-lab) | Machine learning engineering | PyTorch training and evaluation, saved checkpoints, four-model comparison, CPU benchmarks, FastAPI inference, interactive digit recognition |
| [RetailPulse Pipeline](https://github.com/bernardosampaiosousa/retailpulse-pipeline) | Data engineering | Python, SQLite, Pandas, bounded-batch ETL, monthly KPIs, rule-based anomaly flags, Streamlit |
| [Cloud Infrastructure Lab](https://github.com/bernardosampaiosousa/cloud-infrastructure-lab) | Infrastructure as code | Terraform, Cloud Run, Artifact Registry, IAM, Secret Manager, health probes, staged traffic rollout, mocked infrastructure tests |

## Engineering results

- **FlowPilot:** [validated workflow engine](https://github.com/bernardosampaiosousa/flowpilot-engine/actions/runs/48617402615) with selectable OpenAI, Gemini and Claude adapters, a local rules mode, recorded token counts, configurable cost estimates and a read-only operations dashboard. Provider tests use mocked responses; no live provider billing is claimed.
- **OrderFlow:** [concurrent checkout benchmark](https://github.com/bernardosampaiosousa/orderflow-api/actions/runs/48618463166) passed all 12 checks. Ten competing requests for four units produced four orders and six expected stock conflicts; ten requests sharing a key returned one order. MySQL confirmed exactly five persisted orders across both bursts. Measured p95: 29.17 ms for stock contention and 12.15 ms for replays, in an isolated Docker run.
- **RelayForge:** [validated concurrency and recovery](https://github.com/bernardosampaiosousa/relayforge-api/actions/runs/48617743703). The worker claims up to four deliveries concurrently, bounds DNS waiting and separates delivery failures from database failures. PostgreSQL integration tests pass; delivery remains at least once.
- **ML Systems Lab:** [four-model CPU comparison](https://github.com/bernardosampaiosousa/ml-systems-lab/actions/runs/48618691850). Logistic regression and the PyTorch MLP reached 97.78% accuracy on the same 270 held-out digits. The MLP recorded a 0.041 ms single-sample p95 inference latency in that run. See the [baseline report](https://github.com/bernardosampaiosousa/ml-systems-lab/blob/main/reports/baseline.md) for the original training experiment.
- **RetailPulse:** [100,000-row synthetic ETL benchmark](https://github.com/bernardosampaiosousa/retailpulse-pipeline/actions/runs/48619267428) completed the initial import in 6.78 seconds (about 14,753 source rows/s). Reimport preserved exactly 100,000 records; revenue totals were verified. Peak traced Python allocations during import were about 0.72 MiB, excluding native SQLite memory.
- **Cloud Infrastructure Lab:** [seven mocked Terraform plan tests and container checks](https://github.com/bernardosampaiosousa/cloud-infrastructure-lab/actions/runs/48620151285) passed, including a zero-traffic candidate, gradual traffic allocation and HTTP health probes. No actual cloud deployment was performed.

All six projects have GitHub Actions workflows. These measurements are from small controlled workloads, not production capacity or service-level guarantees. Each repository includes reproduction instructions and documented limitations.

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
