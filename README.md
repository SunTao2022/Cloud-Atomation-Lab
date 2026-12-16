# Cloud Automation Lab — Infrastructure Portfolio

**Tao Sun | Azure infrastructure, network automation and cloud operations**

This repository is a portfolio index and integration roadmap for my personal infrastructure automation projects. Runnable code and configuration are maintained in the linked repositories. This is **not a single deployed platform or an employer production environment**.

## Architecture and learning workflow

```mermaid
flowchart LR
    A[Git and GitHub Actions] --> B[Terraform Azure network lab]
    B --> C[Terraform Linux VM lab]
    A --> D[Docker build and vulnerability scan]
    D --> E[GHCR image registry]
    E -. Manual deployment .-> F[Kubernetes lab]
    F --> G[Prometheus monitoring configuration]
    H[Python diagnostics] --> F
    I[Python log analyzer] --> J[Offline log reports]
```

The diagram describes complementary lab exercises, not an integrated deployment. Each project has its own prerequisites and validation procedure.

## Projects with code

| Project | What to review | Scope |
| --- | --- | --- |
| [terraform-network](https://github.com/SunTao2022/terraform-network) | Terraform modules, Azure virtual networking, NSGs and CI | Infrastructure as code |
| [terraform-rewrite](https://github.com/SunTao2022/terraform-rewrite) | Reusable networking and Linux compute modules | Azure VM lab |
| [frontend-app](https://github.com/SunTao2022/frontend-app) | Dockerfile, image publishing, scanning, Kubernetes manifests, monitoring | Container and CI lab; manual cluster deployment |
| [devops-toolkit](https://github.com/SunTao2022/devops-toolkit) | Python Git, Docker and Kubernetes diagnostics | Read-only operations checks |
| [log-analyzer](https://github.com/SunTao2022/log-analyzer) | Python parsing, reports and tests | Offline log analysis |
| [eve-ng-labs](https://github.com/SunTao2022/eve-ng-labs) | Network topology exercises | Network engineering practice |
| [devops-learning](https://github.com/SunTao2022/devops-learning) | Notes and exercises | Learning reference |

## Suggested review sequence

1. Inspect the Terraform network module and its variable definitions. Run formatting and validation before any plan or apply.
2. Review the compute module separately, including SSH access, public IP exposure and cleanup.
3. Review the container pipeline and Kubernetes manifests. Build locally before deploying to a cluster.
4. Review the monitoring manifests and verify the application and metrics endpoints in a suitable cluster.
5. Run the Python unit tests and inspect the diagnostics and log-analysis output.

## Engineering principles

- Keep real credentials, private keys, state files and employer data out of Git.
- Use least-privilege access and review proposed infrastructure changes before applying.
- Separate validation, deployment and operational verification.
- Document architecture, assumptions, test evidence, risks and cleanup.
- Prefer reproducible steps, reviewed dependencies and scoped network access.

## Roadmap

An integrated, reproducible end-to-end deployment, Ansible configuration management, PowerShell/Microsoft 365 automation, workload identity and production-style security controls are **future exercises**, not completed implementations.

**Author:** [Tao Sun](https://www.linkedin.com/in/tao-sun-3437462b6/) · [GitHub](https://github.com/SunTao2022)
