# 01 – Identity baseline

**Goal:** build a realistic, least-privilege identity setup in Entra ID that generates audit events for the SIEM.

## 1. Licence – working within Entra ID Free

The tenant runs **Microsoft Entra ID Free**. I tried to get a P2 trial, but:

- Entra admin center: *Try/Buy* is disabled, because licence management has moved to the M365 admin center
- My personal Microsoft account (`#EXT#` guest-style member) is rejected by the M365 admin center
- A native cloud admin account could open the M365 admin center, but no P2 trial was available for this tenant

So the lab uses only free features. Where P2 would be the right production choice, I describe it in the sections called **"In production"**. Being clear about licensing limits is part of security design.

![Licence](../images/01-licence.png)

## 2. Dedicated cloud admin account

| Account | Type | Role | Why |
|---|---|---|---|
| Tad Mal | Personal MSA (`#EXT#`) | Global Admin (tenant creator) | Owner of the tenant |
| Lab Admin | Cloud-only `@*.onmicrosoft.com` | Global Administrator | Native admin account for administration |

**Why:** admin work should not run on a personal or daily account. A cloud-only admin account isn't affected if the personal or on-prem identity is compromised.

## 3. Users

| User | Department | Job title | Purpose |
|---|---|---|---|
| Test User 01 | Finance | Accountant | Standard user |
| Test User 02 | HR | HR Specialist | Standard user |
| Test User 03 | IT | Helpdesk Technician | Privileged user (least privilege) |

Every user has a department, job title and usage location (CZ). Groups, reports and access reviews depend on these fields.

![Users](../images/01-users.png)

## 4. Security groups

| Group | Members | Use |
|---|---|---|
| SG-Finance | Test User 01 | Access to finance resources |
| SG-HR | Test User 02 | Access to HR resources |
| SG-IT-Helpdesk | Test User 03 | IT support |

Access goes to groups, not to individual users. That makes access reviews simpler.

![Groups](../images/01-groups.png)

## 5. Least-privilege admin role

- Test User 03 → **Helpdesk Administrator**, not Global Administrator
- Helpdesk Administrator can reset passwords for non-admin users, which is all a helpdesk needs

![Role assignment](../images/01-role.png)

**In production (P2):** this role would be *eligible* through **Privileged Identity Management**, activated only for up to 2 hours with MFA and a justification. Nobody would hold permanently active admin access.

## 6. MFA – Security Defaults

Security Defaults is **enabled**. It forces every user to register MFA and requires MFA for administrators. Signing in with Lab Admin for the first time required MFA registration:

![Security Defaults MFA prompt](../images/01-security-defaults-mfa-prompt.png)

**In production (P1/P2):** Conditional Access policies replace Security Defaults:
- CA01 – require MFA for all users, excluding a break-glass group
- CA02 – block legacy authentication
- CA03 – require a compliant device (Intune) for admin portals
- Two break-glass accounts excluded from CA, with an alert on every sign-in

## Result

- 3 users with department metadata, 3 role-based groups
- 1 dedicated cloud admin and a least-privilege helpdesk role
- MFA enforced by Security Defaults
- Every change appears in the Entra **audit log**, which feeds into Wazuh in [doc 02](02-logs-to-wazuh.md)

![Audit log](../images/01-audit-log.png)
