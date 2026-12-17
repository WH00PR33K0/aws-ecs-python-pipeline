# AWS ECS Python Pipeline: Automated GitOps CI/CD Deployment

A production-ready CloudOps CI/CD pipeline designed to build, containerize, and deploy a Python FastAPI microservice onto **AWS Fargate** with zero manual intervention. This project uses **Infrastructure as Code (IaC)** to provision the cluster environment and **GitHub Actions** with **OpenID Connect (OIDC)** for secure, keyless continuous delivery.

## 🛠️ Architecture & Tech Stack

* **Cloud Provider:** Amazon Web Services (ECS Fargate, Amazon ECR, IAM, STS)
* **Infrastructure as Code:** Terraform (`ecs.tf` with locked provider dependencies)
* **Application & Runtime:** Python 3 (FastAPI) & Docker (`Dockerfile`)
* **CI/CD & Security:** GitHub Actions (`deploy.yml`) with OIDC Keyless Authentication

## 🚀 How It Works (The Deployment Lifecycle)

1. **Keyless Authentication & Pre-Flight Checks:** On every push to `main`, GitHub Actions validates the target IAM role secret, assumes an AWS IAM role via **OIDC** (eliminating static AWS access keys), and verifies the session using `aws sts get-caller-identity`.
2. **Container Build & Registry Push:** Authenticates with **Amazon ECR**, packages the Python FastAPI microservice into a Docker container image, and pushes it to the private ECR repository (`aws-ecs-python-pipeline`).
3. **Dynamic Task Rendering & Fargate Rollout:** Pulls the active ECS task definition (`cloudops-app-task-tf`), injects the newly built ECR image URI, and deploys the updated task to the **AWS Fargate** service (`cloudops-web-service-tf`), waiting for full service stability before marking the build complete.

## 📈 Engineering Problem-Solving Showcase

Managing automated cloud deployments requires eliminating long-lived credentials, preventing silent configuration failures, and keeping repository size lightweight.

* **The Fix:** Replaced static IAM access keys with short-lived **OIDC federation**, added an explicit secret-validation step before AWS execution, and configured `.gitignore` alongside `.terraform.lock.hcl` to exclude bulky local Terraform provider binaries while keeping dependency versions deterministic.
* **The Result:** Achieved a secure, zero-trust, single-push GitOps pipeline that automatically verifies health and stability on AWS Fargate.
