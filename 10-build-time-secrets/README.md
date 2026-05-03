# 10 — Build-Time Secrets

Gestión segura de secretos durante el proceso de build y CI/CD, evitando que queden en capas de imagen o logs.

## Métodos

- [01-github-actions-secrets-oidc](01-github-actions-secrets-oidc/) — secretos cifrados de GitHub Actions y acceso cloud sin credenciales vía OIDC
- [02-gitlab-ci-variables](02-gitlab-ci-variables/) — variables de CI/CD protegidas y enmascaradas en GitLab
- [03-docker-buildkit-secret-mount](03-docker-buildkit-secret-mount/) — montaje temporal de secretos en build sin persistirlos en capas de imagen
- [04-jenkins-circleci-vault-integrations](04-jenkins-circleci-vault-integrations/) — integración de Jenkins y CircleCI con Vault para secretos de pipeline
