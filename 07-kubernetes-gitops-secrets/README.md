# 07 — Kubernetes GitOps Secrets

Operadores y patrones para gestionar secretos en flujos GitOps, manteniendo los manifiestos en git de forma segura.

## Métodos

- [01-sealed-secrets](01-sealed-secrets/) — cifra K8s Secrets en SealedSecrets versionables en git
- [02-sops-flux-argo](02-sops-flux-argo/) — descifrado automático de SOPS en pipelines Flux y ArgoCD
- [03-external-secrets-operator](03-external-secrets-operator/) — sincroniza secretos desde gestores externos a K8s Secrets
- [04-secrets-store-csi-driver](04-secrets-store-csi-driver/) — monta secretos de gestores externos como volúmenes CSI
- [05-reloader](05-reloader/) — recarga automática de Deployments al cambiar ConfigMaps o Secrets
