AI Control Plane — Deployment & Run Guide

Overview / Use Case

AI Control Plane converts Jira tickets into governed, policy-constrained runbooks and executes them via Rundeck. It uses an LLM as a planner (not executor) and enforces command whitelists and validation. Typical uses:

- Turn a Jira issue into a tested, validated deployment runbook
- Generate test cases and success criteria before execution
- Import runbooks into Rundeck and run deterministic automation
- Provide an interactive Streamlit UI for runbook generation and review

This document explains how to run the project locally, run it in Docker, and deploy a minimal footprint to AWS (EC2). It also covers secrets handling and Jira authorization troubleshooting.

---

Repository entry points

- `main.py` — interactive CLI (full import + execute Rundeck flow)
- `streamlit_app.py` — web UI for discovery, test-case generation, runbook creation, and recommendation (Rundeck execution section currently commented out in UI)
- `api.py` — FastAPI endpoints for programmatic use
- `services/` — core integrations (Jira, LLM, Rundeck, exporters)
- `Dockerfile.streamlit` — container recipe to run the Streamlit app
- `docker-compose.yml` — optional local compose including Rundeck + Postgres + app

---

Quick local run (assumes deps installed)

1. Activate your Python environment (if any):

source venv/bin/activate

2. Prepare `.env` in project root with at least:

JIRA_BASE_URL=...
JIRA_EMAIL=...
JIRA_API_TOKEN=...
RUNDECK_BASE_URL=...
RUNDECK_API_TOKEN=...
RUNDECK_PROJECT=...
GROQ_API_KEY=...   # or use local LLM
GROQ_BASE_URL=...
GROQ_MODEL=...
# Optional local LLM backend:
# LLM_BACKEND=llama_cpp
# LLAMA_MODEL_PATH=/app/models/your-model.bin

3. CLI mode (recommended for full Rundeck import+execute):

python main.py

4. Streamlit UI (web):

streamlit run streamlit_app.py

5. FastAPI (programmatic):

uvicorn api:app --reload

---

Run with Docker (single host)

The repo includes `Dockerfile.streamlit`. Build and run locally:

# build
docker build -f Dockerfile.streamlit -t ai-control-plane-app .

# run (using your .env)
docker run --rm -p 8501:8501 --env-file .env ai-control-plane-app

Or use `docker-compose` to start Rundeck + Postgres + app (compose file contains an `app` service):

docker-compose up --build

If you see errors about `streamlit` missing, ensure `streamlit` is listed in `requirements.txt` and rebuild the image.

---

Minimal AWS deployment (EC2 + Docker)

This path is the fastest to get the app running in AWS with secrets stored locally on the instance.

1) Choose instance type:
- No model: t3.medium (test)
- Local LLM (7B quantized): >= m5.2xlarge (32 GB RAM)
- GPU inference: g4dn.xlarge or larger

2) Security group rules (minimum):
- SSH (22) from your IP
- Streamlit (8501) from your IP (or 0.0.0.0/0 if public)

3) Use this user-data to bootstrap the server (example). Save as user-data.txt and pass to EC2 on launch.

#!/bin/bash
set -e
cd /home/ubuntu

# install tools
apt-get update -y
apt-get install -y apt-transport-https ca-certificates curl gnupg lsb-release git python3-pip

# install Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sh get-docker.sh
usermod -aG docker ubuntu

# install docker-compose
pip3 install docker-compose

# clone repo (replace URL if private or use scp)
git clone https://github.com/youruser/ai-control-plane.git app || true
cd app

# create placeholder .env (overwrite via scp/ssh later)
cat > .env <<'EOF'
# Fill with real secrets after boot
JIRA_BASE_URL=
JIRA_EMAIL=
JIRA_API_TOKEN=
RUNDECK_BASE_URL=http://localhost:8090
RUNDECK_API_TOKEN=
RUNDECK_PROJECT=ms-runbook
GROQ_API_KEY=
GROQ_BASE_URL=https://api.openai.com/v1/chat/completions
GROQ_MODEL=gpt-5.2
EOF

chmod 600 .env

# build & start app service only
docker-compose build app || true
docker-compose up -d app || true

systemctl enable docker

4) After boot, SSH in and replace `.env` with real secrets (securely). Then restart containers:

docker-compose up -d --build app

5) (Optional) If using local LLM models, upload model file (SCP or S3->download) to /home/ubuntu/app/models and set LLM_BACKEND=llama_cpp and LLAMA_MODEL_PATH in `.env`.

---

Push to ECR & run on ECS Fargate (short summary)

1. Build and tag image for ECR.
2. Create ECR repo and push image.
3. Create ECS task definition referencing the ECR image, mount environment variables via Secrets Manager or SSM.
4. Create ECS service with Fargate launch type and attach to an ALB (optional/public access).

If you want a ready CloudFormation or Terraform snippet for this flow, ask and I will generate it.

---

Secrets handling (minimal approach you requested)

- For minimal infra we store secrets in the instance's `.env` file with strict permissions (chmod 600 .env).
- Ensure the EC2 security group only allows access from trusted IPs.
- For slightly better security, store secrets in AWS SSM Parameter Store or Secrets Manager and fetch them in a short bootstrap step.

Example to pull a secret from SSM into `.env` (run on instance):

aws ssm get-parameter --name "/ai-control-plane/JIRA_API_TOKEN" --with-decryption --query Parameter.Value --output text > /home/ubuntu/app/.env
chmod 600 /home/ubuntu/app/.env

---

Jira authorization troubleshooting

- Use Atlassian API token with JIRA_EMAIL (the email used to create the API token).
- Test from the instance:

curl -u "you@example.com:YOUR_API_TOKEN" "https://your-domain.atlassian.net/rest/api/3/issue/DEV-1"

- 200 = token valid. 401/403 = token invalid or account lacks permission. If your Jira tenant has IP allowlisting, add the EC2/NAT IP.

---

LLM/backends options

- Remote API (Groq/OpenAI/HF): simple, requires API key and network access.
- Local free model (llama.cpp via `llama-cpp-python`): offline, private, slower on CPU but no subscription.
  - If using local models, ensure model binary is available to the container (S3 download or EFS mount).
  - Instance sizing: 7B quantized model needs ~32 GB RAM; larger models require more.

---

Monitoring & Logs

- For EC2: run docker logs -f ai-control-plane-app and configure CloudWatch agent to ship logs.
- For ECS: use CloudWatch Logs via task definition log driver.

---

Security checklist before sharing externally

- Remove hard-coded tokens from the repo (ensure `.env` is in `.gitignore`).
- Use HTTPS/ALB in front of Streamlit if exposing publicly.
- Rotate Jira and Rundeck tokens, avoid long-lived tokens in source control.

---

Useful commands summary

- Build local Docker image:
docker build -f Dockerfile.streamlit -t ai-control-plane-app .

- Run locally with `.env`:
docker run --rm -p 8501:8501 --env-file .env ai-control-plane-app

- Start full compose stack:
docker-compose up --build

- Push image to ECR (short):
# create repo
aws ecr create-repository --repository-name ai-control-plane-app
# login & push
aws ecr get-login-password | docker login --username AWS --password-stdin <account>.dkr.ecr.<region>.amazonaws.com
docker tag ai-control-plane-app:latest <account>.dkr.ecr.<region>.amazonaws.com/ai-control-plane-app:latest
docker push <account>.dkr.ecr.<region>.amazonaws.com/ai-control-plane-app:latest

---

Appendix — checklist for team handoff

1. Repo cloned to server or image pushed to ECR
2. `.env` created on server with Jira/Rundeck/LLM secrets
3. Docker or ECS task configured to use image and env
4. Ports/security groups verified
5. Jira token tested via `curl`
6. If using local LLM, model binary placed and `LLM_BACKEND` set

---

If you want, I can:

- Produce a one-page PDF export of this doc.
- Generate an EC2 user-data file pre-filled with your repo URL and instance-type.
- Produce Terraform or CloudFormation skeleton for ECS Fargate with Secrets Manager integration.

Tell me which of those you want next.
