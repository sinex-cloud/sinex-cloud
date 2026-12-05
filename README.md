<div align="center">

# Ahmed Brini

**Software Engineering Student · Cloud & DevOps**

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=20&pause=1400&color=A78BFA&center=true&vCenter=true&width=760&height=40&lines=I+build+the+road+from+git+push+to+live+servers;Kubernetes+%C2%B7+Argo+CD+%C2%B7+Prometheus+on+Amazon+EKS;Terraform+%C2%B7+GitLab+CI%2FCD+%C2%B7+Trivy+on+Google+Cloud;Open+to+a+PFE+internship+from+January+2027" alt="I build the road from git push to live servers"/>

<br>

[![Portfolio](https://img.shields.io/badge/Portfolio-ahmedbrini.vercel.app-8B5CF6?style=for-the-badge&logo=vercel&logoColor=white&labelColor=0b0c1a)](https://ahmedbrini.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ahmed%20Brini-0A66C2?style=for-the-badge&labelColor=0b0c1a)](https://www.linkedin.com/in/ahmedbrini/)
[![GitLab](https://img.shields.io/badge/GitLab-brinidev-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white&labelColor=0b0c1a)](https://gitlab.com/brinidev)
[![Email](https://img.shields.io/badge/Email-Get%20in%20touch-EA4335?style=for-the-badge&logo=gmail&logoColor=white&labelColor=0b0c1a)](mailto:ahmed.brini@medtech.tn)

🟢 **Open to a capstone internship (PFE) starting January 2027, for 4 to 6 months, anywhere in the world.**

**Jump to:** [🧭 At a glance](#-at-a-glance) · [🧰 Stack](#-tech-stack) · [🚀 Projects](#-featured-projects) · [💼 Experience](#-experience) · [📫 Let's talk](#-lets-talk)

</div>

## 🧭 At a glance

**What I do**

I automate infrastructure and secure the delivery path on AWS and Google Cloud. On Amazon EKS, Argo CD deploys from Git and Prometheus decides whether each canary release is promoted or rolled back. On Google Cloud, Terraform provisions the infrastructure, Ansible configures it and GitLab CI/CD ships to it, while scanners catch leaked secrets, Terraform misconfigurations and vulnerable images before anything is deployed.

**Studying**

Final-year software engineering student at South Mediterranean University (MedTech) in Tunis, in the 5-year Engineering Degree program, graduating June 2027.

**Looking for**

A 4 to 6 month capstone internship (PFE) starting January 2027, anywhere in the world. I'm open to relocation.

**Languages**

English (fluent), French (intermediate), Arabic (native).

## 🧰 Tech stack

<div align="center">

<img src="https://skillicons.dev/icons?i=aws,kubernetes,docker,githubactions,prometheus,grafana,py,gcp,terraform,ansible,gitlab,fastapi,linux,git&perline=7&theme=dark" alt="AWS, Kubernetes, Docker, GitHub Actions, Prometheus, Grafana, Python, Google Cloud, Terraform, Ansible, GitLab, FastAPI, Linux, Git"/>

</div>

| | |
|---|---|
| **Cloud** | AWS, Amazon EKS, GCP, Cloud Run, BigQuery |
| **Infrastructure & automation** | Kubernetes, Docker, Helm, Terraform, Ansible, IaC |
| **CI/CD & GitOps** | GitHub Actions, GitLab CI/CD, Argo CD, Argo Rollouts |
| **Observability & performance** | Prometheus, Grafana, PromQL, SLOs, k6 |
| **Security & DevSecOps** | IAM, gitleaks, Checkov, Trivy, ansible-lint, Nikto, TLS, Policy as Code |
| **Programming & tools** | Python, FastAPI, Flask, Git, Linux, MLflow, GitHub Apps, REST APIs, LLM APIs |

## 🚀 Featured projects

### Kubernetes GitOps Platform on Amazon EKS

Every release ships from Git as a canary. Prometheus checks the canary pods every 30 seconds and promotes the release or rolls it back automatically against an SLO: 99% of requests succeed in under 300 ms. I built it on a local kind cluster, then ran it on Amazon EKS, where k6 load tests and failure drills measured how it behaves.

```mermaid
flowchart LR
    push["git push<br/>to main"]:::you --> ci["GitHub Actions<br/>test, build, push to GHCR"]:::ci --> cfg["Config repo<br/>new image tag"]:::reg --> argo["Argo CD<br/>syncs from Git"]:::ci --> canary["Canary<br/>20% then 50%"]:::cloud --> gate{"Prometheus gate<br/>errors under 2%<br/>p95 under 300 ms"}:::gate
    gate -->|"checks pass"| live["Promote<br/>to 100%"]:::live
    gate -->|"2 failed checks"| back["Abort<br/>back to stable"]:::bad

    classDef you fill:#1e1b3a,stroke:#a78bfa,color:#ede9fe
    classDef ci fill:#1f1f23,stroke:#e5e7eb,color:#f3f4f6
    classDef reg fill:#2a1f0f,stroke:#fbbf24,color:#fef3c7
    classDef cloud fill:#0f2a3d,stroke:#38bdf8,color:#e0f2fe
    classDef gate fill:#3a2a0f,stroke:#fb923c,color:#ffedd5
    classDef live fill:#132a1f,stroke:#4ade80,color:#dcfce7
    classDef bad fill:#3a1414,stroke:#f87171,color:#fee2e2
```

- Built a GitOps platform on Amazon EKS with Terraform, Argo CD and GitHub Actions, and rebuilt it from Git in about 22 minutes after destroying all 46 AWS resources (one manual certificate fix).
- Aborted a bad release automatically in 90 s under k6 load by gating each Argo Rollouts canary on Prometheus checks (error rate under 2%, p95 latency under 300 ms).
- Cut full rollback from 2 min 46 s to about 96 s by tracing rejected Ingress updates (x509 errors) to a load balancer webhook certificate that changed on every sync, and telling Argo CD to ignore it.
- Ran failure drills under load: a replacement pod was Ready 33 s after a node was terminated, and the autoscaler (HPA) scaled from 2 to 6 pods under a 6x traffic spike with 0 failed of 109,501 requests.

A good release still had 0.23% of requests fail as load balancer 503s in the minute of promotion, so it is not zero downtime yet. Every number, with its caveats, is in [docs/results.md](https://github.com/sinex-cloud/eks-gitops-platform/blob/main/docs/results.md).

[![eks-gitops-platform](https://img.shields.io/badge/eks--gitops--platform-Source-8B5CF6?style=for-the-badge&logo=github&logoColor=white&labelColor=0b0c1a)](https://github.com/sinex-cloud/eks-gitops-platform)
[![eks-gitops-platform-config](https://img.shields.io/badge/eks--gitops--platform--config-Argo%20CD%20config-14B8A6?style=for-the-badge&logo=github&logoColor=white&labelColor=0b0c1a)](https://github.com/sinex-cloud/eks-gitops-platform-config)

`eks-gitops-platform` holds the app, the CI pipeline, the Terraform code and the measured results. `eks-gitops-platform-config` holds the Helm chart and the per-environment values that Argo CD syncs.

### Secure CI/CD Delivery Pipeline on GCP

A push to `main` is tested, scanned for secrets, Terraform issues and image vulnerabilities, published to Docker Hub and, when the infrastructure is running, deployed to two Google Cloud VMs in under two minutes. The last full run with the VMs up, [pipeline #2911155655](https://gitlab.com/brinidev/gcp-delivery-pipeline/-/pipelines/2911155655), took 84 seconds end to end. The demo VMs are destroyed to avoid billing, so the deploy step is switched off.

```mermaid
flowchart LR
    push["git push<br/>to main"]:::you --> test["Lint and test"]:::ci --> sec["Secrets, Terraform and<br/>Ansible scans"]:::ci --> scan["Trivy image scan"]:::ci --> build["Build the image"]:::ci --> hub["Docker Hub<br/>tag = commit SHA"]:::reg --> deploy["Ansible deploy<br/>(off: VMs destroyed)"]:::ci --> live["2 GCP VMs<br/>health check 2 of 2"]:::live

    classDef you fill:#1e1b3a,stroke:#a78bfa,color:#ede9fe
    classDef ci fill:#2a1f0f,stroke:#fc6d26,color:#ffedd5
    classDef reg fill:#0f2a3d,stroke:#38bdf8,color:#e0f2fe
    classDef live fill:#132a1f,stroke:#4ade80,color:#dcfce7
```

- Automated delivery of a containerized FastAPI service to two GCP VMs with GitLab CI/CD: every push to `main` is tested, scanned, published to Docker Hub and deployed in under two minutes.
- Added security gates that fail the build on findings: gitleaks for secrets in the full git history, Checkov for Terraform, ansible-lint for playbooks and Trivy for the container image.
- Fixed the Checkov findings in the Terraform (Shielded VMs, project-wide SSH keys blocked), documented four accepted ones with reasons, and patched the image (no pip) to zero fixable high or critical vulnerabilities.
- Made deployments repeatable and safe to retry with idempotent Ansible roles that run the exact image tagged with the commit SHA and confirm each release with a health check.

[**Source on GitHub**](https://github.com/sinex-cloud/gcp-delivery-pipeline) · [**View on GitLab**](https://gitlab.com/brinidev/gcp-delivery-pipeline) · [**Pipeline history**](https://gitlab.com/brinidev/gcp-delivery-pipeline/-/pipelines) · [**Image on Docker Hub**](https://hub.docker.com/r/brinidev/gcp-delivery-pipeline)

### GCP Infrastructure Automation with Terraform

Every Terraform change is checked by code first, then approved by a human before anything is applied. A GitHub App triggers a Cloud Run service on every pull request, which runs plan and policy checks through Cloud Build and posts the result as a PR comment.

```mermaid
flowchart LR
    pr["Pull request"]:::you --> app["GitHub App<br/>webhook"]:::ci --> run["Cloud Run<br/>review service"]:::cloud --> cb["Cloud Build<br/>plan and policy checks"]:::cloud --> human{"Human<br/>approval"}:::gate --> apply["terraform apply"]:::live

    classDef you fill:#1e1b3a,stroke:#a78bfa,color:#ede9fe
    classDef ci fill:#1f1f23,stroke:#e5e7eb,color:#f3f4f6
    classDef cloud fill:#0f2a3d,stroke:#38bdf8,color:#e0f2fe
    classDef gate fill:#3a2a0f,stroke:#fbbf24,color:#fef3c7
    classDef live fill:#132a1f,stroke:#4ade80,color:#dcfce7
```

- Built an AI-assisted Terraform review: a GitHub App triggers a Cloud Run service on every pull request, Cloud Build runs the plan and policy checks that block risky changes such as `roles/owner` IAM grants, an LLM explains the plan in a PR comment, and a human approves before any apply.
- Packaged reusable Terraform modules (BigQuery, Cloud Storage, IAM, Cloud Run) versioned with Git tags, so a new dataset, bucket or IAM permission is a YAML edit.

[![infrastructure-terraform-gcp](https://img.shields.io/badge/infrastructure--terraform--gcp-Source-8B5CF6?style=for-the-badge&logo=github&logoColor=white&labelColor=0b0c1a)](https://github.com/sinex-cloud/infrastructure-terraform-gcp)
[![gcp-foundation-module](https://img.shields.io/badge/gcp--foundation--module-Modules-14B8A6?style=for-the-badge&logo=github&logoColor=white&labelColor=0b0c1a)](https://github.com/sinex-cloud/gcp-foundation-module)

`infrastructure-terraform-gcp` holds the review pipeline. `gcp-foundation-module` holds the reusable Terraform modules it builds on: BigQuery, Cloud Storage, IAM and Cloud Run agent hosting, versioned with Git tags so each component upgrades on its own.

### Everything else

| Project | What it does |
|---|---|
| **[personal-portfolio](https://github.com/sinex-cloud/personal-portfolio)** | My portfolio site at [ahmedbrini.vercel.app](https://ahmedbrini.vercel.app/). Plain HTML, CSS and JavaScript. Its hero replays a real run of the CI/CD pipeline, and its EKS section replays two real canary releases. |

## 💼 Experience

| When | Role | What I did |
|---|---|---|
| **Jul. 2025 - Aug. 2025** | **Machine Learning Intern**, PwC Tunisia | Built MLOps pipelines to fine-tune Gemma on finance question answering. Covered data preparation, training, checkpoints and evaluation, with experiments tracked in MLflow. |
| **May 2024 - Jun. 2024** | **Security and Web Audit Intern**, Preventis | Audited a company website for security, performance and GDPR with Nikto and Lighthouse. Found missing HSTS and CSP headers, cookies without HttpOnly and exposed server details, then presented the report to the company and university. |
| **Jun. 2023 - Jul. 2023** | **Software Engineering Intern**, Wimbee Beyond Expertise | Developed an LSTM stock-price forecasting pipeline (preprocessing, feature engineering, training, evaluation). Served it through FastAPI with a Flask dashboard and live backtest. |

## 📫 Let's talk

I'm looking for a **capstone internship (PFE) in Cloud & DevOps**, starting January 2027 for 4 to 6 months, anywhere in the world. Email is the fastest way to reach me: [ahmed.brini@medtech.tn](mailto:ahmed.brini@medtech.tn).
