# Awesome-Security-Access-Governance

# Top Security & Access Governance Ecosystem

**Curated List of SaaS/Enterprise Platforms & Open-Source GitHub Projects**  
*Focused on Identity Governance & Administration (IGA), Zero-Trust Access Control, Privileged Access Management (PAM), Enterprise Password Vaults, Fine-Grained Authorization (ReBAC/ABAC) & Compliance Access Reviews*  
**Last updated: December 2026**

This repository tracks notable **SaaS/enterprise platforms** and **open-source projects** for **Security & Access Governance**. These systems manage who has access to what across cloud infrastructure, SaaS apps, internal services, and databases—enforcing least-privilege RBAC/ABAC/ReBAC policies, automating user onboarding/offboarding (SCIM), governing secrets and credentials, and running periodic compliance access reviews.

**Examples** include Xero Security Center, Okta, Vanta, Drata, CrowdStrike, Microsoft Entra ID & Permissions Management, JumpCloud, 1Password, Sage Security Center, and Wiz (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for Identity Governance & Administration (IGA), open-source Identity Providers (IdPs), Zero-Trust Privileged Access Management (PAM), self-hosted enterprise password/secrets vaults, Zanzibar-style fine-grained authorization engines, and GRC access-review platforms — ideal for IAM architects, security engineers, DevSecOps teams, and compliance leads.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Xero Security Center](https://xero.com)**  
  Centralized account security and access governance hub for small businesses featuring MFA enforcement, active session monitoring, user role permissions, and advisor access controls.

- **[Okta (Identity Governance & Workforce Identity)](https://okta.com)**  
  Enterprise Identity Cloud uniting SSO, adaptive MFA, Universal Directory, Lifecycle Management (SCIM), access certifications, and privileged access workflows.

- **[Vanta](https://vanta.com)**  
  Automated trust management and access governance platform continuously monitoring employee access reviews, MFA coverage, offboarding, and least-privilege controls for SOC 2 and ISO 27001.

- **[Drata](https://drata.com)**  
  Continuous security and compliance automation platform streamlining periodic user access reviews, identity provider audits, and security control evidence.

- **[CrowdStrike Falcon Identity Protection](https://crowdstrike.com)**  
  Real-time identity threat detection and access governance platform preventing credential-based attacks, lateral movement, and privilege escalation across hybrid Active Directory and Entra ID.

- **[Microsoft Entra (ID, Permissions Management & ID Governance)](https://microsoft.com)**  
  Comprehensive cloud identity and access governance suite offering Conditional Access, Privileged Identity Management (PIM), entitlement management, and multi-cloud CIEM.

- **[JumpCloud](https://jumpcloud.com)**  
  Open directory and access governance platform unifying SSO, MFA, cloud LDAP/RADIUS, user lifecycle provisioning, and cross-platform device trust policies.

- **[1Password (Enterprise Password Manager & Extended Access Management)](https://1password.com)**  
  Enterprise credential, secret, and access governance platform protecting shared vaults, SSH keys, API tokens, and SaaS discovery with device posture checks.

- **[Sage Security Center](https://sage.com)**  
  Centralized security and access governance portal across Sage business cloud products providing role-based permissions, 2FA management, and security compliance guidance.

- **[Wiz (CIEM & Cloud Security Graph)](https://wiz.io)**  
  Cloud-native security platform featuring Cloud Infrastructure Entitlement Management (CIEM) to detect over-privileged IAM identities, toxic permission paths, and exposed secrets.

## Open-Source GitHub Projects

- **[MidPoint (`Evolveum/midpoint`)](https://github.com)**  
  Leading enterprise-grade open-source Identity Governance and Administration (IGA) platform automating user provisioning, role mining, RBAC policies, and periodic access certifications.

- **[Apache Syncope (`apache/syncope`)](https://github.com)**  
  Mature Apache top-level open-source digital identity management and governance system handling provisioning, reconciliation, compliance workflows, and fine-grained entitlements.

- **[Keycloak (`keycloak/keycloak`)](https://github.com)**  
  CNCF incubating industry-standard open-source Identity and Access Management (IAM) server providing SAML 2.0, OIDC, LDAP/AD federation, fine-grained authorization, and admin audit logs.

- **[authentik (`goauthentik/authentik`)](https://github.com)**  
  Modern, flexible open-source Identity Provider featuring visual access-control policies, SAML/OIDC/LDAP/RADIUS, SCIM provisioning, and forward-auth proxy governance.

- **[ZITADEL (`zitadel/zitadel`)](https://github.com)**  
  Cloud-native, multi-tenant open-source identity infrastructure written in Go with immutable event-sourced audit trails, Passkeys/WebAuthn, and delegated B2B org administration.

- **[Vaultwarden (`dani-garcia/vaultwarden`) & Bitwarden Server (`bitwarden/server`)](https://github.com)**  
  Self-hosted open-source enterprise password and credential management servers (1Password alternatives) supporting shared organization vaults, collections, RBAC, MFA, and audit logs.

- **[Infisical (`Infisical/infisical`)](https://github.com)**  
  Modern open-source secret management and access governance platform centralizing API keys, dynamic database credentials, PKI certificates, and team access controls.

- **[OpenBao (`openbao/openbao`)](https://github.com)**  
  Linux Foundation open-source secrets and identity-based access management engine (HashiCorp Vault fork) providing dynamic short-lived credentials, encryption-as-a-service, and policy governance.

- **[Teleport Community Edition (`gravitational/teleport`)](https://github.com)**  
  Open-source zero-trust infrastructure access and Privileged Access Management (PAM) platform governing SSH, Kubernetes, database, and internal web access with session recording.

- **[HashiCorp Boundary (`hashicorp/boundary`)](https://github.com)**  
  Open-source identity-based Privileged Access Management (PAM) system automating dynamic host/service access and credential brokering without exposing underlying network credentials.

- **[OpenFGA (`openfga/openfga`)](https://github.com)**  
  CNCF sandbox high-performance fine-grained authorization engine inspired by Google Zanzibar—allowing developers to model relationship-based access control (ReBAC) across apps.

- **[SpiceDB (`authzed/spicedb`)](https://github.com)**  
  Open-source, horizontally scalable Zanzibar-inspired permissions database engineered for low-latency, auditable fine-grained authorization checks across microservices.

- **[Permit.io OPAL (`permitio/opal`) & Open Policy Agent (`open-policy-agent/opa`)](https://github.com)**  
  CNCF graduated Policy-as-Code engine (OPA) and real-time policy/data administration layer (OPAL) enforcing unified RBAC/ABAC access governance across APIs and infrastructure.

- **[Casbin (`casbin/casbin`)](https://github.com)**  
  Powerful, multi-language open-source authorization library supporting ACL, RBAC, ABAC, and domain-tenant access models with persistent policy adapters.

- **[Pomerium (`pomerium/pomerium`)](https://github.com)**  
  Open-source identity-aware access proxy enforcing zero-trust, context-aware access governance and device/identity verification in front of internal web applications.

- **[Authelia (`authelia/authelia`)](https://github.com)**  
  Lightweight open-source authentication and authorization server adding 2FA/WebAuthn and fine-grained access rules to reverse proxies (Traefik, NGINX, Caddy).

- **[CISO Assistant (`intuitem/ciso-assistant-community`)](https://github.com)**  
  Modern open-source GRC platform (Vanta/Drata alternative) tracking SOC 2 and ISO 27001 access-control compliance, periodic access reviews, and risk registers.

- **[Cartography (`cartography-cncf/cartography`)](https://github.com)**  
  CNCF open-source asset and identity graph tool consolidating cloud IAM users, roles, groups, and permissions into Neo4j to uncover Wiz-style over-privileged access paths.

- **[Policy Sentry (`salesforce/policy_sentry`)](https://github.com)**  
  Open-source Cloud Infrastructure Entitlement Management (CIEM) tool generating least-privilege AWS IAM policies based on access levels rather than manual wildcard permissions.

- **[Fleet (`fleetdm/fleet`)](https://github.com)**  
  Open-source osquery device governance platform verifying workstation disk encryption, OS patch posture, local admin accounts, and MDM compliance for zero-trust access.

### Additional Strong Open-Source Options

- **[Passbolt (`passbolt/passbolt_api`)](https://github.com)** for a self-hosted, OpenPGP-based open-source team password and credential manager built for DevOps and security teams.
