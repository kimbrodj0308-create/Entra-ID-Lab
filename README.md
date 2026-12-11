# Entra-ID-Lab
Hands-on Microsoft Entra ID identity and access management lab: joiner/mover/leaver automation with Graph PowerShell, RBAC, Conditional Access, PIM, access reviews, SAML/OIDC SSO, SCIM and identity hygiene reporting.
A hands-on lab where I build and automate the identity lifecycle in **Microsoft Entra ID** the way an enterprise IAM team runs it: from a new hire's first day to a same-day termination.

Everything runs in a personal lab tenant with fake data. Each module solves a real IAM problem, includes working scripts or configuration, and documents the decisions behind it.

## Why this project
Identity is the main security boundary in cloud environments. Most breaches involve stolen credentials, leftover access or too much privilege. This lab practises the controls that prevent that: automated provisioning and deprovisioning, least privilege, strong authentication and regular access reviews.

## What's inside
| Module | Focus | Key skills |
|---|---|---|
| 01 | Tenant setup | Admin model, break-glass accounts, Microsoft Graph PowerShell |
| 02 | Users from an HR feed | Bulk provisioning from CSV, idempotent scripts |
| 03 | Joiner / mover / leaver automation | Lifecycle automation, session revocation, audit logging |
| 04 | Role-based access | Dynamic groups, group-based licensing, role matrix |
| 05 | Conditional Access | MFA, legacy auth blocking, risk-based policies, What If testing |
| 06 | Privileged access | PIM, just-in-time admin roles, access reviews |
| 07 | SSO with SAML | Federation, assertion analysis, troubleshooting |
| 08 | OIDC app and SCIM | MSAL, app roles, automated provisioning |
| 09 | Identity hygiene reports | Inactive accounts, MFA gaps, standing privilege, KQL |
| 10 | Hybrid identity and capstone | AD sync, end-to-end demo |

## Tech stack
Microsoft Entra ID · Microsoft Graph PowerShell · Conditional Access · Privileged Identity Management · Entitlement Management · SAML 2.0 · OpenID Connect · MSAL · SCIM · KQL / Log Analytics

## Roadmap
- [ ] 01 Tenant setup
- [ ] 02 Users from an HR feed
- [ ] 03 Joiner / mover / leaver automation
- [ ] 04 Role-based access
- [ ] 05 Conditional Access
- [ ] 06 Privileged access
- [ ] 07 SSO with SAML
- [ ] 08 OIDC app and SCIM
- [ ] 09 Identity hygiene reports
- [ ] 10 Hybrid identity and capstone

## Safety
All users and data are fictional. No tenant IDs, secrets or credentials are stored in this repo.
