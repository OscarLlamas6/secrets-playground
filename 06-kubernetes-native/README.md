# 06 — Kubernetes Native

Mecanismos nativos de Kubernetes para gestionar y distribuir secretos a los workloads sin herramientas externas.

## Métodos

- [01-k8s-secrets-native](01-k8s-secrets-native/) — Secret objects nativos de K8s (base64, no cifrado por defecto)
- [02-k8s-secrets-kms-encryption](02-k8s-secrets-kms-encryption/) — cifrado en reposo del etcd con KMS provider
- [03-projected-volumes-sa-tokens](03-projected-volumes-sa-tokens/) — tokens de ServiceAccount de corta duración vía projected volumes
