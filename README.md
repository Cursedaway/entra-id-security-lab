# Entra ID Identity & Endpoint Security Lab

Hands-on lab securing a Microsoft Entra ID tenant and a Windows endpoint, and monitoring both with **Wazuh SIEM**. I built it to practise the day-to-day work of an IT Security Specialist in a Microsoft environment: identity hardening, privileged access, event triage, vulnerability management and access reviews.

> Status: 🚧 in progress

## Architecture

```
 Microsoft Entra ID (tenant)                 Home lab (VMware Workstation)
 ┌──────────────────────────┐   Graph API   ┌──────────────────────────────┐
 │ Users, groups, roles     │ ────────────▶ │ Ubuntu 24.04 – Wazuh manager │
 │ Security Defaults (MFA)  │  audit logs   │  custom rules, dashboards    │
 │ Audit logs               │               └──────────────▲───────────────┘
 └──────────────────────────┘                              │ agent
                                               ┌───────────┴──────────────┐
                                               │ Windows endpoint         │
                                               │ SCA (CIS), vuln detection│
                                               └──────────────────────────┘
```

## What this lab covers

| Area | What I did | Doc |
|---|---|---|
| Identity baseline | Users with departments, security groups, break-glass account | [01](docs/01-identity-baseline.md) |
| Privileged access | Least-privilege roles, dedicated cloud admin (PIM design for P2) | [01](docs/01-identity-baseline.md) |
| MFA | Security Defaults (Conditional Access design for P1/P2) | [01](docs/01-identity-baseline.md) |
| Log collection | Entra ID audit logs → Wazuh via Microsoft Graph (least-privilege app) | [02](docs/02-logs-to-wazuh.md) |
| Detections & triage | Custom Wazuh rules, simulated attacks, triage write-ups | 03 – coming |
| Endpoint & vulnerabilities | CIS benchmark (SCA), vulnerability detection, hardening | 04 – coming |
| Automation | PowerShell access-review export | 04 – coming |
| Compliance | NIS2 control mapping | 05 – coming |

## Tools

Microsoft Entra ID (Free) · Security Defaults · Wazuh 4.x · Ubuntu 24.04 · Windows · VMware Workstation · PowerShell / Microsoft Graph

## Progress

- [x] Day 1 – Identity baseline
- [x] Day 2 – Entra ID logs in Wazuh
- [ ] Day 3 – Detections + triage
- [ ] Day 4 – Endpoint, vulnerabilities, access-review script
- [ ] Day 5 – NIS2 mapping, lessons learned

## Repository layout

```
docs/      step-by-step write-ups
images/    screenshots (personal data blurred)
scripts/   PowerShell / automation
wazuh/     Wazuh config snippets and custom rules
```
