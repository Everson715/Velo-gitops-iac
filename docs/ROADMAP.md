# Roadmap & Milestones — Pipeline GitOps & IaC

Plano de execução dividido em **6 fases** (estimativa total: 5 a 6 semanas).

---

## Fase 1 — Fundação (Semana 1)
**Objetivo:** preparar imagens seguras e leves dos serviços Velo, estruturar o repositório e validar um cluster Kubernetes local.

- [ ] Auditar os `Dockerfile` dos 5 serviços Velo (multi-stage build, usuário não-root, `.dockerignore`, imagens base enxutas)
- [ ] Padronizar endpoints de health check (`liveness` e `readiness`) nos serviços
- [ ] Subir e validar cluster local com Kind ou K3s
- [ ] Definir estratégia final de repositórios (`velo-infra` + `velo-gitops` ou monorepo de infra/gitops)
- [ ] Documentar pré-requisitos locais (Docker, Kind/K3s, OpenTofu, Helm, kubectl, Trivy, ArgoCD CLI)

## Fase 2 — IaC com OpenTofu / Terraform (Semana 2)
**Objetivo:** tornar o provisionamento do cluster e dos recursos base 100% reproduzível via código.

- [ ] Criar módulo `infra/modules/cluster` (provisionamento Kind/K3s ou VM)
- [ ] Criar módulo `infra/modules/network` (namespaces `velo-dev`, `velo-prod`, `argocd`, `monitoring` e NetworkPolicies base)
- [ ] Criar módulo `infra/modules/argocd-bootstrap` (instalação do ArgoCD via Helm provider + aplicação raiz)
- [ ] Configurar backend de state remoto (ex.: bucket S3/GCS/Cloudflare R2 ou Terraform Cloud free)
- [ ] Criar workflow de IaC: `tofu fmt -check`, `tofu validate`, `trivy config` e `tofu plan` em PR
- [ ] **Validação:** executar `tofu apply` do zero e `tofu destroy` limpo

## Fase 3 — CI + Segurança com Trivy (Semana 3)
**Objetivo:** automatizar build, testes, varredura de vulnerabilidades e atualização de tag GitOps.

- [ ] Criar workflow reutilizável de CI no GitHub Actions com cache (Docker Buildx / GHA cache)
- [ ] Adicionar lint e testes automatizados por serviço
- [ ] Integrar Trivy em 3 modos:
  - [ ] `trivy fs` (dependências e segredos no código)
  - [ ] `trivy config` (Dockerfiles, Terraform/OpenTofu, Helm/manifests)
  - [ ] `trivy image` (imagem construída antes do push)
- [ ] Configurar gate de falha em severidade `HIGH,CRITICAL`
- [ ] Publicar relatórios em formato **SARIF** na aba *Security → Code scanning* do GitHub
- [ ] Publicar imagens assinadas/tagueadas (commit SHA + semver) no **GHCR**
- [ ] Automatizar atualização da tag de imagem no repositório GitOps (PR ou commit automático)
- [ ] **Validação:** demonstrar bloqueio do pipeline com uma imagem contendo CVE `CRITICAL`

## Fase 4 — Empacotamento com Helm & Secrets (Semana 4)
**Objetivo:** empacotar os serviços do Velo de forma declarativa, segura e configurável por ambiente.

- [ ] Criar umbrella chart `gitops/charts/velo-platform` (ou subcharts por microsserviço)
- [ ] Configurar `livenessProbe`, `readinessProbe` e `startupProbe` em todos os Deployments
- [ ] Definir `resources.requests` e `resources.limits` conservadores para rodar localmente
- [ ] Configurar `securityContext` (non-root, `allowPrivilegeEscalation: false`, `readOnlyRootFilesystem` onde possível)
- [ ] Criar `values-dev.yaml` (réplica = 1, recursos mínimos) e `values-prod.yaml` (políticas restritas, autoscaling/réplicas)
- [ ] Implementar gestão de segredos sem texto puro (**Sealed Secrets** ou **SOPS + age**)
- [ ] Validar renderização com `helm lint`, `helm template` e `trivy config`

## Fase 5 — CD GitOps com ArgoCD (Semana 5)
**Objetivo:** eliminar qualquer deploy manual usando reconciliação contínua.

- [ ] Estruturar padrão **App-of-Apps** em `gitops/apps/`
- [ ] Configurar Application de `dev` com `automated` (`selfHeal: true`, `prune: true`)
- [ ] Configurar Application de `prod` com sync manual (aprovação explícita), `selfHeal: true` e `prune: true`
- [ ] **Validação 1:** `git push` na branch principal dispara CI → atualiza tag → ArgoCD sincroniza `dev` automaticamente
- [ ] **Validação 2 (Drift / Self-heal):** editar manualmente um recurso no cluster (`kubectl scale` / `kubectl edit`) e comprovar reversão automática pelo ArgoCD
- [ ] **Validação 3 (Rollback):** executar `git revert` e validar retorno automático à versão anterior

## Fase 6 — Observabilidade & Portfólio (3–5 dias)
**Objetivo:** adicionar visibilidade mínima dos workloads e finalizar a apresentação técnica.

- [ ] Instalar `kube-prometheus-stack` (Prometheus + Grafana) via Helm gerenciado pelo ArgoCD
- [ ] Criar dashboard básico no Grafana (CPU, memória, restarts, disponibilidade dos pods do Velo)
- [ ] Revisar e finalizar ADRs em `docs/adr/`
- [ ] Atualizar `README.md` com diagramas finais e guia passo a passo de reprodução
- [ ] Gravar vídeo/GIF curto demonstrando: `tofu apply`, bloqueio do Trivy, deploy automático, `self-heal` e rollback via Git
- [ ] Redigir post técnico resumindo decisões e aprendizados
