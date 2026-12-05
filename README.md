    # Velo — Pipeline GitOps & IaC

Fluxo completo e reproduzível de **provisionamento → build → scan → deploy** para o ecossistema de microsserviços **Velo**, 100% versionado em Git — sem `kubectl apply` manual e sem cliques em console.

> **Documentação detalhada:** veja [docs/ESCOPO.md](./docs/ESCOPO.md) e [docs/ROADMAP.md](./docs/ROADMAP.md).

## Arquitetura do Fluxo

```mermaid
flowchart LR
    DEV["Developer (git push)"] --> GHA["GitHub Actions (CI)"]
    subgraph CI["CI & Segurança"]
        GHA --> LINT["Lint & Testes"]
        LINT --> BUILD["Docker Build (multi-stage)"]
        BUILD --> TRIVY["Trivy Scan (image / fs / config)<br/>Gate: HIGH / CRITICAL"]
        TRIVY --> GHCR["Push GHCR + SARIF Security Tab"]
    end
    GHCR --> BUMP["Commit / PR automático<br/>atualiza image tag no GitOps"]
    BUMP --> GITOPS["Repo GitOps (Helm + ArgoCD)"]
    GITOPS --> ARGO["ArgoCD (App-of-Apps)<br/>dev: auto-sync | prod: manual<br/>self-heal + prune"]
    ARGO --> K8S["Cluster Kubernetes (Kind / K3s)"]

    TOFU["OpenTofu / Terraform (IaC)"] --> K8S
    TOFU --> ARGO
    K8S --> OBS["Prometheus + Grafana"]
```

## Aplicação-Alvo: Ecossistema Velo

Os manifests, charts Helm e workflows deste projeto orquestram os serviços reais do Velo:

| Serviço | Stack | Porta | Persistência | Health Check |
|---|---|---|---|---|
| `identity-driver` | PHP 8.4 / Laravel (IdP OIDC/JWT) | `8000` | PostgreSQL 15 | `/api/v1/auth/certs` |
| `trip-matching` | NestJS / TypeScript / Prisma | `3000` | PostgreSQL 15 | `/api/v1/pricing/zones` |
| `tracking-telemetry-service` | Fastify / TypeScript / WebSocket | `3003` | PostgreSQL 15 + Redis 7 | `/health` |
| `payment-finance-service` | Java 17 / Spring Boot | `8080` | PostgreSQL 15 | `/actuator/health` |
| `review-rating-service` | NestJS / TypeScript / TypeORM | `3004` | PostgreSQL 15 | `/health` |
| `nginx-gateway` | Nginx 1.25 Alpine | `80` | — | `/health` |

## Pilares do Projeto

| Pilar | Ferramenta / Entrega | Diretório |
|---|---|---|
| **IaC** | OpenTofu/Terraform: cluster local (Kind/K3s), rede, namespaces, bootstrap do ArgoCD e state remoto | [`infra/`](./infra/README.md) |
| **CI + Segurança** | GitHub Actions (lint, test, build, push GHCR) + Trivy (image, fs, config) quebrando em `HIGH`/`CRITICAL` + SARIF | [`ci/`](./ci/README.md) |
| **Empacotamento & CD** | Helm charts (`values-dev.yaml` / `values-prod.yaml`) + ArgoCD *app-of-apps* (`self-heal` + `prune`) | [`gitops/`](./gitops/README.md) |
| **Observabilidade** | Prometheus + Grafana via Helm com dashboard básico dos serviços Velo | [`observability/`](./observability/README.md) |
| **Documentação & ADRs** | Escopo, roadmap em 6 fases e registros de decisões arquiteturais | [`docs/`](./docs/ESCOPO.md) |

## Estratégia de Repositórios

Este diretório nasce como workspace unificado de planejamento e referência para evoluir para a separação recomendada em produção/portfólio:

- **`velo-app`** *(serviços `Velo-*-service`)*: código-fonte, Dockerfiles multi-stage (não-root) e workflow de CI.
- **`velo-infra`** *(prototipado em `infra/`)*: módulos OpenTofu/Terraform (cluster, rede, bootstrap do ArgoCD).
- **`velo-gitops`** *(prototipado em `gitops/` e `observability/`)*: charts Helm, values por ambiente e Applications do ArgoCD.

## Critérios de Aceite

- [ ] `tofu apply` sobe do zero um ambiente funcional, e `tofu destroy` limpa tudo.
- [ ] Um `git push` na branch principal leva a mudança ao cluster sem intervenção manual.
- [ ] Imagem com vulnerabilidade `CRITICAL` trava o pipeline (demonstrado).
- [ ] Alteração manual direta no cluster é revertida automaticamente pelo `self-heal` do ArgoCD (demonstrado).
- [ ] Rollback via `git revert` funciona ponta a ponta.
- [ ] Nenhum segredo em texto puro no repositório (Sealed Secrets ou SOPS).

## Estrutura de Diretórios

```text
Velo-gitops-iac/
├── README.md
├── .gitignore
├── docs/
│   ├── ESCOPO.md
│   ├── ROADMAP.md
│   └── adr/
│       ├── 000-template.md
│       ├── 001-cluster-local-kind.md
│       ├── 002-gitops-argocd-app-of-apps.md
│       └── 003-seguranca-trivy-e-secrets.md
├── infra/
│   ├── README.md
│   ├── modules/
│   │   ├── cluster/
│   │   ├── network/
│   │   └── argocd-bootstrap/
│   └── environments/
│       ├── dev/
│       └── prod/
├── gitops/
│   ├── README.md
│   ├── apps/
│   │   ├── dev/
│   │   └── prod/
│   ├── charts/
│   │   └── velo-platform/
│   └── environments/
│       ├── dev/
│       └── prod/
├── ci/
│   ├── README.md
│   └── workflows/
└── observability/
    ├── README.md
    ├── values/
    └── dashboards/
```
