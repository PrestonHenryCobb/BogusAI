# CLAUDE.md — BogusAI Cloud & DevSecOps Migration Guide

## 1. Project Context & Developer Profile
- **Repository:** `PrestonHenryCobb/BogusAI` (Python 3.12, Streamlit, scikit-learn, React/WebGL2 background).
- **Current State:** Single-container Streamlit app configured for Render (`render.yaml`), with `models/model.joblib` and `models/SHA256SUMS` committed directly to Git. Includes strong baseline security hygiene: input length caps, Unicode normalization, HTML-escaping tests, no-logging privacy guarantee, and SHA-256 model integrity checks (`src/model/verify_models.py`).
- **Developer Background & Goals:**
  - Holds **CompTIA Security+**; has hands-on **Docker** and **Kubernetes** fundamentals; building toward **CKAD/CKA** and **DevSecOps / Cloud Security / Platform Engineering** roles (targeting enterprise cloud teams like Cargill's Atlanta hub and future cleared cloud work).
  - Currently studying for the **AWS Certified Solutions Architect – Associate (`SAA-C03`)** exam while balancing work and Computer Science college coursework.
- **Primary Objective:** Incrementally re-architect `BogusAI` into a production-grade, cost-controlled **AWS Cloud & DevSecOps** portfolio project synchronized with `SAA-C03` study domains.

---

## 2. AI Collaboration Rules (Strict Guardrails for Claude Code)
1. **Tutor & Copilot Mode (70/30 Rule):** Do NOT generate the entire cloud migration in one session. Act as a Senior Cloud & DevSecOps Architect mentoring a junior engineer.
2. **Small, Atomic Commits Only:** Work strictly **one milestone and one Git branch at a time**. Never modify unrelated files or jump ahead to future phases unless explicitly instructed.
3. **Explain the "Why" for `SAA-C03`:** Whenever introducing an AWS resource, IAM policy, VPC rule, or security control, briefly explain:
   - What problem it solves in `BogusAI`.
   - How it maps to `SAA-C03` exam concepts (e.g., least privilege, high availability, VPC endpoints vs. NAT Gateways).
4. **Hands-On Verification First:** Before moving to the next commit, provide exact local or CLI verification commands (`docker build`, `pytest`/`unittest`, `trivy`, `terraform plan`, `checkov`) and wait for confirmation that they pass.
5. **Preserve Existing Guarantees:** Never break `BogusAI`'s core privacy rule—user-pasted job postings or recruiter messages must **never** be logged to CloudWatch, S3, or any external telemetry.

---

## 3. Target AWS Architecture (`SAA-C03` Aligned)
- **Compute:** **Amazon ECS on Fargate** running the containerized Streamlit app inside **private subnets across 2 Availability Zones** (no EC2 OS patching; demonstrates multi-AZ High Availability).
- **Networking & Edge:**
  - Custom **VPC** (`10.0.0.0/16`) with 2 public subnets and 2 private subnets.
  - **Application Load Balancer (ALB)** in public subnets routing HTTPS/HTTP traffic to private ECS tasks.
  - **AWS WAF** attached to the ALB with rate-limiting and managed rule groups to reinforce existing app-level input caps.
  - **S3 Gateway VPC Endpoint** (free) so private ECS tasks pull model artifacts from S3 without needing an expensive NAT Gateway.
- **Model Storage & Supply-Chain Integrity:**
  - Remove `models/model.joblib` from future Docker images; store versioned model artifacts and `SHA256SUMS` in a private **Amazon S3 bucket** with **SSE-KMS** encryption and Block Public Access enabled.
  - Attach a least-privilege **IAM Task Role** (`s3:GetObject` scoped strictly to the model bucket ARN + `kms:Decrypt`) so the container fetches and verifies the SHA-256 checksum on startup via `boto3`—**zero hardcoded AWS credentials**.
- **Container Registry & CI/CD Security:**
  - **Amazon ECR** private repository with **scan-on-push** enabled.
  - **GitHub Actions** authenticating via **GitHub OIDC** (`aws-actions/configure-aws-credentials`)—no long-lived `AWS_ACCESS_KEY_ID` secrets.
  - Automated security gates: Python unit tests, **Trivy** (dependency + container image CVE scan), and **Checkov** (Terraform IaC static security scan).
- **Observability:** **Amazon CloudWatch** container logs and health checks (`/healthz` or Streamlit health endpoint) configured to capture operational telemetry only (no user text payloads).

---

## 4. Cost-Control Non-Negotiables ($0–$5/Month Target)
- Always design Terraform infrastructure in `infra/` so it can be cleanly spun up for testing and torn down immediately via **`terraform destroy`**.
- **Avoid always-on NAT Gateways** (~$32/month idle cost); use VPC Endpoints (S3 Gateway Endpoint) or temporary public subnet task assignment with strict Security Groups during active lab tests.
- Configure S3 Lifecycle rules to expire old non-current model versions and set short CloudWatch Log Group retention (e.g., `7` or `14` days).

---

## 5. Incremental Build Roadmap & Commit Plan

### Phase 1: Containerization & Hardening (`SAA-C03`: Compute & Containers)
- **Branch 1 (`feat/hardened-dockerfile`):**
  - Create a multi-stage `Dockerfile` based on `python:3.12-slim`.
  - Install only production dependencies (`requirements.txt`, excluding `requirements-bert.txt` unless explicitly enabled).
  - Run Streamlit as a **non-root user** (`appuser`), expose port `8501`, and add a Docker `HEALTHCHECK`.
  - Verify `python tests/app_smoke.py` and existing `unittest` suites pass inside the built image.
- **Branch 2 (`feat/local-compose-hardening`):**
  - Add `.dockerignore` (excluding `.git`, `data/raw`, `docs`, local virtualenvs) and a `docker-compose.yml` for local parity testing with read-only filesystem flags where possible.

### Phase 2: S3 Model Decoupling & DevSecOps CI (`SAA-C03`: IAM, S3, KMS)
- **Branch 3 (`feat/s3-model-loader`):**
  - Add `boto3` to `requirements.txt`.
  - Update startup logic (`src/model/loader.py` or entrypoint script) to support `MODEL_SOURCE=s3` (fetching `model.joblib` and `SHA256SUMS` from `S3_MODEL_BUCKET` into `/tmp` and running `python -m src.model.verify_models` before Streamlit boots) while keeping `MODEL_SOURCE=local` as the fallback for offline tests.
  - Add unit tests mocking `boto3` (`unittest.mock`) to verify checksum failure aborts startup.
- **Branch 4 (`ci/devsecops-pipeline`):**
  - Create `.github/workflows/devsecops.yml` triggered on pull requests and pushes to `main`:
    1. Run `python -m unittest` suite and `tests/app_smoke.py`.
    2. Build Docker image and run **Trivy** vulnerability scanner (fail on `CRITICAL`/`HIGH` unfixed CVEs).
    3. On `main` merge (when AWS OIDC role secret is configured), authenticate via **GitHub OIDC** and push tagged image to **Amazon ECR**.

### Phase 3: Terraform Infrastructure as Code (`SAA-C03`: VPC, ECS Fargate, ALB, WAF)
- **Branch 5 (`infra/vpc-and-s3`):**
  - Initialize `infra/` with `versions.tf`, `variables.tf`, `network.tf` (2-AZ VPC, public/private subnets, S3 Gateway Endpoint), and `storage.tf` (KMS-encrypted S3 bucket for `BogusAI` models + ECR repository).
  - Add **Checkov** IaC scanning step to `.github/workflows/devsecops.yml`.
- **Branch 6 (`infra/ecs-alb-waf`):**
  - Add `iam.tf` (ECS Execution Role + least-privilege Task Role for S3/KMS + GitHub OIDC deploy role).
  - Add `ecs.tf` and `alb.tf` (ECS Cluster, Fargate Task Definition, private-subnet Service, ALB in public subnets, Security Groups allowing traffic *only* from ALB to ECS on port `8501`, and **AWS WAF** Web ACL with rate-based rule).
  - Test full `terraform apply`, verify live endpoint + health checks, then run `terraform destroy`.

### Phase 4: Architecture Docs & Portfolio Polish (`SAA-C03`: Cost & Well-Architected Review)
- **Branch 7 (`docs/aws-architecture`):**
  - Add `docs/ARCHITECTURE.md` containing a Mermaid architecture diagram, threat model / security controls summary, `SAA-C03` design trade-offs (e.g., Fargate vs. EC2, S3 Gateway Endpoint vs. NAT Gateway), and step-by-step `terraform apply` / `destroy` runbook.

---

## 6. How to Begin Every Session
When I start a session with you (Claude Code):
1. Check `git status` and `git branch` to see which phase/branch we are currently on.
2. Ask me which `SAA-C03` topic I just studied or which single branch/commit from Section 5 we are tackling today.
3. Propose the exact file changes for **only that step**, explain the security/architecture reasoning, and wait for my approval before writing code.
