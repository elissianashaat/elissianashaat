<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=28&duration=4000&pause=1000&color=10B981&center=true&vCenter=true&width=640&lines=DevOps+%2F+Platform+Engineer;Kubernetes+%E2%80%A2+GitOps+%E2%80%A2+Terraform;DevSecOps+%26+Supply-Chain+Security;Fintech+Infra+under+PCI+DSS" alt="Typing SVG" />

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/elissia-nashaat-13b755231)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:elissianashaat83@gmail.com)

</div>

---

### About Me

Platform engineer at a regulated fintech. I run multi-cluster Kubernetes across two countries, ship everything through GitOps, and build the security gates and self-service tooling that let developers move fast without breaking compliance.

**Recent wins:** cut build and deploy time by **60%** across every company pipeline · migrated all **30 microservices** to Amazon EKS.

```yaml
role: DevOps / Platform Engineer
focus: Kubernetes, GitOps, IaC, Event Streaming & Messaging, CI/CD Security
domain: Fintech (PCI DSS, Central Bank regulations)
clouds: AWS, Oracle Cloud (OCI), Huawei Cloud
education: B.Sc. Computer Science, Cairo University
```

---

### Featured Projects

| Project | What it does | Stack |
| ------- | ------------ | ----- |
| **[devsecops-platform](https://github.com/elissianashaat/devsecops-platform)** | Self-hosted GitHub Actions runner fleet on Kubernetes with a multi-layer security gate: SAST → CVE scan → keyless signing → admission control that rejects unsigned or privileged workloads. | ARC, SonarQube, Trivy, Cosign, OPA Gatekeeper, Argo CD |
| **[k8s-gitops](https://github.com/elissianashaat/k8s-gitops)** | End-to-end GitOps on AWS EKS: Terraform-provisioned cluster, Argo CD app-of-apps with sync waves, containerized Flask service. | Terraform, EKS, Argo CD, Helm, Docker |

---

### Impact

| Area | What I did |
| ---- | ---------- |
| **60% faster delivery** | Cut build and deploy time by 60% across every company pipeline: BuildKit/Buildx layer caching stored in ECR next to each image, registry-to-registry image copies (`buildx imagetools`) instead of `docker save/load` between jobs, and an Argo CD trigger that updates only the image-tag file through the GitHub Contents API instead of cloning the repo. |
| **Trunk-based delivery** | Piloted a trunk-based flow on one service's pipeline using reusable GitHub Actions workflows. |
| **Production EKS migration** | Led the move of all 30 microservices to Amazon EKS on a shared Helm template with HPA and PodDisruptionBudgets, so services stay up through traffic spikes and node maintenance. Production migration of ECS and EKS workloads to EKS on AWS Outposts. |
| **Multi-cluster GitOps** | Argo CD across production and staging clusters in two countries. Charts are versioned and published to a container registry, while each environment's values live in Git, so one chart serves every cluster and every change goes through review. |
| **Service mesh & networking** | Istio Ambient mesh and Cilium to harden and simplify cluster networking. |
| **CI/CD supply-chain hardening** | Moved build-time credentials to BuildKit secret mounts so no secret persists in image layers, and pinned every third-party GitHub Action to an immutable commit SHA to block tag-hijacking. |
| **Access governance** | JumpServer for privileged server access and Kviklet for reviewed, auditable database access. |
| **Platform engineering** | Internal developer platform for self-service restarts, secrets and logs across clusters; Renovate to centralize dependency and image upgrades across all repos; GitHub org access managed in Terraform. |
| **Infrastructure as Code** | Terraform with Atlantis running in-VPC, so plans and applies happen through PRs without exposing internal admin APIs. The infra is split so Atlantis can't break its own management stack. |
| **Multi-cloud & DR** | Built out Oracle Cloud for a new-market launch, and a cross-cloud disaster recovery strategy on Huawei Cloud, running Keycloak and Atlantis on Kubernetes across dev, staging and production. |
| **SRE & observability** | Own the production EKS cluster and its metrics, logging and alerting stack, enhance observability across infrastructure and clusters, and run an automated load test every weekend that delivers results to engineering. |
| **Event streaming & messaging** | Production Kafka on Kubernetes (Strimzi) with Debezium CDC from MySQL and Schema Registry contracts; AWS DMS replication with column-level masking for an isolated analytics environment; RabbitMQ messaging infrastructure for core application services. |
| **Vendor platform rollout** | Led the architecture for deploying a third-party AI document-processing platform: external PostgreSQL over an in-cluster operator, ALB + ACM over service-mesh ingress, scoped to a CPU-only footprint. |

---

### What I Work With

<table>
<tr>
<td><b>Containers & Delivery</b></td>
<td>

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white)
![ArgoCD](https://img.shields.io/badge/Argo_CD-EF7B4D?style=flat-square&logo=argo&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Istio](https://img.shields.io/badge/Istio-466BB0?style=flat-square&logo=istio&logoColor=white)

</td>
</tr>
<tr>
<td><b>Cloud & IaC</b></td>
<td>

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Oracle Cloud](https://img.shields.io/badge/Oracle_Cloud-F80000?style=flat-square&logo=oracle&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![Atlantis](https://img.shields.io/badge/Atlantis-0074D9?style=flat-square&logo=terraform&logoColor=white)

</td>
</tr>
<tr>
<td><b>Security & Identity</b></td>
<td>

![Trivy](https://img.shields.io/badge/Trivy-1904DA?style=flat-square&logo=aqua&logoColor=white)
![Checkov](https://img.shields.io/badge/Checkov-6C2DC7?style=flat-square&logo=paloaltonetworks&logoColor=white)
![Semgrep](https://img.shields.io/badge/Semgrep-2E8B57?style=flat-square&logo=semgrep&logoColor=white)
![SonarQube](https://img.shields.io/badge/SonarQube-4E9BCD?style=flat-square&logo=sonarqube&logoColor=white)
![OWASP](https://img.shields.io/badge/Dependency--Track-000000?style=flat-square&logo=owasp&logoColor=white)
![Keycloak](https://img.shields.io/badge/Keycloak-4D4D4D?style=flat-square&logo=keycloak&logoColor=white)

</td>
</tr>
<tr>
<td><b>Data & Languages</b></td>
<td>

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Flyway](https://img.shields.io/badge/Flyway-CC0200?style=flat-square&logo=flyway&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)

</td>
</tr>
</table>

---

<div align="center">

_Secure by default, shipped through Git._

</div>
