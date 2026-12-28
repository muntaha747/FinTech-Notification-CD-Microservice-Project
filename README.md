<div align="center">

# 🚀 FinTech Notification Service — CD (GitOps)

### Helm + Argo CD ApplicationSet for five environments, Vault-delivered API key and database secrets, blue-green rollouts.

![Helm](https://img.shields.io/badge/Helm-chart-0F1689?style=for-the-badge&logo=helm) ![Argo CD](https://img.shields.io/badge/Argo%20CD-ApplicationSet-EF7B4D?style=for-the-badge&logo=argo) ![Vault](https://img.shields.io/badge/Vault-API%20key%20+%20DB-FFEC6E?style=for-the-badge&logo=vault) ![Rollouts](https://img.shields.io/badge/Rollouts-blue-green-7C3AED?style=for-the-badge)

</div>

---

## 📖 Overview

GitOps deployment repo for the Notification Service. One Helm chart, five environments (`notification-<env>`), Argo Rollouts blue-green delivery, and all secrets — API key, SMTP/SMS credentials and MySQL password — delivered from HashiCorp Vault through the Vault Secrets Operator. Nothing sensitive ever lives in Git.

## 🏗️ Architecture

![Architecture](docs/diagrams/notification-gitops-deployment.svg)

## 🔄 How It Works

1. CI triggers `deploy.yml` with the new ECR image tag.
2. The tag is committed to `envs/<env>/values.yaml`.
3. Argo CD syncs (auto except release) and Rollouts starts the preview pods.
4. Vault Secrets Operator syncs `secret/notification/app` and `secret/notification/rds` into Kubernetes Secrets.
5. Init container waits for `mysql-svc` DNS before the app starts.
6. Human promotes preview to active; release stays manual with selfHeal off.

## 🧰 Tech Stack

| Component | Technology |
|---|---|
| Packaging | Helm chart (`mychart/`) |
| GitOps | Argo CD ApplicationSet |
| Delivery | Argo Rollouts blue-green |
| Secrets | Vault + VSO (API key + DB) |
| Database | MySQL `notificationdb` |
| Scaling | HPA 1–5 pods, memory 70% |

## 📁 Repository Structure

```text
mychart/                              Helm chart incl. vault.yaml + db-service.yaml
envs/<env>/values.yaml                image tag + NodePort per env
notification-microservice-applicationset.yaml
.github/workflows/deploy.yml
```

## ⚙️ Environments & Configuration

| Environment | Namespace | NodePort | Sync |
|---|---|---|---|
| `functional` | notification-functional | 30020 | auto-sync + selfHeal |
| `integration` | notification-integration | 30021 | auto-sync + selfHeal |
| `regression` | notification-regression | 30022 | auto-sync + selfHeal |
| `uat` | notification-uat | 30023 | auto-sync + selfHeal |
| `release` | notification-release | 30024 | manual sync, selfHeal OFF |

## 🚀 CI/CD & GitOps Flow

![Flow](docs/diagrams/secret-delivery-flow.svg)

Auto-sync + prune + selfHeal for functional/integration/regression/uat; **release is manual-sync with selfHeal off**. `ignoreDifferences` protects Rollouts selectors and HPA replicas from GitOps fights.

## 🔐 Security

Default-deny NetworkPolicy (allows: DNS, Kafka 9094, SMTP 587, Vault 8200, MySQL 3306), ResourceQuota, all secrets from Vault, API key enforced in production mode.

## 📊 Observability

ServiceMonitor on `/metrics`, `/health/live` + `/health/ready` probes, Grafana via kube-prometheus-stack.

## 🏁 Getting Started

```bash
kubectl apply -f notification-microservice-applicationset.yaml
kubectl argo rollouts get rollout notification -n notification-functional --watch
```

## 🏆 Project Highlights

- ⭐ Zero secrets in Git — everything from Vault
- ⭐ Five environments, one chart, one ApplicationSet
- ⭐ Blue-green manual promotion, protected release
- ⭐ Kafka, SMTP and MySQL egress locked down by policy

---

<div align="center">

**Part of the FinTech Enterprise Platform** — microservices, GitOps delivery, and a full Kubernetes platform, built end to end.

</div>
