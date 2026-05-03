# secrets-playground

Laboratorio práctico de ~55 formas de gestionar secretos en aplicaciones modernas (no solo Kubernetes).

Cada método tiene su propio directorio con un README explicativo, una carpeta `examples/` para código funcional y una carpeta `notes/` para apuntes y gotchas.

---

## Índice de categorías

| # | Categoría | Descripción | Métodos |
|---|-----------|-------------|:-------:|
| 01 | [Environment Variables](01-environment-variables/) | Variables de entorno: el enfoque más universal y portable, base del 12-Factor App | 4 |
| 02 | [Config Files](02-config-files/) | Archivos de configuración como portadores de credenciales, incluyendo el anti-patrón de texto plano | 3 |
| 03 | [Encryption at Rest](03-encryption-at-rest/) | Herramientas CLI para cifrar secretos dentro del repositorio git y poder versionarlos | 5 |
| 04 | [Secret Managers (Cloud)](04-secret-managers-cloud/) | Servicios gestionados de AWS, GCP, Azure y otros para almacenar y rotar secretos | 6 |
| 05 | [Secret Managers (Self-hosted)](05-secret-managers-selfhosted/) | Plataformas completas de secretos desplegables en infraestructura propia | 7 |
| 06 | [Kubernetes Native](06-kubernetes-native/) | Mecanismos nativos de K8s: Secret objects, cifrado KMS del etcd y SA tokens | 3 |
| 07 | [Kubernetes GitOps Secrets](07-kubernetes-gitops-secrets/) | Operadores y patrones para secretos en flujos GitOps sin exponer datos en git | 5 |
| 08 | [Identity-Based Access](08-identity-based-access/) | Acceso a secretos basado en identidad del workload, eliminando credenciales estáticas | 6 |
| 09 | [Runtime Injection](09-runtime-injection/) | Inyección de secretos en tiempo de ejecución sin que la app los gestione directamente | 4 |
| 10 | [Build-Time Secrets](10-build-time-secrets/) | Gestión segura de secretos en CI/CD evitando que queden en capas de imagen o logs | 4 |
| 11 | [Secret Detection & Rotation](11-secret-detection-rotation/) | Detección de secretos expuestos en repositorios y rotación automática de credenciales | 4 |
| 12 | [Advanced & Emerging](12-advanced-emerging/) | TEE, HSM, computación confidencial y credenciales efímeras JIT | 4 |

---

## Tabla comparativa

| Método | Categoría | Tipo | Versionable | Requiere infra | Caso de uso típico |
|--------|-----------|------|:-----------:|:--------------:|-------------------|
| dotenv files | Environment Variables | Pattern | Parcial | No | |
| System Environment Variables | Environment Variables | Pattern | No | No | |
| direnv / .envrc | Environment Variables | CLI tool | Parcial | No | |
| Docker --env / --env-file | Environment Variables | Pattern | Parcial | No | |
| Plaintext Config | Config Files | Anti-patrón | Sí | No | |
| Encrypted Config Files | Config Files | Pattern | Sí | No | |
| .netrc Credentials | Config Files | Pattern | No | No | |
| Mozilla SOPS | Encryption at Rest | CLI tool | Sí | No | |
| git-crypt | Encryption at Rest | CLI tool | Sí | No | |
| Ansible Vault | Encryption at Rest | CLI tool | Sí | No | |
| Blackbox | Encryption at Rest | CLI tool | Sí | No | |
| transcrypt | Encryption at Rest | CLI tool | Sí | No | |
| AWS Secrets Manager | Secret Managers (Cloud) | Cloud SaaS | No | No | |
| AWS SSM Parameter Store | Secret Managers (Cloud) | Cloud SaaS | No | No | |
| GCP Secret Manager | Secret Managers (Cloud) | Cloud SaaS | No | No | |
| Azure Key Vault | Secret Managers (Cloud) | Cloud SaaS | No | No | |
| Oracle Cloud Vault | Secret Managers (Cloud) | Cloud SaaS | No | No | |
| DigitalOcean Secrets | Secret Managers (Cloud) | Cloud SaaS | No | No | |
| HashiCorp Vault | Secret Managers (Self-hosted) | Self-hosted | No | Sí | |
| OpenBao | Secret Managers (Self-hosted) | Self-hosted | No | Sí | |
| Infisical | Secret Managers (Self-hosted) | Self-hosted / Cloud SaaS | No | Sí | |
| Bitwarden Secrets Manager | Secret Managers (Self-hosted) | Self-hosted / Cloud SaaS | No | Sí | |
| Doppler | Secret Managers (Self-hosted) | Cloud SaaS / Self-hosted | No | No | |
| Akeyless | Secret Managers (Self-hosted) | Cloud SaaS / Self-hosted | No | No | |
| CyberArk Conjur | Secret Managers (Self-hosted) | Self-hosted | No | Sí | |
| Kubernetes Secrets (nativo) | Kubernetes Native | Pattern | Parcial | Sí | |
| K8s Secrets + KMS Encryption | Kubernetes Native | Pattern | Parcial | Sí | |
| Projected Volumes & SA Tokens | Kubernetes Native | Pattern | Sí | Sí | |
| Sealed Secrets | Kubernetes GitOps Secrets | Operator | Sí | Sí | |
| SOPS + Flux / ArgoCD | Kubernetes GitOps Secrets | CLI tool + Operator | Sí | Sí | |
| External Secrets Operator | Kubernetes GitOps Secrets | Operator | Parcial | Sí | |
| Secrets Store CSI Driver | Kubernetes GitOps Secrets | Operator | Parcial | Sí | |
| Reloader | Kubernetes GitOps Secrets | Operator | Sí | Sí | |
| AWS IRSA | Identity-Based Access | Cloud SaaS + Pattern | Sí | Sí | |
| GCP Workload Identity | Identity-Based Access | Cloud SaaS + Pattern | Sí | Sí | |
| Azure Workload Identity | Identity-Based Access | Cloud SaaS + Pattern | Sí | Sí | |
| SPIFFE / SPIRE | Identity-Based Access | Self-hosted | Sí | Sí | |
| OIDC Federation (GitHub Actions) | Identity-Based Access | Pattern | Sí | No | |
| Vault Agent Auto-Auth | Identity-Based Access | Self-hosted | Sí | Sí | |
| Vault Agent Injector | Runtime Injection | Operator | Sí | Sí | |
| Vault CSI Provider | Runtime Injection | Operator | Sí | Sí | |
| Doppler CLI Agent | Runtime Injection | CLI tool | No | No | |
| Infisical Agent | Runtime Injection | CLI tool / Self-hosted | No | Sí | |
| GitHub Actions Secrets + OIDC | Build-Time Secrets | Cloud SaaS + Pattern | No | No | |
| GitLab CI Variables | Build-Time Secrets | Cloud SaaS | No | No | |
| Docker BuildKit --secret mount | Build-Time Secrets | Pattern | Sí | No | |
| Jenkins / CircleCI + Vault | Build-Time Secrets | Self-hosted / Cloud SaaS | Parcial | Sí | |
| git-secrets / detect-secrets | Secret Detection & Rotation | CLI tool | Sí | No | |
| Gitleaks | Secret Detection & Rotation | CLI tool | Sí | No | |
| TruffleHog | Secret Detection & Rotation | CLI tool | Sí | No | |
| Vault Dynamic Secrets & Rotation | Secret Detection & Rotation | Self-hosted | No | Sí | |
| Confidential Computing | Advanced & Emerging | Cloud SaaS / Pattern | No | Sí | |
| HSM / Cloud HSM | Advanced & Emerging | Cloud SaaS / Self-hosted | No | Sí | |
| TEE & Remote Attestation | Advanced & Emerging | Pattern | No | Sí | |
| JIT & Ephemeral Credentials | Advanced & Emerging | Pattern | No | Sí | |

---

## Progreso

### 01 — Environment Variables
- [ ] dotenv files
- [ ] System Environment Variables
- [ ] direnv / .envrc
- [ ] Docker --env / --env-file flags

### 02 — Config Files
- [ ] Plaintext Config (anti-patrón)
- [ ] Encrypted Config Files
- [ ] .netrc Credentials

### 03 — Encryption at Rest
- [ ] Mozilla SOPS
- [ ] git-crypt
- [ ] Ansible Vault
- [ ] Blackbox
- [ ] transcrypt

### 04 — Secret Managers (Cloud)
- [ ] AWS Secrets Manager
- [ ] AWS SSM Parameter Store
- [ ] GCP Secret Manager
- [ ] Azure Key Vault
- [ ] Oracle Cloud Vault
- [ ] DigitalOcean Secrets

### 05 — Secret Managers (Self-hosted)
- [ ] HashiCorp Vault
- [ ] OpenBao
- [ ] Infisical
- [ ] Bitwarden Secrets Manager
- [ ] Doppler
- [ ] Akeyless
- [ ] CyberArk Conjur

### 06 — Kubernetes Native
- [ ] Kubernetes Secrets (nativo)
- [ ] K8s Secrets con KMS Encryption
- [ ] Projected Volumes & ServiceAccount Tokens

### 07 — Kubernetes GitOps Secrets
- [ ] Sealed Secrets
- [ ] SOPS + Flux / ArgoCD
- [ ] External Secrets Operator
- [ ] Secrets Store CSI Driver
- [ ] Reloader

### 08 — Identity-Based Access
- [ ] AWS IRSA
- [ ] GCP Workload Identity
- [ ] Azure Workload Identity
- [ ] SPIFFE / SPIRE
- [ ] OIDC Federation (GitHub Actions)
- [ ] Vault Agent Auto-Auth

### 09 — Runtime Injection
- [ ] Vault Agent Injector
- [ ] Vault CSI Provider
- [ ] Doppler CLI Agent
- [ ] Infisical Agent

### 10 — Build-Time Secrets
- [ ] GitHub Actions Secrets + OIDC
- [ ] GitLab CI Variables
- [ ] Docker BuildKit --secret mount
- [ ] Jenkins / CircleCI + Vault

### 11 — Secret Detection & Rotation
- [ ] git-secrets / detect-secrets
- [ ] Gitleaks
- [ ] TruffleHog
- [ ] Vault Dynamic Secrets & Rotation

### 12 — Advanced & Emerging
- [ ] Confidential Computing
- [ ] HSM / Cloud HSM
- [ ] TEE & Remote Attestation
- [ ] JIT & Ephemeral Credentials

---

## Notas de seguridad

> **Este repositorio es educativo.** No commitear secretos reales bajo ninguna circunstancia. Usar siempre datos de ejemplo o credenciales de entornos de prueba desechables. Si por accidente se expone una credencial real, revocarla inmediatamente en el sistema de origen — eliminar el commit o el archivo no es suficiente, la clave debe invalidarse.
