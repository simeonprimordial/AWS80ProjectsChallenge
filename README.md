<h1 align="center">AWS 80 Projects Challenge</h1>

<p align="center">
  <strong>A structured cloud engineering portfolio built through 80 hands-on AWS projects.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Completed-10%20of%2080-success" alt="10 of 80 projects completed">
  <img src="https://img.shields.io/badge/Latest%20Project-Multi--Environment%20Jamstack-blue" alt="Latest project: Multi-Environment Jamstack Delivery Platform">
  <img src="https://img.shields.io/badge/Cloud-AWS-FF9900?logo=amazonaws&logoColor=white" alt="AWS">
  <img src="https://img.shields.io/badge/IaC-Terraform%20%7C%20AWS%20SAM-7B42BC" alt="Terraform and AWS SAM">
  <img src="https://img.shields.io/badge/Containers-Docker-2496ED?logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/Automation-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white" alt="GitHub Actions">
</p>

---

## Overview

This repository is the central index for my **80-project AWS cloud infrastructure challenge**.

Each project is developed in its own GitHub repository and connected here as a **Git submodule**. This keeps every implementation independently documented while providing one place to review my progression across:

- AWS architecture and networking
- Infrastructure as Code
- Linux and compute administration
- Containers and application delivery
- High availability and Auto Scaling
- Serverless systems
- CI/CD and deployment automation
- Identity, security, and secret management
- Observability, reliability, and disaster recovery
- Multi-environment release management

The objective is not simply to deploy AWS services. Each project is designed around an operational or business requirement and documents the architecture, implementation choices, validation process, security considerations, troubleshooting, and lessons learned.

---

## Progress

**Completed:** 10 projects  
**In progress:** Project 11 — Managed Container Delivery  
**Remaining:** 70 projects

```text
Progress: [##########......................................................................] 10 / 80
```

---

## Project Index

| # | Status | Project | Engineering outcome | Core technologies |
|---:|:---:|---|---|---|
| 1 | ✅ | [Static Website with CloudFront](https://github.com/simeonprimordial/aws-static-website-cloudfront) | Hosted static content in Amazon S3 and delivered it through CloudFront for improved availability and global distribution. | S3, CloudFront, IAM |
| 2 | ✅ | [WordPress on Amazon Lightsail](https://github.com/simeonprimordial/aws-wordpress-lightsail) | Deployed and administered a WordPress workload using a simplified AWS virtual server platform. | Lightsail, WordPress, Linux, DNS |
| 3 | ✅ | [EC2 Apache Web Server](https://github.com/simeonprimordial/aws-ec2-apache-webserver) | Provisioned an EC2 instance, configured network access, and automated Apache installation and website delivery. | EC2, Security Groups, Linux, Apache |
| 4 | ✅ | [Highly Available Web Application with Terraform](https://github.com/simeonprimordial/highly-available-web-app-terraform) | Replaced single-instance architecture with repeatable infrastructure using an ALB, Launch Template, and Auto Scaling Group. | Terraform, EC2, ALB, Auto Scaling |
| 5 | ✅ | [FinTrust NLB Docker Service](https://github.com/simeonprimordial/fintrust-nlb-docker) | Deployed a containerized Flask service behind a Network Load Balancer with automated instance replacement and scaling. | Docker, Terraform, NLB, Auto Scaling, Flask |
| 6 | ✅ | [FinTrust Customer Portal](https://github.com/simeonprimordial/fintrust-customer-portal) | Built a production-oriented three-tier application with private compute and database layers, container delivery, load balancing, and managed secrets. | Terraform, Docker, ECR, ALB, Auto Scaling, RDS, Secrets Manager |
| 7 | ✅ | [NovaTech Serverless Website](https://github.com/simeonprimordial/novatech-serverless-website) | Automated secure static-site delivery using a private S3 origin, CloudFront OAC, GitHub Actions, and passwordless AWS authentication through OIDC. | S3, CloudFront, OAC, IAM, GitHub Actions, OIDC |
| 8 | ✅ | [CloudDesk Multi-Tenant SaaS](https://github.com/simeonprimordial/clouddesk-multi-tenant-saas) | Built a serverless multi-tenant SaaS backend with Cognito authentication, tenant-scoped RBAC, private PostgreSQL connectivity, secure secret retrieval, automated testing, OIDC deployment, and CloudWatch observability. | AWS SAM, Lambda, API Gateway, Cognito, RDS PostgreSQL, Secrets Manager, GitHub Actions, OIDC, CloudWatch |
| 9 | ✅ | [OpsChecklist PWA Delivery](https://github.com/simeonprimordial/opschecklist-amplify-pwa) | Built and deployed a lightweight operational checklist PWA with offline support, browser persistence, release versioning, rollback validation, and GitHub-connected AWS Amplify CI/CD. | React, Vite, PWA, Service Worker, localStorage, AWS Amplify, GitHub |
| 10 | ✅ | [Multi-Environment Jamstack Delivery Platform](https://github.com/simeonprimordial/jamstack-multi-env-amplify) | Implemented controlled frontend delivery across Preview, Staging, and Production with branch-based environments, Pull Request previews, environment-specific configuration, and promotion workflow. | AWS Amplify, GitHub, Vite, JavaScript, CI/CD |
| 11 | 🚧 | [Managed Container Delivery](https://github.com/simeonprimordial/managed-container-delivery) | Started locally. Work is underway on managed container delivery and has not yet been pushed to the project repository. | Containers, AWS |

> **Status legend:** ✅ Completed · 🚧 In progress · ⬜ Planned

---

## What the Projects Demonstrate

### Architecture

- Selecting services based on workload and business requirements
- Designing for availability, scalability, and failure recovery
- Separating public, application, identity, and database responsibilities
- Designing tenant-aware application and authorization boundaries
- Designing controlled release environments
- Documenting data flow and deployment workflows with diagrams

### Infrastructure as Code

- Reusable Terraform configuration
- Serverless Infrastructure as Code with AWS SAM and CloudFormation
- Variables, parameters, outputs, data sources, and resource dependencies
- Repeatable infrastructure deployment and teardown
- Infrastructure validation before deployment

### Security

- Least-privilege IAM roles and policies
- Private S3 origins through CloudFront Origin Access Control
- Private application and database networking
- API Gateway JWT authorization with Amazon Cognito
- Tenant-scoped role-based access control
- GitHub OIDC instead of long-lived AWS access keys
- AWS Secrets Manager for application and database credentials

### Delivery and Operations

- Docker image build and deployment
- Amazon ECR integration
- GitHub Actions CI/CD
- GitHub-connected AWS Amplify deployments
- Pull Request preview environments
- Staging and Production separation
- Automated linting, tests, coverage checks, and infrastructure validation
- Load-balancer health checks
- Auto Scaling and unhealthy-instance replacement
- Structured CloudWatch logging, alarms, SNS notifications, and dashboards
- Troubleshooting documentation and architecture decision records

---

## Repository Model

This is a **portfolio index repository**. The project directories are Git submodules rather than copied source-code folders.

```text
AWS80ProjectsChallenge/
├── aws-static-website-cloudfront/
├── aws-wordpress-lightsail/
├── aws-ec2-apache-webserver/
├── highly-available-web-app-terraform/
├── fintrust-nlb-docker/
├── fintrust-customer-portal/
├── novatech-serverless-website/
├── clouddesk-multi-tenant-saas/
├── opschecklist-amplify-pwa/
├── jamstack-multi-env-amplify/
├── .gitmodules
├── LICENSE
└── README.md
```

Each submodule points to the corresponding standalone project repository, where the complete source code, diagrams, screenshots, decisions, and troubleshooting notes are maintained.

---

## Clone the Complete Portfolio

Clone the index and initialize every project submodule:

```bash
git clone --recurse-submodules https://github.com/simeonprimordial/AWS80ProjectsChallenge.git
cd AWS80ProjectsChallenge
```

When the repository was cloned without `--recurse-submodules`, initialize the projects afterward:

```bash
git submodule update --init --recursive
```

Pull the latest commits recorded by the portfolio repository:

```bash
git pull
git submodule update --init --recursive
```

To fetch newer commits from each submodule's tracked remote branch for review:

```bash
git submodule update --remote --recursive
```

> Updating a submodule locally does not automatically update this index. The new submodule commit must also be committed in the parent repository.

---

## Project Documentation Standard

As the challenge progresses, each substantial project aims to include:

- A clear business problem and solution overview
- Architecture, deployment, and request-flow diagrams
- Repository structure and deployment instructions
- Security, performance, and cost considerations
- Validation evidence
- Architecture decision records
- Monitoring and troubleshooting guidance
- Lessons learned and future improvements

Projects may differ in depth depending on their scope, but the standard becomes more rigorous as the portfolio advances.

---

## Current Focus

Project 10, **Multi-Environment Jamstack Delivery Platform**, is complete. It extends the portfolio's frontend deployment work from a simple GitHub-to-Amplify production flow into controlled **Preview → Staging → Production** delivery with environment isolation and promotion rules.

Project 11, **Managed Container Delivery** ([managed-container-delivery](https://github.com/simeonprimordial/managed-container-delivery)), is in progress. Work has started locally and has not yet been pushed to GitHub.

Broader portfolio areas include:

- Observability with CloudWatch, Prometheus, and Grafana
- Configuration management and automation
- ECS and Kubernetes workloads
- Secure multi-environment CI/CD
- Event-driven and data-processing systems
- Backup, disaster recovery, and cross-region architectures
- Cloud security and compliance controls

---

## Portfolio Links

- [GitHub Profile](https://github.com/simeonprimordial)
- [Cloud Portfolio Website](https://simeonprimordial.github.io/SimeonOnTheCloudSpace/)
- [LinkedIn](https://www.linkedin.com/in/simeon-siaka-8a8367312/)

---

## License

This index repository is licensed under the [MIT License](LICENSE). Individual project repositories may include their own license and usage conditions.
