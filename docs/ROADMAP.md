# Master Guide: Cloud, DevSecOps & BogusAI Migration Roadmap

## 1. Career & Certification Strategy Overview

### Plain Language Summary
Right now, you already have a strong cybersecurity foundation (**CompTIA Security+**) and experience with **Linux, Python, Docker, and Kubernetes**. Instead of collecting random entry-level certificates, your next step is proving you can **build, secure, and automate cloud infrastructure**. That combination qualifies you for enterprise tech roles (like **Cargill's Atlanta hub**), stepping-stone **Cloud Security / Platform Engineering** roles, and eventually **overseas (OCONUS) defense contracting**.

### Technical & Strategic Summary
- **Primary Anchor Certification:** **AWS Certified Solutions Architect – Associate (`SAA-C03`)**. Skip `CLF-C02` (Cloud Practitioner); `SAA-C03` establishes core architectural competency across VPC networking, IAM least-privilege policies, compute/container orchestration, storage, and cost optimization.
- **Role-Aligned Progression:**
  1. **Immediate Target:** `SAA-C03` + **CKAD / CKA** (validating cloud architecture + Kubernetes orchestration).
  2. **Enterprise Commercial Track (e.g., Cargill Atlanta):** Pair `SAA-C03` with **Terraform (IaC)**, **Python**, and **CI/CD security pipelines**—or follow up with **AWS Certified Security – Specialty (`SCS-C02`)** for IAM/SASE/Cloud Security teams, or **Developer Associate (`DVA-C03`)** for Platform/SWE teams.
  3. **Long-Term Overseas Contracting Track (OCONUS):** Security+ already satisfies DoD 8570/8140 IAT Level II baseline requirements. Path: Land a **stateside cleared role** first (e.g., Georgia defense primes like Leidos, GDIT, CACI, or Booz Allen) to obtain an active **Secret or TS/SCI clearance**, build 2–5 years of hybrid cloud/ops depth, and transfer internally to an OCONUS billet (Europe, Japan, Korea, Middle East).
- **Leveraging Your Upcoming January 12 Role:**
  - Observe enterprise Identity & Access Management (IAM), SSO, and endpoint workflows in action.
  - Spot manual operational bottlenecks and build sanitized, non-proprietary side-project mirrors in Python/AWS.
  - Track measurable metrics (SLA adherence, incident troubleshooting, throughput) to translate floor/support work into engineering resume bullets.
  - Check internal portals immediately for tuition assistance or free learning subscriptions.

---

## 2. Step-by-Step: Getting Started Safely on AWS ($0–$5/Month Guardrails)

Before writing cloud code, lock down your AWS account so you never leak credentials or get hit with surprise bills.

### Step 1: Secure the Root User
- **Plain Language:** Your initial AWS email login is the master key to your account. Lock it with two-factor authentication and never use it for daily coding.
- **Technical Actions:**
  1. Sign in to the [AWS Management Console](https://amazon.com) as the **Root user**.
  2. Go to **Account Name (top-right) → Security credentials → Assign MFA device** and link an authenticator app.
  3. Verify **Access keys** under Root is completely empty (`0` keys).

### Step 2: Enable Billing Visibility & Set a $5 Budget Alarm
- **Plain Language:** Tell AWS to email you automatically if your spending ever approaches $5 so you can shut things down before paying real money.
- **Technical Actions:**
  1. As Root, go to **Account → IAM User and Role Access to Billing Information → Edit → Activate IAM Access**.
  2. Search **AWS Budgets → Create a budget → Monthly cost budget** set to **`$5.00` USD** (or **Zero spend budget** for $0.01 alerts).
  3. Add your email for alerts at **80% ($4.00)** and **100% ($5.00)**.

### Step 3: Create an Admin User via IAM Identity Center
- **Plain Language:** Create a separate daily login with temporary session tokens instead of permanent passwords or hardcoded secret keys.
- **Technical Actions:**
  1. Search **IAM Identity Center → Enable** in **`us-east-1` (N. Virginia)**.
  2. **Users → Add user** (`preston-admin`), accept the email invite, and enroll MFA.
  3. **Permission sets → Create permission set → `AdministratorAccess`**.
  4. **AWS accounts → Assign users or groups** → attach `preston-admin` with `AdministratorAccess`.

### Step 4: Connect Your Terminal via Temporary SSO
- **Plain Language:** Log into AWS from your command line using a temporary token that expires automatically after a few hours.
- **Technical Actions:**
  1. Install [AWS CLI v2](https://amazon.com) and run:
     ```bash
     aws configure sso
     ```
  2. Enter your `https://awsapps.com` portal URL, region `us-east-1`, and name the profile `bogusai-admin`.
  3. Verify authentication:
     ```bash
     aws sts get-caller-identity --profile bogusai-admin
     ```
  4. Refresh expired sessions anytime with `aws sso login --profile bogusai-admin`.

---

## 3. Incremental Build Roadmap: Turning `BogusAI` into an AWS DevSecOps Project

Instead of one massive commit, build **BogusAI** in small, atomic Git branches synchronized with your `SAA-C03` study modules. Apply the **70/30 Rule** (70% hands-on building/studying, 30% using Claude Code as a tutor/copilot via `CLAUDE.md`).

### Phase 1: Containerization & Hardening (`SAA-C03`: Compute & Containers)
- **Plain Language:** Package BogusAI into a clean, locked-down Docker container that runs without administrator privileges so a hacker cannot take over the underlying system if they find a bug.
- **Technical Implementation:**
  - **Branch 1 (`feat/hardened-dockerfile`):** Create a multi-stage `Dockerfile` (`python:3.12-slim`), install only `requirements.txt`, create a non-root user (`appuser`), expose port `8501`, and add a `HEALTHCHECK`. Verify `python tests/app_smoke.py` passes inside the container.
  - **Branch 2 (`feat/local-compose-hardening`):** Add `.dockerignore` and `docker-compose.yml` for local parity testing.

### Phase 2: Decoupling the ML Model & CI/CD Security (`SAA-C03`: IAM, S3, KMS)
- **Plain Language:** Take the trained AI model file out of your code image and store it in an encrypted AWS vault (S3). Set up an automated robot (GitHub Actions) that tests your code and scans for security flaws every time you push an update.
- **Technical Implementation:**
  - **Branch 3 (`feat/s3-model-loader`):** Add `boto3` to `requirements.txt`. Refactor startup so `MODEL_SOURCE=s3` downloads `model.joblib` and `SHA256SUMS` from a private S3 bucket and runs `python -m src.model.verify_models` before Streamlit starts (keeping `MODEL_SOURCE=local` for offline tests). Add mocked `boto3` unit tests.
  - **Branch 4 (`ci/devsecops-pipeline`):** Create `.github/workflows/devsecops.yml` to run unit tests, scan the Docker image with **Trivy** (blocking `CRITICAL`/`HIGH` CVEs), and push to **Amazon ECR** using passwordless **GitHub OIDC** authentication.

### Phase 3: Infrastructure as Code (`SAA-C03`: VPC Networking, ECS Fargate, ALB, WAF)
- **Plain Language:** Write code (Terraform) that builds your AWS network, firewall rules, and server cluster automatically—and destroys them with one command when you're done studying so your bill stays near $0.
- **Technical Implementation:**
  - **Branch 5 (`infra/vpc-and-s3`):** Create `infra/network.tf` (2-AZ VPC, public/private subnets, and a free **S3 Gateway VPC Endpoint** to avoid paying ~$32/month for a NAT Gateway) and `infra/storage.tf` (KMS-encrypted S3 bucket + ECR repo). Add **Checkov** IaC security scanning to GitHub Actions.
  - **Branch 6 (`infra/ecs-alb-waf`):** Create `infra/iam.tf` (least-privilege ECS Task Role), `infra/ecs.tf` (ECS Fargate service in private subnets), and `infra/alb.tf` (public Application Load Balancer + **AWS WAF** rate-limiting). Test `terraform apply`, verify live health checks, then run `terraform destroy`.

### Phase 4: Architecture Documentation (`SAA-C03`: Well-Architected Review)
- **Plain Language:** Draw a clear map of your cloud system and explain why you made each security and cost decision so recruiters and interviewers can see your thought process immediately.
- **Technical Implementation:**
  - **Branch 7 (`docs/aws-architecture`):** Create `docs/ARCHITECTURE.md` with a Mermaid system diagram, `SAA-C03` design trade-offs, privacy guarantees (zero user-input logging in CloudWatch), and a `terraform apply` / `destroy` runbook.

---

## 4. 100% Free Study & Tooling Resources

### Core `SAA-C03` Video & Official Curriculum (Free)
1. **AWS Skill Builder (Official):** Create a free account at [AWS Skill Builder](https://skillbuilder.aws/) and enroll in the free [Solutions Architect Exam Prep Plan](https://skillbuilder.aws/exam-prep/solutions-architect-associate) and [Exam Prep Standard Course](https://explore.skillbuilder.aws/learn/courses/14760/exam-prep-standard-course-aws-certified-solutions-architect-associate-saa-c03/lessons) to review official domain breakdowns and sample questions.
2. **freeCodeCamp Full Video Courses (YouTube):** Watch Andrew Brown's complete, zero-cost video curricula covering all `SAA-C03` services and hands-on follow-alongs via the [freeCodeCamp 50-Hour SAA-C03 Guide](https://www.freecodecamp.org/news/pass-the-aws-certified-solutions-architect-associate-certification/) or the [freeCodeCamp 10-Hour Core Architecture Course](https://www.freecodecamp.org/news/pass-the-aws-certified-solutions-architect-exam-with-this-free-10-hour-course/).
3. **Tutorials Dojo Cheat Sheets (Free Tier):** Use [Tutorials Dojo AWS Cheat Sheets](https://tutorialsdojo.com/aws-cheat-sheets/) for quick side-by-side service comparisons (e.g., Security Groups vs. NACLs, Gateway vs. Interface VPC Endpoints, S3 storage classes).

### Free Hands-On Labs & DevSecOps Tooling
1. **Terraform on AWS (Official Free Tutorials):** Follow the step-by-step CLI labs on [HashiCorp Developer: Get Started – AWS](https://developer.hashicorp.com/terraform/tutorials/aws-get-started) to practice initializing, planning, applying, and destroying real AWS resources.
