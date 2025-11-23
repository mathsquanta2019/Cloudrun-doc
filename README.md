# Cloudrun-doc

# AfroTransact Cloud Platform Cost Analysis
## Microservices Architecture - 50 - 200 Users Startup Configuration

---

## Platform Components

### Current Architecture
- **10 Microservices** - Backend business logic applications
- **Spring Cloud Gateway** - API routing and security
- **Angular Frontend** - User interface application
- **Backend-for-Frontend (BFF)** - Specialized API layer
- **Redis** - Fast data caching and sessions
- **Elasticsearch** - **PRIMARY DATABASE** for document storage + search
- **PostgreSQL** - Used only by Keycloak for user data
- **Keycloak** - User authentication and authorization
- **Twilio** - SMS/notification service
- **Google SMTP** - Email delivery
- **UploadThing** - File storage service

### Planned AI Features (Future)
- **Customer Service Bot** - AI-powered chat support
- **Product Recommendations** - Personalized suggestions
- **Document Verification** - AI document validation
- **Document Processing** - Automated data extraction

---

## Google Cloud Platform (GCP) - Detailed Costs

### Current Configuration (50 - 200 Users)

| Service | What It Does | Specification | Monthly Cost |
|---------|-------------|---------------|--------------|
| **GKE Cluster** | Manages your containers | 1 control plane (autopilot mode) | $75 |
| **Compute - Microservices (10)** | Runs your 10 backend services | 10 pods × 0.5 vCPU, 1GB RAM each | $85 |
| **Compute - Gateway** | Runs Spring Cloud Gateway | 2 pods × 0.5 vCPU, 1GB RAM | $18 |
| **Compute - Frontend** | Hosts Angular application | 2 pods × 0.25 vCPU, 512MB RAM | $8 |
| **Compute - BFF** | Runs BFF service | 2 pods × 0.5 vCPU, 1GB RAM | $18 |
| **Compute - Keycloak** | Manages user authentication | 1 pod × 1 vCPU, 2GB RAM | $25 |
| **Elasticsearch (PRIMARY DB)** | Document database + search | 3-node cluster, 2 vCPU, 8GB RAM each, 200GB SSD | $285 |
| **Cloud SQL (PostgreSQL)** | Keycloak user data only | db-f1-micro, 10GB storage | $25 |
| **Memorystore (Redis)** | Cache and session storage | Basic tier, 1GB | $30 |
| **Cloud Load Balancer** | Distributes traffic | HTTP(S) Load Balancer | $18 |
| **Cloud Storage** | File storage and backups | 100GB standard storage | $2 |
| **Container Registry** | Stores Docker images | 10GB storage | $1 |
| **Cloud Logging** | Application logs | 5GB/month ingestion | $2.50 |
| **Cloud Monitoring** | Performance metrics | Basic metrics | $0 (free tier) |
| **Network Egress** | Data transfer out | ~50GB/month | $5 |
| **Twilio** | SMS notifications | ~100 messages/month | $10 |
| **Google Workspace SMTP** | Email sending | ~1,000 emails/month | $0 (free tier) |
| **UploadThing** | File uploads | Free tier (5GB storage) | $0 |
| **SUBTOTAL (Current)** | | | **$607.50/month** |
| | | | |
| **FUTURE AI ADDITIONS** | | | |
| **Vertex AI - Customer Service Bot** | AI chatbot for support | Claude/Gemini API, ~5,000 messages/month | $45 |
| **Vertex AI - Product Recommendations** | Personalized suggestions | ML model inference, ~10,000 predictions/month | $35 |
| **Document AI** | Document verification & extraction | ~500 documents/month processed | $75 |
| **AI Compute (optional)** | GPU for custom models if needed | 1 × NVIDIA T4 GPU (part-time use) | $120 |
| **Vector Database** | Store AI embeddings | Vertex AI Vector Search or self-hosted | $40 |
| **SUBTOTAL (AI Features)** | | | **$315/month** |
| | | | |
| **TOTAL (Current)** | | | **$607.50/month** |
| **TOTAL (with AI)** | | | **$922.50/month** |
| **ANNUAL (Current)** | | | **$7,290/year** |
| **ANNUAL (with AI)** | | | **$11,070/year** |

---

## Microsoft Azure - Detailed Costs

### Current Configuration (50 - 200 Users)

| Service | What It Does | Specification | Monthly Cost |
|---------|-------------|---------------|--------------|
| **AKS Cluster** | Manages your containers | 1 control plane (free) + 2 B2s nodes | $95 |
| **Compute - Microservices (10)** | Runs your 10 backend services | 10 pods × 0.5 vCPU, 1GB RAM each | $92 |
| **Compute - Gateway** | Runs Spring Cloud Gateway | 2 pods × 0.5 vCPU, 1GB RAM | $20 |
| **Compute - Frontend** | Hosts Angular application | 2 pods × 0.25 vCPU, 512MB RAM | $9 |
| **Compute - BFF** | Runs BFF service | 2 pods × 0.5 vCPU, 1GB RAM | $20 |
| **Compute - Keycloak** | Manages user authentication | 1 pod × 1 vCPU, 2GB RAM | $28 |
| **Elasticsearch (PRIMARY DB)** | Document database + search | 3 × Standard_D2s_v3 VMs, 200GB premium SSD | $310 |
| **Azure Database for PostgreSQL** | Keycloak user data only | Basic tier, 1 vCore, 20GB storage | $32 |
| **Azure Cache for Redis** | Cache and session storage | Basic C0, 250MB | $16 |
| **Azure Load Balancer** | Distributes traffic | Basic tier | $22 |
| **Azure Blob Storage** | File storage and backups | 100GB standard storage | $2 |
| **Container Registry** | Stores Docker images | Basic tier, 10GB | $5 |
| **Azure Monitor Logs** | Application logs | 5GB/month ingestion | $12 |
| **Azure Monitor** | Performance metrics | Basic metrics | $0 (free tier) |
| **Network Egress** | Data transfer out | ~50GB/month | $4 |
| **Twilio** | SMS notifications | ~100 messages/month | $10 |
| **Google Workspace SMTP** | Email sending | ~1,000 emails/month | $0 (free tier) |
| **UploadThing** | File uploads | Free tier (5GB storage) | $0 |
| **SUBTOTAL (Current)** | | | **$677/month** |
| | | | |
| **FUTURE AI ADDITIONS** | | | |
| **Azure OpenAI - Customer Bot** | AI chatbot for support | GPT-4 API, ~5,000 messages/month | $50 |
| **Azure ML - Recommendations** | Personalized suggestions | Managed endpoints, ~10,000 predictions/month | $40 |
| **Azure Form Recognizer** | Document verification & extraction | ~500 documents/month processed | $85 |
| **GPU Compute (optional)** | GPU for custom models if needed | 1 × NC4as_T4_v3 (part-time use) | $135 |
| **Azure Cognitive Search** | Vector search for AI | Basic tier with AI enrichment | $45 |
| **SUBTOTAL (AI Features)** | | | **$355/month** |
| | | | |
| **TOTAL (Current)** | | | **$677/month** |
| **TOTAL (with AI)** | | | **$1,032/month** |
| **ANNUAL (Current)** | | | **$8,124/year** |
| **ANNUAL (with AI)** | | | **$12,384/year** |

---

## Amazon Web Services (AWS) - Detailed Costs

### Current Configuration (50 - 200 Users)

| Service | What It Does | Specification | Monthly Cost |
|---------|-------------|---------------|--------------|
| **EKS Cluster** | Manages your containers | 1 control plane | $73 |
| **EC2 - Worker Nodes** | Servers for all services | 2 × t3.medium instances | $60 |
| **Compute - Microservices (10)** | Runs your 10 backend services | 10 pods × 0.5 vCPU, 1GB RAM each | $0* |
| **Compute - Gateway** | Runs Spring Cloud Gateway | 2 pods × 0.5 vCPU, 1GB RAM | $0* |
| **Compute - Frontend** | Hosts Angular application | 2 pods × 0.25 vCPU, 512MB RAM | $0* |
| **Compute - BFF** | Runs BFF service | 2 pods × 0.5 vCPU, 1GB RAM | $0* |
| **Compute - Keycloak** | Manages user authentication | 1 pod × 1 vCPU, 2GB RAM | $0* |
| **Elasticsearch (PRIMARY DB)** | Document database + search | OpenSearch Service: 3 × t3.medium, 200GB EBS | $195 |
| **RDS PostgreSQL** | Keycloak user data only | db.t3.micro, 20GB storage | $15 |
| **ElastiCache Redis** | Cache and session storage | cache.t3.micro | $12 |
| **Application Load Balancer** | Distributes traffic | ALB with minimal traffic | $16 |
| **S3 Storage** | File storage and backups | 100GB standard storage | $2.30 |
| **ECR (Container Registry)** | Stores Docker images | 10GB storage | $1 |
| **CloudWatch Logs** | Application logs | 5GB/month ingestion | $2.50 |
| **CloudWatch Metrics** | Performance metrics | Basic metrics | $0 (free tier) |
| **Data Transfer Out** | Network egress | ~50GB/month | $4.50 |
| **Twilio** | SMS notifications | ~100 messages/month | $10 |
| **Google Workspace SMTP** | Email sending | ~1,000 emails/month | $0 (free tier) |
| **UploadThing** | File uploads | Free tier (5GB storage) | $0 |
| **SUBTOTAL (Current)** | | | **$391.30/month** |
| | | | |
| **FUTURE AI ADDITIONS** | | | |
| **Bedrock - Customer Service Bot** | Claude AI for support chatbot | ~5,000 messages/month (Claude Sonnet) | $40 |
| **SageMaker - Recommendations** | ML model for product suggestions | Real-time endpoint, ~10,000 predictions/month | $30 |
| **Textract + Comprehend** | Document verification & extraction | ~500 documents/month processed | $65 |
| **GPU Compute (optional)** | GPU for custom models if needed | 1 × g4dn.xlarge (part-time, ~50 hrs/month) | $90 |
| **OpenSearch Vector Engine** | Vector search for AI embeddings | Included in existing OpenSearch cluster | $20 |
| **SUBTOTAL (AI Features)** | | | **$245/month** |
| | | | |
| **TOTAL (Current)** | | | **$391.30/month** |
| **TOTAL (with AI)** | | | **$636.30/month** |
| **ANNUAL (Current)** | | | **$4,695.60/year** |
| **ANNUAL (with AI)** | | | **$7,635.60/year** |

*Note: Pods run on the EC2 worker nodes already paid for above

---

## Side-by-Side Comparison for 50 - 200 Users

### Current Configuration (No AI)

| Cost Category | GCP | Azure | AWS |
|--------------|-----|-------|-----|
| **Monthly Total** | $607.50 | $677.00 | $391.30 |
| **Annual Total** | $7,290 | $8,124 | $4,696 |
| **Cost per User/Month** | $12.15 | $13.54 | $7.83 |

### With AI Features Enabled

| Cost Category | GCP | Azure | AWS |
|--------------|-----|-------|-----|
| **Monthly Total** | $922.50 | $1,032.00 | $636.30 |
| **Annual Total** | $11,070 | $12,384 | $7,636 |
| **Cost per User/Month** | $18.45 | $20.64 | $12.73 |
| **AI Cost Addition** | +$315/mo | +$355/mo | +$245/mo |
