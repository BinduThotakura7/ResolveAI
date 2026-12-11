# 07-resolveai — ordered learning path

Open each numbered topic folder and its README. Check off the concepts in sequence. Add actual code and tests only when practicing. ResolveAI development runs alongside study.

## Product implementation — folders to create only when needed

These expanded implementation checklists supplement the existing ResolveAI roadmap. The paths below are target locations; most do not exist in the starter project yet.

### 01. Requirements
Folder: `docs/`

- [ ] 01. Problem statement
- [ ] 02. Personas and user journeys
- [ ] 03. Ticket lifecycle
- [ ] 04. Functional requirements
- [ ] 05. Nonfunctional requirements
- [ ] 06. Acceptance criteria
- [ ] 07. Synthetic data and privacy boundaries

### 02. Java CLI
Folder: `apps/ticket-cli/`

- [ ] 01. JDK and entry point
- [ ] 02. Ticket fields and enums
- [ ] 03. Console input and validation
- [ ] 04. Ticket class and repository
- [ ] 05. Create read update delete
- [ ] 06. Search and priority
- [ ] 07. File persistence
- [ ] 08. Unit tests

### 03. Python importer
Folder: `apps/data-importer/`

- [ ] 01. Virtual environment
- [ ] 02. CSV parsing
- [ ] 03. JSON parsing
- [ ] 04. Typed records
- [ ] 05. Validation
- [ ] 06. Deduplication
- [ ] 07. Error reporting
- [ ] 08. Automated tests

### 04. PostgreSQL
Folder: `database/`

- [ ] 01. Relational schema and ER diagram
- [ ] 02. Keys and constraints
- [ ] 03. Initial migration
- [ ] 04. Seed fixtures
- [ ] 05. CRUD queries
- [ ] 06. Transactions
- [ ] 07. Indexes and query plans
- [ ] 08. Backup and recovery drill

### 05. Spring Boot
Folder: `apps/backend-java/`

- [ ] 01. Build setup
- [ ] 02. Domain entities
- [ ] 03. Repositories and JPA
- [ ] 04. Service layer
- [ ] 05. REST controllers and DTOs
- [ ] 06. Validation and error handling
- [ ] 07. Authentication and RBAC
- [ ] 08. Integration tests

### 06. React
Folder: `apps/web/`

- [ ] 01. TypeScript setup
- [ ] 02. Routing and layout
- [ ] 03. Ticket list and detail
- [ ] 04. Create and update forms
- [ ] 05. API client
- [ ] 06. Authentication
- [ ] 07. Loading and error states
- [ ] 08. Accessibility and UI tests

### 07. FastAPI
Folder: `apps/ai-service/`

- [ ] 01. Python project and dependencies
- [ ] 02. Pydantic models
- [ ] 03. Routing and service contracts
- [ ] 04. Async I/O
- [ ] 05. Backend integration
- [ ] 06. Authentication and validation
- [ ] 07. API tests

### 08. Distributed systems
Folder: `apps/ and infra/`

- [ ] 01. Service boundaries
- [ ] 02. Event schemas
- [ ] 03. Kafka producers and consumers
- [ ] 04. Transactional outbox
- [ ] 05. Idempotency
- [ ] 06. Retry and dead letter queue
- [ ] 07. Redis caching
- [ ] 08. Failure and contract tests

### 09. Local deployment
Folder: `infra/ and .github/workflows/`

- [ ] 01. Dockerfiles
- [ ] 02. Local Compose networking
- [ ] 03. Environment configuration
- [ ] 04. Health checks
- [ ] 05. Repeatable builds
- [ ] 06. CI tests
- [ ] 07. Local smoke test

### 10. Cloud
Folder: `infra/ and observability/`

- [ ] 01. AWS IAM and network design
- [ ] 02. Terraform state and modules
- [ ] 03. Registry and image publishing
- [ ] 04. Managed database and messaging
- [ ] 05. Kubernetes deployment
- [ ] 06. Secrets and ingress
- [ ] 07. Metrics logs traces
- [ ] 08. Cost limits and teardown

### 11. ML
Folder: `ml/`

- [ ] 01. Synthetic labels and dataset split
- [ ] 02. Preprocessing
- [ ] 03. Baseline classifier
- [ ] 04. Training
- [ ] 05. Precision recall and F1
- [ ] 06. Error analysis
- [ ] 07. Model versioning and inference contract

### 12. LLM and RAG
Folder: `apps/ai-service/`

- [ ] 01. Model adapter
- [ ] 02. Prompt templates
- [ ] 03. Document parsing
- [ ] 04. Chunking and embeddings
- [ ] 05. Vector index
- [ ] 06. Metadata and tenant filtering
- [ ] 07. Retrieval and reranking
- [ ] 08. Grounded answers with citations
- [ ] 09. Abstention and tests

### 13. Agents and MCP
Folder: `apps/ai-service/`

- [ ] 01. Tool schemas
- [ ] 02. Bounded graph state
- [ ] 03. Conditional routing
- [ ] 04. MCP client/server lab
- [ ] 05. Tool authorization
- [ ] 06. Human approval
- [ ] 07. Checkpoints
- [ ] 08. Termination limits
- [ ] 09. Trace and failure tests

### 14. AI evaluation
Folder: `evals/`

- [ ] 01. Golden dataset and rubric
- [ ] 02. Classification metrics
- [ ] 03. Retrieval recall and ranking
- [ ] 04. Groundedness and citation checks
- [ ] 05. Tool success and safety
- [ ] 06. Prompt injection and isolation tests
- [ ] 07. Regression thresholds
- [ ] 08. Latency and cost

### 15. Fine-tuning experiment
Folder: `ml/ and evals/`

- [ ] 01. Baseline evaluation
- [ ] 02. Training data and license checks
- [ ] 03. Train validation test split
- [ ] 04. LoRA experiment
- [ ] 05. Hyperparameters
- [ ] 06. Held-out comparison
- [ ] 07. Cost and safety tradeoffs
- [ ] 08. Deployment decision

### 16. Production readiness and FDE
Folder: `tests/ and docs/ and observability/`

- [ ] 01. Threat model
- [ ] 02. Load and resilience tests
- [ ] 03. SLIs and SLOs
- [ ] 04. Alerts and runbooks
- [ ] 05. Rollback and recovery
- [ ] 06. Simulated customer discovery
- [ ] 07. Acceptance demo
- [ ] 08. Measured results and limitations

