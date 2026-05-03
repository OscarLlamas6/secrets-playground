# 08 — Identity-Based Access

Acceso a secretos basado en identidad del workload o del pipeline, eliminando credenciales estáticas.

## Métodos

- [01-aws-irsa](01-aws-irsa/) — roles IAM vinculados a ServiceAccounts de K8s en AWS
- [02-gcp-workload-identity](02-gcp-workload-identity/) — identidad de workload para acceso sin claves a APIs de GCP
- [03-azure-workload-identity](03-azure-workload-identity/) — identidad federada para workloads en Azure sin secretos estáticos
- [04-spiffe-spire](04-spiffe-spire/) — estándar de identidad criptográfica para workloads (SVID/X.509)
- [05-oidc-federation-github-actions](05-oidc-federation-github-actions/) — acceso a cloud sin secretos estáticos desde GitHub Actions vía OIDC
- [06-vault-agent-auto-auth](06-vault-agent-auto-auth/) — autenticación automática de Vault Agent con métodos de identidad
