# Cryptex Vault 

Cryptex Vault is a secure secret management system inspired by HashiCorp Vault.
It is designed using a microservices architecture to handle authentication,
secret encryption, access control, and auditing.

---

## Architecture

![System Architecture](architecture/system-architecture.png)

All client requests pass through the API Gateway (port 8080).
The gateway validates JWTs and extracts user claims before routing requests.
Authentication and token generation are handled by the Auth Service.
Verified requests are forwarded to the Secret Service, where secrets are
encrypted using AES-GCM and stored securely.
All sensitive operations are logged via the Audit Service.

---

## Microservices Overview

| Service | Responsibility | Repository |
|------|----------------|------------|
| Auth Service | Authentication & JWT issuance | 🔗 [Link](https://github.com/akansha204/cryptexAuthService) |
| API Gateway | JWT validation & routing | 🔗 [Link](https://github.com/akansha204/cryptexApiGateway) |
| Secret Service | Encrypted secret storage | 🔗 [Link](https://github.com/akansha204/cryptexSecretService) |


---

## Security Highlights
- Centralized API Gateway entry point
- JWT-based authentication with claims propagation
- AES-GCM encryption for secrets
- TTL-based secret expiry and revocation
- Centralized audit logging

---

## Repository Structure
This repository serves as the **documentation and entry point** for Cryptex Vault.
Each microservice is developed and maintained in its own independent repository.

For service-level details, see `links.md`.
