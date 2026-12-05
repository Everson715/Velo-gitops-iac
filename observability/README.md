# Observabilidade Mínima (Prometheus + Grafana)

Stack enxuta de monitoramento dos serviços Velo, gerenciada declarativamente via Helm e ArgoCD.

## Estrutura prevista

- `values/`: arquivos de valores do `kube-prometheus-stack` ajustados para baixo consumo de CPU/RAM em cluster local.
- `dashboards/`: definições JSON de dashboards Grafana cobrindo disponibilidade dos pods, uso de CPU/memória, restarts e métricas dos serviços Velo.

## Próxima entrega (Fase 6)
- Integrar o chart `kube-prometheus-stack` no *app-of-apps* do ArgoCD e versionar o dashboard inicial do Velo.
