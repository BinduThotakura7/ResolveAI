# ResolveAI implementation roadmap

Build alongside learning, not after completing the entire curriculum. Each milestone requires working code or reviewed documentation and tests where applicable.

| Order | Milestone | Create when needed | Acceptance criteria |
|---|---|---|---|
| 01 | Requirements | `docs/` | Define user stories, constraints and synthetic test data |
| 02 | Java CLI | `apps/ticket-cli/` | Ticket model, CRUD, priority, search, persistence and tests |
| 03 | Python importer | `apps/data-importer/` | Validate CSV/JSON, deduplicate and test bad inputs |
| 04 | PostgreSQL | `database/` | Versioned schema, constraints, migrations, test fixtures |
| 05 | Spring Boot | `apps/backend-java/` | Ticket REST API, JPA, validation, RBAC, integration tests |
| 06 | React | `apps/web/` | Accessible ticket UI, authentication, error handling |
| 07 | FastAPI | `apps/ai-service/` | Typed Python API, service integration, tests |
| 08 | Distributed systems | `apps/`, `infra/` | Kafka/outbox, retries, DLQ, Redis with measured need |
| 09 | Local deployment | `infra/`, `.github/workflows/` | Docker Compose, repeatable builds and CI |
| 10 | Cloud | `infra/`, `observability/` | Terraform, AWS, Kubernetes, monitoring and cost controls |
| 11 | ML | `ml/` | Synthetic labeled tickets, baseline classifier, held-out evaluation |
| 12 | LLM and RAG | `apps/ai-service/` | Model adapter, citations, tenant filtering, abstention |
| 13 | Agents and MCP | `apps/ai-service/` | Bounded workflows, tool authorization, human approval |
| 14 | AI evaluation | `evals/` | Golden dataset, retrieval and groundedness, safety, cost and regression tests |
| 15 | Fine-tuning experiment | `ml/`, `evals/` | Compare baseline vs LoRA on held-out data; deploy only if justified |
| 16 | Production readiness / FDE | `tests/`, `docs/`, `observability/` | Security, load tests, runbooks, simulated customer demo and measured limitations |

## Progress

- [ ] Milestone 01
- [ ] Milestone 02
- [ ] Milestone 03
- [ ] Milestone 04
- [ ] Milestone 05
- [ ] Milestone 06
- [ ] Milestone 07
- [ ] Milestone 08
- [ ] Milestone 09
- [ ] Milestone 10
- [ ] Milestone 11
- [ ] Milestone 12
- [ ] Milestone 13
- [ ] Milestone 14
- [ ] Milestone 15
- [ ] Milestone 16
