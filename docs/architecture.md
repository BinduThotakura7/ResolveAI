# ResolveAI | Target Architecture

> Planned architecture, not a claim of implemented features. Build locally first, then introduce managed AWS services when justified. Solid arrows represent runtime or build flows; dashed arrows represent supporting controls or telemetry.

## 1. Application architecture

```mermaid
flowchart TB
 U["Employees · Support Engineers · Admins"] --> EDGE["Route 53 · CloudFront · WAF"]
 EDGE --> HOST[("S3 static frontend hosting")]
 HOST -. "Serves browser application" .-> UI["React · TypeScript · HTML · CSS · Tailwind<br/>TanStack Query · Router · Hook Form"]
 UI -->|HTTPS REST / SSE via CloudFront| ALB["AWS Application Load Balancer"]
 UI -->|OIDC authorization code + PKCE| ID["Keycloak · OAuth2 · OIDC"]
 ALB --> GW["Spring Cloud Gateway<br/>JWT validation · Rate limiting"]
 ID -. "JWKS / token issuer" .-> GW
 subgraph JAVA["Java backend · Spring Boot"]
  CTRL["REST controllers · DTOs · Bean Validation"] --> SVC["Ticket · User · SLA · Audit services<br/>SOLID · Domain models · RBAC"]
  SVC --> REPO["Spring Data JPA · Hibernate · Flyway"]
  SVC --> CLIENT["HTTP client · Resilience4j"]
  SVC --> OUT["Transactional outbox"]
  SVC --- BATCH["Spring Batch"]
 end
 GW --> CTRL
 subgraph DATA["Data and events"]
  DB[("Amazon RDS PostgreSQL")]
  CACHE[("Redis · ElastiCache")]
  DOC[("S3 knowledge documents")]
  K["Kafka · Amazon MSK"]
  DLQ["Retry / dead-letter topic"]
  V[("pgvector · tenant-filtered index")]
 end
 REPO --> DB
 SVC --> CACHE
 SVC --> DOC
 OUT --> K
 subgraph PY["Python backend and AI"]
  FAST["Python · FastAPI · Pydantic<br/>AsyncIO · HTTPX"] --> GRAPH["LangChain · LangGraph"]
  WORK["Kafka consumer · ETL · Document parsing"] --> EMB["Hugging Face · Sentence Transformers"]
  FAST --> ML["Scikit-learn · PyTorch classifier"]
  GRAPH --> RAG["RAG · Hybrid search · Reranking"]
  GRAPH --> MODEL["Model adapter · Bedrock / Claude / OpenAI / Ollama"]
  GRAPH --> APPROVAL["Policy check · Human approval"] --> MCP["MCP server · Authorized tools"]
 end
 CLIENT --> FAST
 K --> WORK
 WORK --> DOC
 WORK -. failed event .-> DLQ
 EMB --> V
 RAG --> V
 RAG --> GRAPH
 MCP -->|Reauthorize action| CTRL
 classDef blue fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
 classDef green fill:#DCFCE7,stroke:#16A34A,color:#14532D
 classDef orange fill:#FFEDD5,stroke:#EA580C,color:#7C2D12
 classDef teal fill:#CCFBF1,stroke:#0D9488,color:#134E4A
 classDef red fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D
 class UI,HOST,EDGE,ALB blue
 class CTRL,SVC,REPO,CLIENT,OUT,BATCH green
 class FAST,GRAPH,WORK,EMB,ML,RAG,MODEL,MCP orange
 class DB,CACHE,DOC,K,DLQ,V teal
 class GW,ID,APPROVAL red
```

## 2. Cloud infrastructure and delivery

```mermaid
flowchart TB
 DEV["Developer · Git · IntelliJ · VS Code"] --> GH["GitHub repository"] --> CI["GitHub Actions"]
 CI --> BUILD["Maven · uv · npm"] --> TEST["JUnit · Mockito · Pytest · Playwright<br/>Testcontainers · dependency and secret scans"] --> IMG["Docker images"] --> ECR["Amazon ECR"]
 GH --> HELM["Helm manifests"] --> ARGO["Argo CD"]
 TF["Terraform · Infrastructure as code"] -. provisions .-> AWS
 subgraph AWS["AWS Cloud"]
  EDGE["Route 53 · CloudFront · WAF"] --> WEB[("S3 frontend bucket")]
  subgraph VPC["VPC · Multi-AZ"]
   subgraph PUB["Public subnets"]
    ALB["Application Load Balancer"]
   end
   subgraph PRIVATE["Private application subnets"]
    subgraph EKS["Amazon EKS · Kubernetes"]
     GW["Spring Cloud Gateway"] --> JAVA["Spring Boot"] --> PY["FastAPI"]
     WORK["Kafka workers"]
     AUTH["Keycloak"]
    end
   end
   subgraph DATA["Private data subnets"]
    RDS[("RDS PostgreSQL + pgvector")]
    REDIS[("ElastiCache Redis")]
    MSK["MSK Kafka"]
   end
  end
  EDGE --> ALB --> GW
  JAVA --> RDS
  JAVA --> REDIS
  JAVA --> MSK --> WORK
  PY --> RDS
  DOC[("S3 document bucket")]
  WORK --> DOC
  PY --> BED["Amazon Bedrock"]
  SEC["IAM · KMS · Secrets Manager"] -. controls .-> EKS
  DOC -. optional object events .-> SQS["SQS / EventBridge"] --> LAMBDA["Lambda integration lab"]
 end
 ECR -. image pulls .-> EKS
 ARGO -. reconciles .-> EKS
 EKS -. telemetry .-> OTEL["OpenTelemetry Collector"]
 OTEL --> PROM["Prometheus"] --> GRAF["Grafana"]
 OTEL --> LOKI["Loki"] --> GRAF
 EKS -. infrastructure metrics .-> CW["CloudWatch"]
 classDef blue fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
 classDef purple fill:#F3E8FF,stroke:#9333EA,color:#581C87
 classDef green fill:#DCFCE7,stroke:#16A34A,color:#14532D
 classDef orange fill:#FFEDD5,stroke:#EA580C,color:#7C2D12
 classDef teal fill:#CCFBF1,stroke:#0D9488,color:#134E4A
 class DEV,GH,CI,BUILD,TEST blue
 class IMG,ECR,HELM,ARGO,TF purple
 class GW,JAVA,PY,WORK,AUTH green
 class EDGE,WEB,ALB,RDS,REDIS,MSK,DOC,BED,SEC,SQS,LAMBDA orange
 class OTEL,PROM,GRAF,LOKI,CW teal
```

## 3. AI pipeline and agent architecture

```mermaid
flowchart TB
 DOC["PDF · HTML · Markdown"] --> S3[("S3 documents")]
 S3 --> INGEST["Kafka worker · PyMuPDF · Pandas"] --> CLEAN["PII redaction · Chunking · Metadata"] --> EMB["Hugging Face · Sentence Transformers"] --> V[("pgvector")]
 USER["React support dashboard"] --> FAST["Python FastAPI · Pydantic"]
 FAST --> FILTER["Tenant and document authorization"] --> SEARCH["Hybrid retrieval · Keyword + semantic"]
 SEARCH -->|Filtered search| V
 V --> RERANK["Reranking · Context · Citations"] --> GRAPH["LangGraph · LangChain workflow"]
 FAST --> ML["Scikit-learn / PyTorch classifier"]
 GRAPH --> PROMPT["Versioned prompt + structured output"] --> MODEL["Bedrock / OpenAI / Claude / Ollama"] --> DEC{"External action needed?"}
 DEC -->|No| ANSWER["Cited answer or abstention"] --> USER
 DEC -->|Yes| CHECK["Validate tool arguments · Policy check"] --> APPROVE{"Human approval?"}
 APPROVE -->|No| ANSWER
 APPROVE -->|Yes| MCP["MCP server · Scoped tool"] --> API["Spring Boot API · Reauthorization · Audit"] --> ANSWER
 DATA["NumPy · Pandas · Synthetic training data"] --> ML
 ML -. experiments .-> MLF["MLflow"]
 GOLD["Golden dataset"] --> RAGAS["Ragas · Retrieval and groundedness"]
 GOLD --> PFOO["Promptfoo · Regression and safety tests"]
 RERANK -. evaluation input .-> RAGAS
 GRAPH -. evaluation input .-> PFOO
 GRAPH -. redacted traces .-> LANG["Langfuse"]
 classDef blue fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
 classDef green fill:#DCFCE7,stroke:#16A34A,color:#14532D
 classDef orange fill:#FFEDD5,stroke:#EA580C,color:#7C2D12
 classDef purple fill:#F3E8FF,stroke:#9333EA,color:#581C87
 classDef red fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D
 class DOC,S3,INGEST,CLEAN,EMB,USER,FAST blue
 class V,SEARCH,RERANK,ANSWER green
 class GRAPH,PROMPT,MODEL,DEC,MCP,API orange
 class ML,DATA,MLF,GOLD,RAGAS,PFOO,LANG purple
 class FILTER,CHECK,APPROVE red
```

## 4. Request sequence — support ticket and AI recommendation

```mermaid
sequenceDiagram
 actor U as Support engineer
 participant W as React / TypeScript
 participant G as Gateway / JWT
 participant J as Java / Spring Boot
 participant D as PostgreSQL
 participant K as Kafka
 participant P as Python / FastAPI
 participant V as pgvector
 participant L as LLM provider
 U->>W: Submit ticket
 W->>G: POST /tickets
 G->>J: Authorized request
 J->>D: Transaction: ticket + outbox event
 D-->>J: Commit
 J-->>W: 201 Created (via gateway)
 J->>K: Outbox relay publishes event
 K->>P: Worker consumes ticket-created event
 P->>V: Tenant-filtered retrieval
 V-->>P: Relevant evidence
 P->>L: Grounded prompt
 L-->>P: Structured recommendation
 P->>J: Save recommendation with idempotency key
 J->>D: Persist recommendation + audit
 W->>G: Fetch updated ticket / SSE subscription
 G->>J: Authorized request
 J-->>W: Recommendation and citations
 W-->>U: Review suggested action
```

## 5. Engineering quality and FDE lifecycle

```mermaid
flowchart LR
 A["Customer discovery"] --> B["Requirements · HLD · LLD · ADRs"] --> C["Java / Python / React implementation"] --> D["Automated tests · OWASP · k6"] --> E["Docker · CI/CD · Kubernetes"] --> F["Observability · SLOs · AI evaluations"] --> G["Acceptance testing · Demo · Handoff"] --> H["Measure business impact"] --> A
```

| Engineering area | Evidence to publish |
|---|---|
| Java and Python | Domain models, REST endpoints, tests, DSA solutions |
| Database | ERD, migrations, indexes, query plans, isolation tests |
| Distributed systems | Kafka contracts, outbox, idempotency, retries and DLQ tests |
| Frontend | Accessible dashboard, component tests and E2E tests |
| Security | Threat model, JWT/RBAC, tenant isolation, human approval, audit |
| Cloud and DevOps | Docker Compose, Helm, Terraform, pipeline and rollback evidence |
| AI | Classifier baseline, retrieval metrics, prompt regression, tool authorization tests |
| SRE and FDE | Dashboards, runbooks, simulated incident, customer acceptance and measured outcomes |

## Scope and cost decisions

- Build the MVP with React, Spring Boot, FastAPI and PostgreSQL; add Kafka, Redis and AI components when needed.
- Docker Compose and local Kubernetes are the default learning environments. AWS managed infrastructure can incur charges.
- Bedrock, OpenAI, Claude and Ollama are alternative providers behind an adapter; no need to run them all simultaneously.
- Azure AKS, RabbitMQ, MongoDB, Next.js, GraphQL, Spring AI, LangChain4j and Jenkins can be separate comparison labs in the same repository.
- The diagrams are target integration views and one sequence view, not a complete implementation-level LLD. Add class diagrams, schemas, API contracts, state machines and deployment manifests as the product evolves.
