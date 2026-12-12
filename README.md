<p align="center">
  <img src="./assets/banner.svg" alt="Awesome Security & Access Governance Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome Security & Access Governance

## 🔐 Top Security & Access Governance Ecosystem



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



## Sector Overview & Market Dynamics

The global Identity and Access Management (IAM) market is estimated at **$27.5B–$29.7B** in 2026 (with the Identity Governance and Administration [IGA] sub-segment at **$9.6B–$10.7B**). The sector is **moderately concentrated and consolidating** at the top—led by platform giants like Microsoft, Okta, and CrowdStrike—while remaining **fragmented across specialized niches** such as CIEM, non-human identity security, and automated compliance.

## SaaS/Hosted Platforms

| Platform | Description | Starting Price | Free Tier / Trial Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Microsoft Entra](https://microsoft.com)** | Comprehensive cloud identity and access governance suite offering Conditional Access, Privileged Identity Management (PIM), and entitlement management. | **$7/user/month** (Entra ID P1, billed annually); P2 at **$10/user/month** | **Free Tier** included with Azure/M365 (core directory, SSO, basic reports); **30-day free trial** for P1/P2/Entra Suite | **~$3T+ market cap** / **$245B+ annual revenue** (Public: MSFT) |
| **[CrowdStrike Falcon Identity Protection](https://crowdstrike.com)** | Real-time identity threat detection and access governance platform preventing credential-based attacks, lateral movement, and privilege escalation. | **$184.99/device/year** (Falcon Enterprise base) + per-identity add-on quote | **15-day free trial** of the Falcon platform including Next-Gen Identity Security | **~$80B+ market cap** / **~$3.9B+ ARR** (Public: CRWD) |
| **[Wiz (CIEM & Cloud Security Graph)](https://wiz.io)** | Cloud-native security platform featuring CIEM to detect over-privileged IAM identities, toxic permission paths, and exposed secrets. | **~$24,000/year** (baseline tier covering up to ~100 cloud workloads) | **30-day free Proof of Concept (POC)** with full agentless CIEM risk-graph mapping | **$32B acquisition** (Google, Mar 2026) / **$1B+ ARR** |
| **[Okta (Identity Governance & Workforce Identity)](https://okta.com)** | Enterprise Identity Cloud uniting SSO, adaptive MFA, Universal Directory, Lifecycle Management (SCIM), and access certifications. | **$6/user/month** (Starter Suite, billed annually; **$1,500/yr** minimum) | **30-day free trial** (capped at ~10 users, 5 workflows, 1,000 executions) | **~$15B+ market cap** / **~$2.6B+ annual revenue** (Public: OKTA) |
| **[Sage Security Center](https://sage.com)** | Centralized security and access governance portal across Sage business cloud products providing role-based permissions and 2FA management. | **$25/month** (Sage Accounting Small Business; Enterprise Intacct from ~$700+/mo) | **30-day free trial** on cloud products; limited free tier for sole traders | **~$14B market cap** (£11.5B) / **~$3.5B annual revenue** (Public: LON:SGE) |
| **[Xero Security Center](https://xero.com)** | Centralized account security and access governance hub for small businesses featuring MFA enforcement, session monitoring, and role permissions. | **$25/month** (Early plan, US) | **30-day free trial** with full feature access (no permanent free tier) | **~$8.5B+ market cap** (A$13.5B) / **NZ$1.7B+ revenue** (Public: ASX:XRO) |
| **[1Password (Enterprise & Extended Access Management)](https://1password.com)** | Enterprise credential, secret, and access governance platform protecting shared vaults, SSH keys, API tokens, and SaaS discovery. | **$8.99/user/month** (Business, billed annually); Teams Starter at **$24.95/mo** (up to 10 users) | **14-day free trial** for Business/Enterprise evaluations (no permanent free tier) | **$6.8B valuation** / **$100M+ ARR** (Private) |
| **[Vanta](https://vanta.com)** | Automated trust management and access governance platform continuously monitoring employee access reviews, MFA coverage, and offboarding. | **~$14,000/year** (Essentials tier, 1–20 employees, single framework) | **No self-serve free tier or trial**; gated behind a guided sales demo | **$4.2B valuation** / **~$220M revenue** (Private, Series D) |
| **[JumpCloud](https://jumpcloud.com)** | Open directory and access governance platform unifying SSO, MFA, cloud LDAP/RADIUS, user lifecycle provisioning, and device trust policies. | **$9/user/month** (Device Management) or **$11/user/month** (SSO & MFA, billed annually) | **30-day free trial** for new accounts (legacy 10-user/10-device free tier phased out) | **$2.63B valuation** (Private, Series F) |
| **[Drata](https://drata.com)** | Continuous security and compliance automation platform streamlining periodic user access reviews, identity provider audits, and control evidence. | **~$7,500–$15,000/year** (Foundation / SOC 2 Jumpstart for <50 employees) | **No self-serve free tier or trial**; gated behind a sales consultation & demo | **~$2B valuation** (Private, Series C) |



## 🚀 Open-Source GitHub Projects

- **[Vaultwarden (`dani-garcia/vaultwarden`)](https://github.com/dani-garcia/vaultwarden)** [![GitHub_Stars](https://img.shields.io/github/stars/dani-garcia/vaultwarden?style=social&color=white)](https://github.com/dani-garcia/vaultwarden/stargazers)  
  Lightweight, self-hosted Bitwarden-compatible open-source password and credential management server written in Rust, supporting organization vaults, collections, MFA, and RBAC.

- **[Keycloak (`keycloak/keycloak`)](https://github.com/keycloak/keycloak)** [![GitHub_Stars](https://img.shields.io/github/stars/keycloak/keycloak?style=social&color=white)](https://github.com/keycloak/keycloak/stargazers)  
  CNCF incubating industry-standard open-source Identity and Access Management (IAM) server providing SAML 2.0, OIDC, LDAP/AD federation, fine-grained authorization, and admin audit logs.

- **[HashiCorp Vault (`hashicorp/vault`)](https://github.com/hashicorp/vault)** [![GitHub_Stars](https://img.shields.io/github/stars/hashicorp/vault?style=social&color=white)](https://github.com/hashicorp/vault/stargazers)  
  Industry-leading secrets management and identity-based access governance platform for dynamic credentials, encryption-as-a-service, and policy-driven access control.

- **[Infisical (`Infisical/infisical`)](https://github.com/Infisical/infisical)** [![GitHub_Stars](https://img.shields.io/github/stars/Infisical/infisical?style=social&color=white)](https://github.com/Infisical/infisical/stargazers)  
  Modern open-source secret management and access governance platform centralizing API keys, dynamic database credentials, PKI certificates, and team access controls.

- **[NetBird (`netbirdio/netbird`)](https://github.com/netbirdio/netbird)** [![GitHub_Stars](https://img.shields.io/github/stars/netbirdio/netbird?style=social&color=white)](https://github.com/netbirdio/netbird/stargazers)  
  Open-source zero-trust networking and access governance platform combining WireGuard mesh VPN with SSO/IdP-driven peer access policies and posture checks.

- **[Authelia (`authelia/authelia`)](https://github.com/authelia/authelia)** [![GitHub_Stars](https://img.shields.io/github/stars/authelia/authelia?style=social&color=white)](https://github.com/authelia/authelia/stargazers)  
  Lightweight open-source authentication and authorization server adding 2FA/WebAuthn and fine-grained access rules to reverse proxies (Traefik, NGINX, Caddy).

- **[authentik (`goauthentik/authentik`)](https://github.com/goauthentik/authentik)** [![GitHub_Stars](https://img.shields.io/github/stars/goauthentik/authentik?style=social&color=white)](https://github.com/goauthentik/authentik/stargazers)  
  Modern, flexible open-source Identity Provider featuring visual access-control policies, SAML/OIDC/LDAP/RADIUS, SCIM provisioning, and forward-auth proxy governance.

- **[Teleport Community Edition (`gravitational/teleport`)](https://github.com/gravitational/teleport)** [![GitHub_Stars](https://img.shields.io/github/stars/gravitational/teleport?style=social&color=white)](https://github.com/gravitational/teleport/stargazers)  
  Open-source zero-trust infrastructure access and Privileged Access Management (PAM) platform governing SSH, Kubernetes, database, and internal web access with session recording.

- **[Bitwarden Server (`bitwarden/server`)](https://github.com/bitwarden/server)** [![GitHub_Stars](https://img.shields.io/github/stars/bitwarden/server?style=social&color=white)](https://github.com/bitwarden/server/stargazers)  
  Official open-source enterprise password and credential management server supporting shared organization vaults, collections, RBAC, MFA, and audit logs.

- **[Casbin (`casbin/casbin`)](https://github.com/casbin/casbin)** [![GitHub_Stars](https://img.shields.io/github/stars/casbin/casbin?style=social&color=white)](https://github.com/casbin/casbin/stargazers)  
  Powerful, multi-language open-source authorization library supporting ACL, RBAC, ABAC, and domain-tenant access models with persistent policy adapters.

- **[ZITADEL (`zitadel/zitadel`)](https://github.com/zitadel/zitadel)** [![GitHub_Stars](https://img.shields.io/github/stars/zitadel/zitadel?style=social&color=white)](https://github.com/zitadel/zitadel/stargazers)  
  Cloud-native, multi-tenant open-source identity infrastructure written in Go with immutable event-sourced audit trails, Passkeys/WebAuthn, and delegated B2B org administration.

- **[Ory Kratos (`ory/kratos`)](https://github.com/ory/kratos)** [![GitHub_Stars](https://img.shields.io/github/stars/ory/kratos?style=social&color=white)](https://github.com/ory/kratos/stargazers)  
  Cloud-native, headless open-source identity and user management system handling authentication, MFA, WebAuthn, and customizable identity schemas.

- **[Open Policy Agent (`open-policy-agent/opa`)](https://github.com/open-policy-agent/opa)** [![GitHub_Stars](https://img.shields.io/github/stars/open-policy-agent/opa?style=social&color=white)](https://github.com/open-policy-agent/opa/stargazers)  
  CNCF graduated Policy-as-Code engine enforcing unified RBAC/ABAC access governance across APIs, Kubernetes, and cloud infrastructure.

- **[Dex (`dexidp/dex`)](https://github.com/dexidp/dex)** [![GitHub_Stars](https://img.shields.io/github/stars/dexidp/dex?style=social&color=white)](https://github.com/dexidp/dex/stargazers)  
  Open-source OpenID Connect (OIDC) identity and federation provider acting as a portal to other identity providers via pluggable connectors.

- **[OpenBao (`openbao/openbao`)](https://github.com/openbao/openbao)** [![GitHub_Stars](https://img.shields.io/github/stars/openbao/openbao?style=social&color=white)](https://github.com/openbao/openbao/stargazers)  
  Linux Foundation open-source secrets and identity-based access management engine (HashiCorp Vault fork) providing dynamic short-lived credentials, encryption-as-a-service, and policy governance.

- **[Fleet (`fleetdm/fleet`)](https://github.com/fleetdm/fleet)** [![GitHub_Stars](https://img.shields.io/github/stars/fleetdm/fleet?style=social&color=white)](https://github.com/fleetdm/fleet/stargazers)  
  Open-source osquery device governance platform verifying workstation disk encryption, OS patch posture, local admin accounts, and MDM compliance for zero-trust access.

- **[SpiceDB (`authzed/spicedb`)](https://github.com/authzed/spicedb)** [![GitHub_Stars](https://img.shields.io/github/stars/authzed/spicedb?style=social&color=white)](https://github.com/authzed/spicedb/stargazers)  
  Open-source, horizontally scalable Zanzibar-inspired permissions database engineered for low-latency, auditable fine-grained authorization checks across microservices.

- **[OpenFGA (`openfga/openfga`)](https://github.com/openfga/openfga)** [![GitHub_Stars](https://img.shields.io/github/stars/openfga/openfga?style=social&color=white)](https://github.com/openfga/openfga/stargazers)  
  CNCF sandbox high-performance fine-grained authorization engine inspired by Google Zanzibar—allowing developers to model relationship-based access control (ReBAC) across apps.

- **[Passbolt (`passbolt/passbolt_api`)](https://github.com/passbolt/passbolt_api)** [![GitHub_Stars](https://img.shields.io/github/stars/passbolt/passbolt_api?style=social&color=white)](https://github.com/passbolt/passbolt_api/stargazers)  
  Self-hosted, OpenPGP-based open-source team password and credential manager built for DevOps and security teams.

- **[Permit.io OPAL (`permitio/opal`)](https://github.com/permitio/opal)** [![GitHub_Stars](https://img.shields.io/github/stars/permitio/opal?style=social&color=white)](https://github.com/permitio/opal/stargazers)  
  Open-source real-time policy and data administration layer keeping OPA and Cedar authorization agents in sync with application state.

- **[Pomerium (`pomerium/pomerium`)](https://github.com/pomerium/pomerium)** [![GitHub_Stars](https://img.shields.io/github/stars/pomerium/pomerium?style=social&color=white)](https://github.com/pomerium/pomerium/stargazers)  
  Open-source identity-aware access proxy enforcing zero-trust, context-aware access governance and device/identity verification in front of internal web applications.

- **[CISO Assistant (`intuitem/ciso-assistant-community`)](https://github.com/intuitem/ciso-assistant-community)** [![GitHub_Stars](https://img.shields.io/github/stars/intuitem/ciso-assistant-community?style=social&color=white)](https://github.com/intuitem/ciso-assistant-community/stargazers)  
  Modern open-source GRC platform (Vanta/Drata alternative) tracking SOC 2 and ISO 27001 access-control compliance, periodic access reviews, and risk registers.

- **[Cerbos (`cerbos/cerbos`)](https://github.com/cerbos/cerbos)** [![GitHub_Stars](https://img.shields.io/github/stars/cerbos/cerbos?style=social&color=white)](https://github.com/cerbos/cerbos/stargazers)  
  Open-source decoupled access control and authorization layer enabling context-aware RBAC/ABAC policies for applications and microservices.

- **[Cartography (`cartography-cncf/cartography`)](https://github.com/cartography-cncf/cartography)** [![GitHub_Stars](https://img.shields.io/github/stars/cartography-cncf/cartography?style=social&color=white)](https://github.com/cartography-cncf/cartography/stargazers)  
  CNCF open-source asset and identity graph tool consolidating cloud IAM users, roles, groups, and permissions into Neo4j to uncover Wiz-style over-privileged access paths.

- **[HashiCorp Boundary (`hashicorp/boundary`)](https://github.com/hashicorp/boundary)** [![GitHub_Stars](https://img.shields.io/github/stars/hashicorp/boundary?style=social&color=white)](https://github.com/hashicorp/boundary/stargazers)  
  Open-source identity-based Privileged Access Management (PAM) system automating dynamic host/service access and credential brokering without exposing underlying network credentials.

- **[Policy Sentry (`salesforce/policy_sentry`)](https://github.com/salesforce/policy_sentry)** [![GitHub_Stars](https://img.shields.io/github/stars/salesforce/policy_sentry?style=social&color=white)](https://github.com/salesforce/policy_sentry/stargazers)  
  Open-source Cloud Infrastructure Entitlement Management (CIEM) tool generating least-privilege AWS IAM policies based on access levels rather than manual wildcard permissions.

- **[MidPoint (`Evolveum/midpoint`)](https://github.com/Evolveum/midpoint)** [![GitHub_Stars](https://img.shields.io/github/stars/Evolveum/midpoint?style=social&color=white)](https://github.com/Evolveum/midpoint/stargazers)  
  Leading enterprise-grade open-source Identity Governance and Administration (IGA) platform automating user provisioning, role mining, RBAC policies, and periodic access certifications.

- **[Apache Syncope (`apache/syncope`)](https://github.com/apache/syncope)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/syncope?style=social&color=white)](https://github.com/apache/syncope/stargazers)  
  Mature Apache top-level open-source digital identity management and governance system handling provisioning, reconciliation, compliance workflows, and fine-grained entitlements.

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Security-Access-Governance&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Security-Access-Governance&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Security & Access Governance**! 🙏  
If you find this curated list helpful, please consider:
- ⭐ **Starring** this repository to help others discover it
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your security, IAM, and DevSecOps peers

☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**
