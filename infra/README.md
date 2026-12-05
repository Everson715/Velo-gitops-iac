# Infraestrutura como Código (OpenTofu / Terraform)

Responsável por provisionar do zero toda a infraestrutura base do ecossistema Velo (`tofu apply`) e removê-la por completo (`tofu destroy`).

## Estrutura prevista

- `modules/cluster/`: provisionamento do cluster Kubernetes local (Kind/K3s) ou VM em free tier.
- `modules/network/`: criação de namespaces (`velo-dev`, `velo-prod`, `argocd`, `monitoring`) e políticas de rede base.
- `modules/argocd-bootstrap/`: instalação declarativa do ArgoCD e aplicação raiz (*app-of-apps*).
- `environments/dev/` e `environments/prod/`: composição de módulos e backend de state remoto por ambiente.

## Próxima entrega (Fase 2)
- Definir providers (`kind` / `kubernetes` / `helm`), backend remoto e pipeline de `fmt`, `validate`, `trivy config` e `plan` em PR.
