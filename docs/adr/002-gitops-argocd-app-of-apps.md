# ADR-002: Entrega Contínua com ArgoCD no padrão App-of-Apps

- **Status:** Proposto
- **Data:** 2026-12-05

## Contexto
Queremos eliminar qualquer `kubectl apply` manual no pipeline de CI e garantir que o estado desejado do cluster esteja sempre versionado no Git, com políticas distintas entre desenvolvimento e produção.

## Decisão
Adotar **ArgoCD** estruturado no padrão **App-of-Apps**, onde uma Application raiz gerencia as Applications dos ambientes e componentes de plataforma:
- **Ambiente `dev`:** sincronização automática (`automated`), `selfHeal: true` e `prune: true`.
- **Ambiente `prod`:** sincronização manual (promoção controlada), mantendo `selfHeal: true` e `prune: true` após aprovado.

## Alternativas consideradas
- **Push-based CD via GitHub Actions (`helm upgrade --install`):** acopla credenciais do cluster ao CI e não detecta nem corrige drift automaticamente.
- **Flux CD:** alternativa sólida de GitOps, porém o ArgoCD oferece UI visual muito didática para demonstração de drift, self-heal e árvore de recursos em portfólio.

## Consequências
- **Positivas:** reconciliação contínua, reversão automática de alterações manuais, histórico auditável de rollback via `git revert`.
- **Negativas / Trade-offs:** exige consumo adicional de memória no cluster local para os controladores do ArgoCD.
