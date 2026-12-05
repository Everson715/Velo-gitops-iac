# CI & Segurança (GitHub Actions + Trivy)

Templates e workflows reutilizáveis de integração contínua e DevSecOps para os microsserviços do Velo e para os repositórios de infraestrutura/GitOps.

## Fluxo do pipeline

1. **Lint & Testes:** validação estática e suíte de testes de cada serviço.
2. **Build otimizado:** Docker Buildx com cache e Dockerfiles multi-stage (usuário não-root).
3. **Trivy Security Gate:**
   - `trivy fs` (dependências e segredos no repositório)
   - `trivy config` (Dockerfiles, OpenTofu e Helm/manifests)
   - `trivy image` (imagem gerada antes da publicação)
   - Quebra automática em severidade `HIGH` ou `CRITICAL` + upload **SARIF** na aba Security do GitHub.
4. **Publicação & GitOps Bump:** push da imagem no **GHCR** e atualização automática da tag no repositório GitOps (PR/commit).

## Próxima entrega (Fase 3)
- Implementar os workflows em `workflows/` e validar bloqueio real com imagem vulnerável (`CRITICAL`).
