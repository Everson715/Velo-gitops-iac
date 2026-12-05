# ADR-003: Trivy como Quality Gate de Segurança e Gestão Declarativa de Secrets

- **Status:** Proposto
- **Data:** 2026-12-05

## Contexto
Um pipeline DevSecOps confiável precisa barrar vulnerabilidades críticas antes do deploy e impedir vazamento de credenciais em texto puro nos repositórios GitOps.

## Decisão
1. Executar **Trivy** em três frentes no GitHub Actions:
   - `trivy fs`: análise de dependências e segredos no código-fonte.
   - `trivy config`: análise de misconfigurations em Dockerfiles, OpenTofu/Terraform e charts Helm.
   - `trivy image`: análise da imagem final construída.
2. Quebrar o pipeline em achados `HIGH` ou `CRITICAL` (`exit-code: 1`) e publicar o relatório **SARIF** na aba Security do GitHub.
3. Proibir segredos em texto puro no Git, adotando **Bitnami Sealed Secrets** ou **SOPS + age** para criptografar manifests sensíveis.

## Alternativas consideradas
- **HashiCorp Vault + External Secrets Operator:** excelente em escala corporativa, porém fora do escopo mínimo e pesado demais para o cluster local.
- **Apenas alertas sem bloqueio:** não comprova enforcement de segurança no pipeline.

## Consequências
- **Positivas:** visibilidade centralizada de vulnerabilidades no GitHub Security e conformidade total com GitOps sem expor credenciais.
- **Negativas / Trade-offs:** requer gestão cuidadosa da chave de criptografia (sealed-secrets controller ou chave `age`) fora do repositório.
