# Escopo: Pipeline GitOps & IaC

## 1. Objetivo
Montar um fluxo completo e reproduzível de **provisionamento → build → scan → deploy**, tudo versionado em Git, sem nenhum passo manual de `kubectl apply` ou clique em console. O resultado serve de portfólio de DevOps e Platform Engineering, aplicado a uma aplicação real já existente.

## 2. Aplicação-alvo
**Velo** — arquitetura de microsserviços composta por:
- `identity-driver` (PHP 8.4 / Laravel — IdP OIDC/JWT)
- `trip-matching` (NestJS / TypeScript / Prisma)
- `tracking-telemetry-service` (Fastify / TypeScript / WebSocket + Redis)
- `payment-finance-service` (Java 17 / Spring Boot)
- `review-rating-service` (NestJS / TypeScript / TypeORM)
- `nginx-gateway` (API Gateway Nginx)
- Bancos PostgreSQL isolados por serviço + Redis dedicado para telemetria

A presença de múltiplos serviços heterogêneos, gateway e stateful workloads dá sentido real à orquestração com Helm, ArgoCD e observabilidade.

## 3. Dentro do escopo

| Pilar | Entrega |
|---|---|
| **IaC** | Terraform/OpenTofu provisionando o cluster (Kind/K3s local **ou** uma VM no free tier GCP/AWS), rede, namespaces e state remoto |
| **CI** | GitHub Actions: lint, testes, build das imagens Docker, push para o registry (GHCR) |
| **Segurança** | Trivy no pipeline: scan de imagem, de filesystem/dependências e de manifests/IaC (modo config). O pipeline quebra em severidade `HIGH`/`CRITICAL` |
| **Empacotamento** | Helm charts por serviço (ou um umbrella chart), com `values-dev.yaml` e `values-prod.yaml` |
| **CD (GitOps)** | ArgoCD com padrão *app-of-apps*, sync automático no `dev`, manual no `prod`, `self-heal` e `prune` ligados |
| **Observabilidade mínima** | Prometheus + Grafana via Helm, com um dashboard básico dos serviços |

## 4. Fora do escopo
- Service mesh (Istio/Linkerd)
- Multi-cluster e multi-região
- Alta disponibilidade real do control plane
- Refatorar o código das aplicações (apenas o necessário para containerizar com segurança e expor health checks)

## 5. Arquitetura do fluxo

```text
git push → GitHub Actions (test → build → Trivy → push image)
        → atualiza tag da imagem no repo de manifests (PR/commit automático)
        → ArgoCD detecta o diff → sincroniza no cluster
Terraform/OpenTofu → cria/atualiza o cluster e a infra base
```

## 6. Estrutura de repositórios
- **`velo-app`** (ou conjunto `Velo-*-service`): código, Dockerfiles e workflow de CI
- **`velo-infra`**: módulos Terraform/OpenTofu (cluster, rede, bootstrap do ArgoCD)
- **`velo-gitops`**: charts Helm, values por ambiente e Applications do ArgoCD

Separar a configuração de deploy do código da aplicação segue a boa prática de GitOps e reforça a organização de portfólio.

## 7. Fases e entregáveis

1. **Fundação (1 semana):** Dockerfiles otimizados (multi-stage, usuário não-root), cluster local com Kind/K3s, repositório estruturado.
2. **IaC (1 semana):** módulos Terraform/OpenTofu, state remoto, `plan` automático em PR e `apply` controlado.
3. **CI + Trivy (1 semana):** workflow com cache, scan de imagem/dependências/IaC, relatório SARIF na aba Security do GitHub.
4. **Helm (1 semana):** charts por serviço (ou umbrella chart), probes de liveness/readiness, requests/limits, secrets via Sealed Secrets ou SOPS.
5. **ArgoCD (1 semana):** app-of-apps, ambientes `dev`/`prod`, drift/self-heal e rollback testados.
6. **Observabilidade e documentação (3–5 dias):** Prometheus/Grafana, README com diagrama, ADRs das decisões, vídeo/GIF curto da demo.

**Estimativa total:** 5 a 6 semanas em ritmo de estudo (compatível com folgas da escala 24x72).

## 8. Critérios de aceite
- `tofu apply` sobe do zero um ambiente funcional, e `tofu destroy` limpa tudo
- Um `git push` na branch principal leva a mudança ao cluster sem intervenção manual
- Imagem com vulnerabilidade `CRITICAL` **trava** o pipeline (demonstrado)
- Alterar algo direto no cluster é revertido pelo `self-heal` do ArgoCD (demonstrado)
- Rollback via `git revert` funciona
- Nenhum segredo em texto puro no repositório

## 9. Riscos e cuidados
- **Custo em nuvem:** preferir Kind/K3s local; se usar free tier, configurar alertas de orçamento e rodar `destroy` ao fim de cada sessão.
- **Recursos da máquina:** Velo com 5 microsserviços + bancos + ArgoCD + Prometheus pesa. Limitar réplicas e requests/limits no `dev`.
- **Escopo inflando:** evitar adicionar service mesh, Vault ou HA de control plane. Escopo fechado e congelado.

## 10. Resultado esperado para o portfólio
Três repositórios organizados (ou workspace estruturado com clara separação de responsabilidades), README com diagrama da arquitetura, ADRs, demo gravada (vídeo/GIF) e post técnico explicando as decisões.
