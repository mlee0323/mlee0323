# Minseok Lee (mlee0323)

Cloud / DevOps-focused engineer building production-style architectures with **AWS, EKS, and Terraform**.  
Currently leading a team project focused on **high-traffic EKS architecture** and **multi-region disaster recovery (DR)**.

- 🌐 Portfolio: https://minseok.cloud
- ✍️ Blog: https://mlee0323.github.io/
- 💼 LinkedIn: https://www.linkedin.com/in/minseok-lee-1540992a9
- 📍 Seoul, South Korea

---

## What I’m focused on
- **High-traffic architecture**: autoscaling, caching, queue-based buffering, bottleneck analysis
- **Kubernetes on AWS**: EKS design, workload isolation, rollout strategies
- **Infrastructure as Code**: Terraform modules, remote state, repeatable environments
- **Reliability & DR**: multi-AZ design, multi-region failover planning, RTO/RPO thinking
- **Security basics**: least-privilege IAM, secrets management, network segmentation

---

## Featured projects

### 🔥 High-Traffic Multi-Region EKS + DR (In Progress)
**Mission:** design a scalable EKS architecture that can handle burst traffic and recover from regional failure.  
**Stack:** AWS (EKS/VPC/IAM/ALB/RDS/S3/CloudFront/Route53), Terraform, Kubernetes, GitHub Actions  
**Highlights (planned):**
- Terraform-provisioned VPC + EKS with private subnets and least-privilege IAM
- Autoscaling validation under load spikes (load testing + metrics)
- Multi-region DR strategy (failover routing + replicated data where applicable)
- CI/CD automation for container build + deployment

> Repo link will be added once the initial infrastructure baseline is complete.

---

### ✅ Upbit Clone Hybrid-Cloud Project (Kubernetes)
A hybrid Kubernetes cluster built by connecting a laptop + desktop using **Tailscale VPN**, deployed with Kubernetes YAML and automation scripts.  
- Kubernetes manifests (`k8s/`), deployment script, and Docker compose path
- Focused on practical ops: repeatable deploys, environment config separation  
➡️ https://github.com/mlee0323/upbit-clone

---

### ✅ DevOps Engineer Portfolio (AWS S3 + CloudFront)
Portfolio site designed for fast static hosting and easy AWS delivery.  
- Static export, deploy automation, CloudFront cache invalidation  
➡️ https://github.com/mlee0323/portfolio

---

## Tech stack
**Cloud / IaC**
- AWS (EKS, VPC, IAM, ALB, RDS, S3, CloudFront, Route53)
- Terraform

**Containers / DevOps**
- Kubernetes, Docker
- CI/CD (GitHub Actions)
- Linux

**Programming**
- Java, TypeScript/JavaScript, Python

---

## Communication
- TOEIC 900+ / OPIc IH
- Professional experience working in an English-speaking office environment (customer support & email communication)

---

## Notes
I care about **clear docs and reproducible infrastructure**:
- Architecture diagrams
- Explicit trade-offs
- Runbooks for failure scenarios
- Measured results (load tests, scaling behavior, recovery steps)

If you're reviewing my work, start with the pinned repos above.
