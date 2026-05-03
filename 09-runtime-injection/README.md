# 09 — Runtime Injection

Inyección de secretos en tiempo de ejecución, sin que la aplicación los gestione directamente ni queden persistidos en el filesystem.

## Métodos

- [01-vault-agent-injector](01-vault-agent-injector/) — sidecar que inyecta secretos de Vault como archivos en el pod
- [02-vault-csi-provider](02-vault-csi-provider/) — monta secretos de Vault via CSI Driver en pods de K8s
- [03-doppler-cli-agent](03-doppler-cli-agent/) — inyecta secretos de Doppler como env vars al proceso hijo
- [04-infisical-agent](04-infisical-agent/) — agente de Infisical que inyecta y sincroniza secretos en runtime
