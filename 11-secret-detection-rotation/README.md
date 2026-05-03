# 11 — Secret Detection & Rotation

Herramientas para detectar secretos expuestos en código y repositorios, y mecanismos de rotación automática.

## Métodos

- [01-git-secrets-detect-secrets](01-git-secrets-detect-secrets/) — hooks pre-commit para prevenir commits de secretos
- [02-gitleaks](02-gitleaks/) — escáner de secretos en git con reglas configurables y modo CI
- [03-trufflehog](03-trufflehog/) — búsqueda de secretos con alta entropía en historial git y fuentes externas
- [04-vault-dynamic-secrets-rotation](04-vault-dynamic-secrets-rotation/) — generación de credenciales dinámicas de corta duración con Vault
