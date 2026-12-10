# 01 – Identity baseline

**Goal:** build a realistic, least-privilege identity setup in Entra ID that generates audit events for the SIEM.

## 1. Licence

Activated a **Microsoft Entra ID P2 trial** (30 days). P2 unlocks Conditional Access, PIM and sign-in log export.

![Licence](../images/01-licence.png)

## 2. Users

| User | Department | Job title | Purpose |
|---|---|---|---|
| Test User 01 | Finance | Accountant | Standard user |
| Test User 02 | HR | HR Specialist | Standard user |
| Test User 03 | IT | Helpdesk Technician | Privileged (eligible) user |
| Break Glass | IT | Emergency access | Emergency Global Admin |

Every user has a department, job title and usage location (CZ). Groups and reports depend on these fields.

![Users](../images/01-users.png)

## 3. Security groups

| Group | Members | Use |
|---|---|---|
| SG-Finance | Test User 01 | Access to finance resources |
| SG-HR | Test User 02 | Access to HR resources |
| SG-IT-Helpdesk | Test User 03 | IT support |
| SG-CA-Exclude-BreakGlass | Break Glass | Excluded from Conditional Access |

Access goes to groups, not to individual users. That makes access reviews simpler.

![Groups](../images/01-groups.png)

## 4. Privileged access (PIM)

- Test User 03 → **Helpdesk Administrator**, *eligible* (not active) via PIM
- Activation requires MFA and a justification, maximum 2 hours
- There is no standing admin access except the break-glass account

**Why:** a stolen account without a permanently active role does far less damage. This also supports NIS2 requirements on access control.

![PIM](../images/01-pim.png)

## 5. Break-glass account

- Cloud-only `@*.onmicrosoft.com` account with a permanent Global Administrator role
- Long random password stored offline
- Excluded from Conditional Access so a misconfigured policy cannot lock out the tenant
- Any sign-in with it = high-severity alert (detection in doc 03)

## 6. Conditional Access – require MFA

| Setting | Value |
|---|---|
| Name | CA01 – Require MFA for all users |
| Users | All users, **exclude** SG-CA-Exclude-BreakGlass |
| Resources | All cloud apps |
| Grant | Require MFA |
| State | Report-only → On after testing |

Security Defaults was turned off first, because it cannot run alongside Conditional Access.

![Conditional Access](../images/01-ca-mfa.png)

## Result

- 4 users, 4 groups, 0 standing admins except break-glass
- MFA enforced by policy
- Every change appears in the Entra **audit log**, which feeds into Wazuh in [doc 02](02-logs-to-wazuh.md)

![Audit log](../images/01-audit-log.png)
