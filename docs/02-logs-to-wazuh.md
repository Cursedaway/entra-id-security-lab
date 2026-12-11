# 02 – Entra ID audit logs in Wazuh

**Goal:** collect Microsoft Entra ID audit logs in Wazuh SIEM, so identity changes (new users, role and group changes, app registrations) can be monitored and alerted on.

## Architecture

```
Entra ID audit log ──(Microsoft Graph API, every 5 min)──▶ Wazuh manager (azure-logs module)
                                                             │
                                                             ▼
                                              rules ▶ alerts ▶ Wazuh dashboard
```

## 1. App registration (least privilege)

Wazuh signs in to Microsoft Graph as an **application**, using the client credentials flow, not as a user.

| Setting | Value | Why |
|---|---|---|
| App name | `wazuh-entra-logs` | Clear purpose, easy to audit |
| Account type | Single tenant | The app cannot be used from other tenants |
| Permission | `AuditLog.Read.All` – **Application** | Read-only, nothing else |
| Admin consent | Granted | Required for application permissions |
| Secret | 90-day expiry | Short-lived credential, rotation planned |

![API permissions](../images/02-api-permissions.png)

**Lesson learned:** I first added `AuditLog.Read.All` as a *Delegated* permission. Delegated permissions only work with a signed-in user, so a background service like Wazuh would get access denied. I removed it, **revoked the leftover consent** and added the *Application* version. An unused granted permission is still an attack surface.

## 2. Credentials on the Wazuh server

The client ID and secret are stored in a separate file that only root can read:

```bash
sudo mkdir -p /var/ossec/wodles/credentials
sudo nano /var/ossec/wodles/credentials/graph_credentials
sudo chmod 600 /var/ossec/wodles/credentials/graph_credentials
```

File format (values are **never** committed to Git):
```
application_id = <client-id>
application_key = <client-secret>
```

## 3. Wazuh configuration

Added to `/var/ossec/etc/ossec.conf` (full snippet: [`wazuh/azure-logs-ossec.conf.xml`](../wazuh/azure-logs-ossec.conf.xml)):

```xml
<wodle name="azure-logs">
  <disabled>no</disabled>
  <run_on_start>yes</run_on_start>
  <interval>5m</interval>
  <graph>
    <auth_path>/var/ossec/wodles/credentials/graph_credentials</auth_path>
    <tenantdomain>YOUR-TENANT.onmicrosoft.com</tenantdomain>
    <request>
      <tag>microsoft-entra_id</tag>
      <query>auditLogs/directoryaudits</query>
      <time_offset>2d</time_offset>
    </request>
  </graph>
</wodle>
```

## 4. Verification

```bash
sudo grep -i azure /var/ossec/logs/ossec.log | tail -5
# INFO: Finished Graphs log collection for request 'microsoft-entra_id'.

sudo grep -c '"activityDisplayName"' /var/ossec/logs/alerts/alerts.json
# 124
```

- **124 audit events** were collected on the first run (the last 2 days)
- Matched by the built-in rule **87802 – "Azure: AD"** (level 3)
- Day 1 actions are visible: *Add user*, *Update user*, *Add member to group*, *Add member to role*

![Entra events in Wazuh](../images/02-wazuh-entra-events.png)

**Lesson learned:** my first count also included my own `sudo grep "microsoft-entra_id"` commands, because Wazuh logs every sudo command (rule 5402). Counting a field that exists only in Graph audit events (`activityDisplayName`) gave the real number. When validating a detection, make sure you are counting what you think you are counting.

## 5. Troubleshooting on the way

| Problem | Cause | Fix |
|---|---|---|
| `wazuh-indexer` and `wazuh-manager` failed at boot (`Result: timeout`) | 3.2 GB VM; the indexer and manager start at the same time and exceed the systemd start limit | systemd drop-in `TimeoutStartSec=300` for both services |
| Indexer GC pauses up to 9.5 s | Java heap 1.5 GB on a small VM | Planned: give the VM more RAM |

```bash
printf "[Service]\nTimeoutStartSec=300\n" | sudo tee \
  /etc/systemd/system/wazuh-indexer.service.d/timeout.conf \
  /etc/systemd/system/wazuh-manager.service.d/timeout.conf
sudo systemctl daemon-reload
```

## Fields used for detections (Day 3)

| Field | Example |
|---|---|
| `data.activityDisplayName` | `Add member to role` |
| `data.category` | `RoleManagement` |
| `data.result` | `success` |
| `data.initiatedBy.user.userPrincipalName` | who made the change |
| `data.initiatedBy.app.displayName` | Microsoft background services (noise to filter) |
| `data.targetResources` | the user, group or app that was changed |
