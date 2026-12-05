# ADR-001: Cluster local com Kind/K3s provisionado via OpenTofu

- **Status:** Proposto
- **Data:** 2026-12-05

## Contexto
O projeto precisa demonstrar provisionamento reproduzível de infraestrutura Kubernetes com IaC (`apply` do zero e `destroy` completo) sem gerar custos inesperados em nuvem durante semanas de estudo.

## Decisão
Utilizar **OpenTofu** como ferramenta de IaC para provisionar um cluster Kubernetes local (**Kind** ou **K3s**) como ambiente primário de desenvolvimento e demonstração, mantendo os módulos organizados de forma que o provider de cluster possa ser substituído por uma VM em free tier (GCP/AWS) sem alterar a camada de GitOps.

## Alternativas consideradas
- **EKS / GKE gerenciado:** excelente realismo, mas gera custo contínuo de control plane e nós mesmo em labs curtos.
- **Scripts shell manuais (`kind create cluster`):** simples, mas não demonstra IaC declarativo, gerenciamento de state nem fluxo de `plan`/`apply` em PR.

## Consequências
- **Positivas:** custo zero, ciclos rápidos de `apply`/`destroy`, fácil reprodução por qualquer avaliador do portfólio.
- **Negativas / Trade-offs:** limitação de CPU/RAM da máquina local exige `requests`/`limits` conservadores e réplica única em `dev`.
