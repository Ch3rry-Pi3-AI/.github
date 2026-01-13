# <span style="color:#2f81f7">**`Ch3rry Pi3 | MLOps + LLMOps | End-2-End Projects`**</span>

A portfolio organisation focused on **production-minded Machine Learning Operations and LLM Operations** across cloud providers. Repositories here demonstrate how to take models from **data ingestion → training → tracking → deployment → monitoring**, and how to ship **LLM-powered applications** with secure infrastructure, CI/CD, and repeatable environments.

This organisation currently includes projects spanning:

* **AWS** (serverless LLM apps, multi-agent orchestration, OIDC CI/CD, remote Terraform state)
* **GCP** (containerised inference on Cloud Run, ML artifact storage in GCS, Jenkins CI/CD)
* **Platform tooling** (Docker, Kubernetes, Terraform)
* **CI/CD and GitOps** (Jenkins, Argo CD, GitHub Actions)
* **ML observability** (Prometheus/Grafana, drift detection patterns)
* **LLM product patterns** (RAG, agents, embedding pipelines, vector stores, memory)



## <span style="color:#2f81f7">**`What you’ll find in this organisation`**</span>

### **Core capabilities demonstrated**

* **End-to-end MLOps**

  * Repeatable training pipelines that generate versioned artifacts
  * Feature engineering and class balancing patterns (e.g., SMOTE)
  * Model tracking and registry workflows (e.g., MLflow where applicable)
  * Containerised inference services (Flask UI + API patterns)
* **Deployment patterns**

  * Serverless deployments (Cloud Run, API Gateway + Lambda)
  * Container-first deployments (Docker → registry → runtime)
  * Kubernetes delivery (EKS / Minikube), including GitOps sync
* **CI/CD and GitOps automation**

  * Jenkins pipelines (including Docker-in-Docker builds)
  * Jenkins + Argo CD delivery to Kubernetes
  * GitHub Actions deployments with secure AWS OIDC
* **Observability and model monitoring**

  * Prometheus + Grafana monitoring stacks
  * Application metrics endpoints (`/metrics`)
  * Drift detection integrated into serving workflows (where applicable)
* **LLMOps platform engineering**

  * Multi-agent orchestration and tool-driven workflows
  * RAG-style pipelines (ingest → embed → index → retrieve → answer)
  * Managed LLM inference (AWS Bedrock) + embeddings (SageMaker)
  * Secure “memory” persistence patterns for conversational systems



## <span style="color:#2f81f7">**`Reference workflows`**</span>

These diagrams capture the recurring design patterns across many repos in this organisation.

### **1) Standard MLOps lifecycle**

```mermaid
flowchart LR
    A[Data source] --> B[Ingestion]
    B --> C[Preprocessing / Features]
    C --> D[Training]
    D --> E[Model artifact]
    E --> F[Container build]
    F --> G[Deployment target]
    G --> H[Monitoring + Drift checks]
```

### **2) CI/CD + GitOps delivery (Jenkins + Argo CD)**

```mermaid
flowchart LR
    Push[Git push] --> Jenkins[Jenkins pipeline]
    Jenkins --> Build[Build + test]
    Build --> Image[Docker image]
    Image --> Registry[Container registry]
    Jenkins --> Argo[Argo CD sync]
    Argo --> K8s[Kubernetes cluster]
```

### **3) LLMOps app lifecycle (agent / RAG style)**

```mermaid
flowchart LR
    User[User request] --> UI[Frontend / API]
    UI --> Orchestrator[Planner / Router]
    Orchestrator --> Tools[Tools + specialist agents]
    Tools --> Store[(Vector store / DB)]
    Orchestrator --> LLM[Managed LLM inference]
    Store --> Orchestrator
    LLM --> Orchestrator
    Orchestrator --> UI
```



## <span style="color:#2f81f7">**`Pinned repositories (selected highlights)`**</span>

The repositories below represent “flagship” examples. Many other repos in this organisation reuse and extend the same patterns.



### 1) **MLOps | Hotel Reservation Prediction (GCP)**

Containerised MLOps workflow on GCP: ingestion → preprocessing → training → artifact storage → real-time inference via Flask on Cloud Run.

**Highlights**

* End-to-end training pipeline with clear artifact progression
* MLflow tracking integrated into the training flow
* Containerised Flask UI/API suitable for Cloud Run
* Jenkins-based CI/CD with Docker-in-Docker builds
* GCP integration: **GCS**, **GCR**, **Cloud Run**, **Cloud Logging**

**MLOps flow**

```mermaid
flowchart LR
    A[Hotel reservations CSV
GCS or local file] --> B[Data ingestion]
    B --> C[Raw artifacts]
    C --> D[Preprocessing
clean + encode + balance]
    D --> E[Processed features]
    E --> F[Training
LightGBM + MLflow]
    F --> G[Model artifact
lgbm_model.pkl]
    G --> H[Flask inference app]
```

**Deployment overview**

```mermaid
flowchart LR
    User[Browser] --> CR[Cloud Run
Flask UI + API]
    CR --> GCS[(GCS: model + artifacts)]
    CR --> Logs[Cloud Logging]

    Train[Training pipeline
local or CI] --> GCS
    Train --> MLflow[MLflow Tracking]
    MLflow --> GCS

    Jenkins[Jenkins CI/CD
Docker-in-Docker] --> GCR[GCR]
    GCR --> CR
```

**Patterns to look for**

* CI/CD-driven container release to Cloud Run
* Artifact storage and reproducible training paths
* Clear separation between training pipeline and serving app



### 2) **LLMOps | Alex Financial Planner (AWS)**

Terraform-first, multi-agent financial planning platform combining a Next.js frontend, serverless APIs, asynchronous orchestration, and managed LLM inference.

**Highlights**

* Multi-agent orchestration via SQS + specialised Lambdas
* Managed inference via **AWS Bedrock**
* Embeddings via **SageMaker Serverless**
* Vector storage pattern using **S3 Vectors**
* Relational persistence via **Aurora Serverless v2**
* Terraform-first infrastructure split into independently deployable stacks

**High-level platform architecture**

```mermaid
flowchart LR
    U[User] --> CF[CloudFront]
    CF --> S3["S3 Static Site (Next.js)"]
    CF --> APIGW[API Gateway]
    APIGW --> API[FastAPI Lambda]
    API --> SQS[SQS Queue]
    SQS --> Planner[Planner Lambda]
    Planner --> Agents[Tagger / Reporter / Charter / Retirement]
    Agents --> DB["(Aurora Serverless v2)"]
    Planner --> Vectors[(S3 Vectors)]
    Ingest[Ingest Lambda] --> SageMaker[SageMaker Embeddings]
    Ingest --> Vectors
    Researcher[App Runner Researcher] --> Vectors
    EventBridge[EventBridge Scheduler] --> Researcher
    Bedrock[AWS Bedrock LLMs] --> Planner
    Bedrock --> Researcher
```

**Patterns to look for**

* Decoupled orchestration (SQS) and agent specialisation
* Clear split between frontend, API, agents, retrieval, and data stores
* Terraform modules as a composable platform blueprint



### 3) **LLMOps | Digital Twin (AWS)**

Terraform-first digital twin with a Next.js chat UI and serverless FastAPI backend on Bedrock, featuring secure CI/CD, remote state, and OIDC auth.

**Highlights**

* GitHub Actions deployments using **AWS OIDC** (no long-lived keys)
* Remote Terraform state with S3 + DynamoDB locking
* Serverless API: API Gateway + Lambda (FastAPI + Mangum)
* Conversation memory persisted to S3 (portable and environment-aware)
* Repeatable environment creation/teardown (dev/test/prod)

**Architecture**

```mermaid
flowchart LR
    User[User Browser] --> CF[CloudFront CDN]
    CF --> S3FE[S3 Static Website]

    User --> APIGW[API Gateway HTTP API]
    APIGW --> Lambda[(Lambda: FastAPI + Mangum)]
    Lambda --> Bedrock[AWS Bedrock Runtime]
    Lambda --> S3Mem[S3 Conversation Memory]

    Route53[(Route53 + ACM)] -. optional custom domain .-> CF
```

**CI/CD overview**

```mermaid
flowchart LR
    Dev[Push or Manual Dispatch] --> GHA[GitHub Actions]
    GHA --> OIDC[OIDC AssumeRole]
    GHA --> TF[Terraform Apply]
    GHA --> LambdaPkg[Build Lambda Zip]
    GHA --> FE[Next.js Build]
    FE --> S3FE[S3 Frontend Bucket]
    GHA --> CFInv[CloudFront Invalidation]
```

**Patterns to look for**

* OIDC-based cloud auth for CI/CD
* Remote Terraform state and environment isolation
* Serverless + static hosting as a low-ops LLM app pattern



### 4) **MLOps | Titanic Survival Prediction**

A production-style ML service: ingestion → feature engineering → training → serving, with a feature store and monitoring stack.

**Highlights**

* Data ingestion into artifact structure, training orchestrator script
* Feature store pattern using **Redis**
* Drift detection integrated into serving (alibi-detect)
* Prometheus metrics endpoint + Grafana dashboards
* Optional Airflow path for ingestion orchestration

**Serving + monitoring pattern**

```mermaid
flowchart LR
    User[Browser UI] --> App[Flask app]
    App --> Predict["/predict endpoint"]
    App --> Metrics["/metrics endpoint"]
    Predict --> Model[Random Forest model]
    App --> Redis["(Redis feature store)"]
    Metrics --> Prom[Prometheus]
    Prom --> Grafana
```

**Patterns to look for**

* Metrics-first service design (`/metrics`)
* Drift detection integrated into inference runtime
* Monitoring stack deployed alongside the service



### 5) **MLOps | Machine Maintenance (AWS + Kubernetes + GitOps)**

Predictive maintenance pipeline deployed as a containerised service with Kubernetes delivery and GitOps automation.

**Highlights**

* Training pipeline produces versioned model artifacts
* Container build → registry → Kubernetes deployment
* Jenkins pipeline triggered via webhook
* Argo CD sync for GitOps-style cluster delivery
* AWS mapping: S3, ECR, EKS, EC2-hosted Jenkins/Argo CD, CloudWatch

**CI/CD + GitOps flow**

```mermaid
flowchart LR
    Push["GitHub
    push"] --> Hook["Webhook"]
    Hook --> Jenkins["Jenkins
    CI pipeline"]
    Jenkins --> Build["Build image
    Docker"]
    Build --> Registry["Registry
    ECR or DockerHub"]
    Jenkins --> Argo["ArgoCD
    sync"]
    Argo --> Cluster["Kubernetes
    EKS or Minikube"]
```

**Patterns to look for**

* GitOps delivery separation (build vs deploy)
* Kubernetes manifests as deployment contract
* AWS-native runtime mapping for production realism



## <span style="color:#2f81f7">**`Common engineering themes across repos`**</span>

### **Reproducible pipelines**

* Clear artifact layouts (`raw` → `processed` → `models`)
* Training orchestrators that can be run locally or in CI
* Configuration-driven pipelines (YAML / env-based settings)

### **Container-first delivery**

* Dockerised inference services
* Registry-driven deployment paths (GCR/ECR/DockerHub)
* Explicit build and runtime separation

### **CI/CD patterns at multiple maturity levels**

* Jenkins pipelines (including DinD)
* Jenkins + Argo CD for GitOps delivery
* GitHub Actions with OIDC for secure AWS deployments

### **Observability as a first-class concern**

* Prometheus/Grafana stacks
* Metrics endpoints exposed by services
* Drift checks integrated into serving where applicable

### **LLMOps system design**

* Agent orchestration patterns (planner + specialists)
* Retrieval and vector store integration
* Managed LLM inference and embedding services
* Memory persistence patterns that survive deploy cycles



## <span style="color:#2f81f7">**`Scope note (current)`**</span>

This organisation spans multiple clouds and delivery patterns. The pinned repositories represent core “reference builds,” while additional repositories extend these foundations with variations in CI/CD tooling, orchestration, and deployment targets.


