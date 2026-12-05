# GitOps & Empacotamento (Helm + ArgoCD)

Fonte única da verdade (*single source of truth*) para o estado desejado das aplicações Velo no cluster Kubernetes.

## Estrutura prevista

- `charts/velo-platform/`: umbrella chart Helm (ou charts individuais) para os serviços Velo (`identity-driver`, `trip-matching`, `tracking-telemetry-service`, `payment-finance-service`, `review-rating-service`, `nginx-gateway`) com probes, `requests`/`limits`, `securityContext` e secrets criptografados (Sealed Secrets / SOPS).
- `environments/dev/`: `values-dev.yaml` (réplica única e recursos otimizados para máquina local).
- `environments/prod/`: `values-prod.yaml` (configurações de produção e promoção controlada).
- `apps/`: manifests `Application` do ArgoCD no padrão **App-of-Apps** (`dev` com auto-sync + `selfHeal` + `prune`; `prod` com sync manual + `selfHeal` + `prune`).

## Próximas entregas (Fases 4 e 5)
- Empacotar serviços com Helm e validar com `helm lint` + `trivy config`.
- Configurar o *app-of-apps* e testar drift (`self-heal`) e rollback via `git revert`.
