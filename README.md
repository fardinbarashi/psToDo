<p align="center">
  <img src="https://raw.githubusercontent.com/fardinbarashi/psToDo/refs/heads/main/githubRepoContentDeleteIfYouWant/IMG/pstodologo.png" alt="psToDo" width="360">
</p>

<h3 align="center">Expiry-date alerting for IT teams — by mail, Microsoft Teams and a web dashboard</h3>

<p align="center">
  <img src="https://img.shields.io/badge/PowerShell-5.1%20%7C%207.3%2B-5391FE?logo=powershell&logoColor=white" alt="PowerShell 5.1 | 7.3+">
  <img src="https://img.shields.io/badge/platform-Windows%20Server-0078D4?logo=windows&logoColor=white" alt="Windows Server">
  <img src="https://img.shields.io/badge/Microsoft%20Graph-mail-2F7CF6" alt="Microsoft Graph">
  <img src="https://img.shields.io/badge/version-1.5-2EA44F" alt="Version 1.5">
</p>

psToDo watches the expiry dates in one JSON file — certificates, client secrets, tokens, licences, Message Center deadlines or anything else with a date — and warns the right people **before** they run out. Each object has its own alert windows and channels. The same data is published as a self-contained **HTML dashboard** on IIS, where editors can also change objects and run maintenance tools.

![Dashboard overview](https://raw.githubusercontent.com/fardinbarashi/psToDo/refs/heads/main/githubRepoContentDeleteIfYouWant/IMG/1.jpg)

---

## Contents

| Get started | How-to guides | Reference |
|---|---|---|
| [Features](#features) | [Add an object](#add-an-object-to-monitor) | [Configuration files](#configuration-files) |
| [How it works](#how-it-works) | [Protect the dashboard (IIS)](#protect-the-dashboard-with-iis) | [Object fields](#object-fields) |
| [Requirements](#requirements) | [Edit in the browser](#edit-objects-in-the-browser) | [Graph permissions](#graph-permissions) |
| [Quick start](#quick-start) | [Use Tools](#run-maintenance-from-the-dashboard-tools) | [Repository layout](#repository-layout) |
| | [Import from Entra and Message Center](#import-from-entra-and-message-center) | [Troubleshooting](#troubleshooting) |
| | [Publish with Entra ID and MFA](#publish-with-entra-application-proxy-and-mfa) | [Changelog](#changelog) |

---

## Features

| Feature | What you get |
|---|---|
| **Alerts per object** | Three alert windows per object, an expiry-day alert and a reminder every 7 days after expiry. Each window alerts once; a missed run is caught up. |
| **Mail and Teams** | Mail through Microsoft Graph (certificate, no stored password). Teams through a Workflows webhook. |
| **Dashboard** | Overview with urgency cards, timeline, upcoming and recent alerts. Search, CSV export, print view, light and dark theme, your logo. |
| **Edit in the browser** | Editors change, add and remove objects. Saves are version-checked, backed up and logged. |
| **Tools** | Editors run importers, rebuild the dashboard, preview alerts, send a test message or restore a backup — through a queue, never from the web server. |
| **Importers** | Pull secret and certificate expiry from Entra app registrations, and deadlines from Microsoft 365 Message Center. |
| **Access by AD group** | Viewers and editors are two AD groups. Optional Entra ID sign-in with MFA through application proxy. |

---

## How it works

<img src="https://raw.githubusercontent.com/fardinbarashi/psToDo/refs/heads/main/githubRepoContentDeleteIfYouWant/IMG/appregmessagecenter2.jpg" alt="System design" width="440" align="right">

1. **Objects** live in `Files\db\monitorobjects.json`. You add them by hand, in the browser, or with the importers.
2. **`psToDo-v1.3.ps1`** runs daily. It checks every object against its three triggers (days before expiry) and sends the alert on the channels the object asks for.
3. **`Files\state\sent-state.json`** remembers what was sent, so each window alerts once. A new expiry date (a renewed certificate) starts the windows again.
4. **`psToDo-HTML-Report-v1.3.ps1`** builds the dashboard from the same data.

The **smallest** trigger is the most urgent:

| Window | Level | Example |
|---|---|---|
| `1dateTrigger` | OK – first heads-up | 60 days |
| `2dateTrigger` | Warning | 30 days |
| `3dateTrigger` | Critical – last call | 7 days |
| Expiry day | Expired | then every 7 days |

<br clear="right">

<details>
<summary><b>Mail examples per window</b></summary>

| 1dateTrigger | 2dateTrigger | 3dateTrigger | Expired |
|---|---|---|---|
| ![Mail1](https://raw.githubusercontent.com/fardinbarashi/psToDo/refs/heads/main/githubRepoContentDeleteIfYouWant/IMG/Mail1.jpg) | ![Mail2](https://raw.githubusercontent.com/fardinbarashi/psToDo/refs/heads/main/githubRepoContentDeleteIfYouWant/IMG/Mail2.jpg) | ![Mail3](https://raw.githubusercontent.com/fardinbarashi/psToDo/refs/heads/main/githubRepoContentDeleteIfYouWant/IMG/Mail3.jpg) | ![Mail4](https://raw.githubusercontent.com/fardinbarashi/psToDo/refs/heads/main/githubRepoContentDeleteIfYouWant/IMG/Mail4.jpg) |

</details>

---

## Requirements

| Component | Requirement |
|---|---|
| **Server** | Windows Server with Task Scheduler |
| **PowerShell** | Windows PowerShell 5.1 or PowerShell 7.3+ |
| **Modules** | `Microsoft.Graph.Authentication` (the importers install the extra Graph modules they need on first run) |
| **Mail** | An Entra app registration with a certificate and `Mail.Send` |
| **Teams** | Only a Workflows webhook URL |
| **Dashboard** | IIS with Windows Authentication and URL Authorization; ASP.NET 4.x for editing and Tools |
| **Access** | Two AD security groups, for example `psToDo-Viewers` and `psToDo-Editors` |

---

## Quick start

Run everything as Administrator on the psToDo server. Every setup script supports `-WhatIf` and is safe to run again.

**1. Unpack and rename the sample files**

```powershell
Expand-Archive .\psToDo.zip -DestinationPath D:\
cd D:\psToDo
Rename-Item .\Settings\Config\MsGraphSettings.sample.json MsGraphSettings.json
Rename-Item .\Files\report\web.sample.config web.config
```

> The package ships `*.sample.*` files so an upgrade never overwrites your settings. psToDo and IIS ignore them until `.sample` is removed. The setup scripts in step 2 and 6 create the real files for you.

**2. Create the app registration** (only needed for mail and the importers)

```powershell
.\Install-help\Setup-EntraAppRegistration.ps1 -ServiceAccount 'CONTOSO\psToDo-Service'
```

Creates the certificate, the app registration with [the four permissions](#graph-permissions) and admin consent, and writes `MsGraphSettings.json`. Sign in as Global Administrator or Privileged Role Administrator.

**3. Limit who the app can send as** (recommended)

```powershell
.\Install-help\Setup-SenderMailbox-and-AccessPolicy.ps1 -SharedMailboxAddress pstodo-noreply@contoso.com
```

**4. Add your first object** — see [Add an object](#add-an-object-to-monitor).

**5. Test without sending anything**

```powershell
.\psToDo-v1.3.ps1 -WhatIf
.\psToDo-HTML-Report-v1.3.ps1
```

**6. Publish the dashboard**

```powershell
.\Install-help\Setup-IisReportSecurity.ps1 -Group 'CONTOSO\psToDo-Viewers' -CreateSite -Port 8080
.\Install-help\Setup-IisReportEditor.ps1   -EditorsGroup 'CONTOSO\psToDo-Editors'
.\Install-help\Setup-ToolsRunner.ps1       -Credential (Get-Credential CONTOSO\psToDo-Service)
```

Open `http://<server>:8080/`. Add an https binding before you use it in production.

**7. Schedule the scripts** as the service account (it needs *Log on as a batch job*):

| Task | Script | When |
|---|---|---|
| Alerts | `psToDo-v1.3.ps1` | Daily |
| Dashboard | `psToDo-HTML-Report-v1.3.ps1` and `psToDo-HTML-Report-Editable-v1.3.ps1` | Hourly |
| Importers (optional) | `Settings\plugin\Import-*.ps1` | Daily, before the alerts |
| Tools | `psToDo-Tools-v1.0.ps1` | Every minute — created by `Setup-ToolsRunner.ps1` |

```text
Program:   powershell.exe
Arguments: -NoProfile -ExecutionPolicy Bypass -File "D:\psToDo\psToDo-v1.3.ps1"
```

---

## How-to guides

### Add an object to monitor

Use **Edit data** in the dashboard, or add an entry to `Files\db\monitorobjects.json`:

```json
{
  "id": "1",
  "name": "Wildcard certificate *.contoso.com",
  "expireDate": "2027-03-31",
  "servername": "web01.contoso.com",
  "environment": "Production",
  "owner": "Infrastructure team",
  "status": "Active",
  "description": "Order a new certificate and replace it on the load balancer.",
  "1dateTrigger": 60,
  "2dateTrigger": 30,
  "3dateTrigger": 7,
  "notifyMethodbyMail": true,
  "notifyMethodbyTeams": true,
  "mail": {
    "mailSender": "pstodo-noreply@contoso.com",
    "mailSubject": "Wildcard certificate expires soon",
    "mailBody": "The certificate is approaching its expiry date.",
    "mailRecipients": [ "infra@contoso.com" ]
  },
  "teams": {
    "teamSubject": "Wildcard certificate expires soon",
    "teamBody": "The certificate is approaching its expiry date.",
    "teamWebhookUrl": "https://<your Workflows webhook URL>"
  }
}
```

- `expireDate` is `yyyy-MM-dd`. Without a valid date the object is listed under **Not monitored**.
- `notifyMethodbyMail` and `notifyMethodbyTeams` must be `true` or `false`, not `"true"`.
- `mailSender` must be a real mailbox, not an alias or a distribution list.
- `description` is the *Action required* text in the alert — write real instructions.

All fields: [Object fields](#object-fields).

### Protect the dashboard with IIS

The dashboard lists servers, accounts and webhooks, so only an AD group should see it.

```powershell
.\Install-help\Setup-IisReportSecurity.ps1 -WhatIf
.\Install-help\Setup-IisReportSecurity.ps1 -Group 'CONTOSO\psToDo-Viewers' -CreateSite -Port 8080
```

The script installs Windows Authentication and URL Authorization, creates `web.config` from `web.sample.config`, turns off Anonymous, and gives the group NTFS Read on the report folder.

> Use `system.webServer/security/authorization` (what the script writes). `system.web/authorization` does not protect a static `index.html`. Users added to the group must sign out and in again.

### Edit objects in the browser

![Monitored objects](https://raw.githubusercontent.com/fardinbarashi/psToDo/refs/heads/main/githubRepoContentDeleteIfYouWant/IMG/2.jpg)

```powershell
.\Install-help\Setup-IisReportEditor.ps1 -EditorsGroup 'CONTOSO\psToDo-Editors'
.\psToDo-HTML-Report-Editable-v1.3.ps1
```

Members of the editors group get **Edit data** and **Tools** in the menu. Everyone else sees the dashboard only.

| Every save is | Details |
|---|---|
| **Checked** | Unique id, valid dates, triggers 0–3650, valid addresses, `https://` webhook when Teams is on |
| **Version-checked** | Refused if someone else saved in between — your version can be downloaded |
| **Backed up** | `Files\backup\psToDo\monitorobjects-<time>-web-<user>.json` |
| **Logged** | `Logs\psToDo-web-edits.log` (who, when, how many objects) |

> Editors decide who gets alerts and which Teams channel receives them. Keep the group small.

### Run maintenance from the dashboard (Tools)

![Tools](https://raw.githubusercontent.com/fardinbarashi/psToDo/refs/heads/main/githubRepoContentDeleteIfYouWant/IMG/4.jpg)

| Tool | What it does |
|---|---|
| Import Entra app registrations | Runs the Entra importer, then rebuilds the dashboard |
| Import Microsoft 365 Message Center | Runs the Message Center importer, then rebuilds the dashboard |
| Update dashboard now | Rebuilds the dashboard so saved changes show at once |
| Preview today's alerts | `psToDo-v1.3.ps1 -WhatIf` — nothing is sent |
| Send test message | One object's alert, marked `[TEST]`, by mail, Teams or both |
| Send alert again | Clears one object's alert history so it alerts on the next run |
| Health check | Graph settings, certificate, network, last runs, scheduled tasks |

Below the tools: recent **runs** with output, **backups** with *Restore*, and the edit log.

**Security model:** the web page only writes a request file to `Files\queue`. The scheduled task `psToDo Tools` picks it up within a minute and runs the script from a fixed list in `psToDo-Tools-v1.0.ps1`. The web server gets no new rights, and nothing outside the list can run.

### Import from Entra and Message Center

| Importer | Imports | Permission |
|---|---|---|
| `Import-EntraAppRegistrations-v1.3.ps1` | Secret and certificate expiry of every app registration | `Application.Read.All` |
| `Import-M365MessageCenter-v1.1.3.ps1` | Message Center posts that have an *Act by* date | `ServiceMessage.Read.All` |

```powershell
.\Settings\plugin\Import-EntraAppRegistrations-v1.3.ps1 -UseMockData -WhatIf   # no tenant needed
.\Settings\plugin\Import-EntraAppRegistrations-v1.3.ps1 -WhatIf                # live, nothing written
.\Settings\plugin\Import-EntraAppRegistrations-v1.3.ps1
```

- Takes a backup of `monitorobjects.json` first. Your own objects are never touched.
- Imported objects only get their `expireDate` refreshed (`-NoDateRefresh` turns that off).
- Triggers, recipients and status for new objects come from `Settings\plugin\<entra|messagecenter>\config\*-defaults.json`.
- The `-Delegated` variants sign in as a user instead and need no certificate.

### Publish with Entra application proxy and MFA

Puts the dashboard behind **Entra ID sign-in with MFA** — from the office and from the internet, with no inbound port. IIS still sees the user's AD account, so the viewer and editor groups keep working.

```text
Browser ─► https://pstodo.contoso.com   Entra ID sign-in + MFA (Conditional Access)
             ▼
         Private network connector       outbound 443 only
             ▼  Kerberos as the user (KCD)
         IIS ─ index.html               psToDo-Viewers + psToDo-Editors
```

<details>
<summary><b>Step-by-step guide</b> (8 steps, CONTOSO example)</summary>

Example names: public name `pstodo.contoso.com`, AD domain `LAB`, web server `IIS01`, connector `APPPROXY01`.

**Before you start:** Entra ID P1 for all users · viewer and editor groups are **on-premises AD groups synced to Entra ID** (cloud-only groups are not in the Kerberos ticket) · hybrid user accounts · a public certificate for `pstodo.contoso.com` as PFX · the dashboard already works on IIS01.

**1. IIS** — run the two IIS setup scripts, add an https binding for `pstodo.contoso.com`, and register the SPN:

```powershell
setspn -S HTTP/pstodo.contoso.com LAB\IIS01$
```

**2. Connector** — on APPPROXY01 (not the web server): Entra admin center → **Global Secure Access → Connect → Connectors → Download connector service**. Allow outbound 80/443. On Windows Server 2019+ turn off HTTP/2 in WinHttp and restart:

```cmd
REG ADD HKLM\SYSTEM\CurrentControlSet\Services\WinHttp /v EnableDefaultHTTP2 /t REG_DWORD /d 0
```

**3. Kerberos delegation** — AD Users and Computers → APPPROXY01 → **Delegation** → *Trust this computer for delegation to specified services only* → *Use any authentication protocol* → add `HTTP/pstodo.contoso.com` on IIS01. Across domains, use resource-based delegation:

```powershell
Set-ADComputer -Identity IIS01 -PrincipalsAllowedToDelegateToAccount (Get-ADComputer APPPROXY01)
```

**4. Publish the app** — **Enterprise applications → Application proxy → New application → On-premises application**:

| Setting | Value |
|---|---|
| Internal URL / External URL | `https://pstodo.contoso.com/` (**the same** — the save handler requires it) |
| Pre-authentication | Microsoft Entra ID |
| Certificate | Upload the PFX |
| Single sign-on | Integrated Windows authentication, SPN `HTTP/pstodo.contoso.com` |
| Assignment required | Yes — assign `psToDo-Viewers` and `psToDo-Editors` |

**5. DNS** — `pstodo.contoso.com` as a CNAME to the `*.msappproxy.net` name, in public **and** internal DNS. On each connector, point the name at IIS01 in the hosts file:

```text
10.0.0.20    pstodo.contoso.com     # IIS01, used by the connector only
```

**6. Conditional Access** — new policy *psToDo – require MFA*: users = both groups (exclude break-glass accounts), target = the `psToDo` app, grant = *Require multifactor authentication*. Start in **Report-only**.

**7. Close the side door** — IIS → **IP Address and Domain Restrictions**: allow only the connector servers, deny everyone else.

**8. Test**

| User | Expected |
|---|---|
| In `psToDo-Viewers` | Sign-in + MFA → dashboard, no Edit data |
| In `psToDo-Editors` | Sign-in + MFA → dashboard with Edit data and Tools |
| In neither group | Stopped by Entra ID |
| Direct to `https://iis01.lab.local` | Refused |

</details>

---

## Reference

### Configuration files

| File | Ships as | Purpose |
|---|---|---|
| `Settings\Config\MsGraphSettings.json` | `MsGraphSettings.sample.json` | Tenant, app and certificate for Graph |
| `Files\report\web.config` | `web.sample.config` | IIS access rules for the dashboard |
| `Settings\Config\ReportSettings.json` | — | Dashboard settings |
| `Files\db\monitorobjects.json` | — | The objects |

<details>
<summary><b>MsGraphSettings.json</b></summary>

Written by `Setup-EntraAppRegistration.ps1`, or fill it in from the app's **Overview** page:

```json
{
  "AppId": "<Application (client) ID>",
  "ClientId": "<same as AppId>",
  "TenantId": "<Directory (tenant) ID>",
  "CertificateThumbprint": "<thumbprint of the certificate in Cert:\\LocalMachine\\My>"
}
```

Use the **Application (client) ID**, not the Object ID.
</details>

<details>
<summary><b>ReportSettings.json</b></summary>

```json
{
  "OrganizationName": "CONTOSO",
  "LogoPath": "Settings\\Config\\logo.png",
  "StaleAfterHours": 24,
  "TimelineDays": 90,
  "EditorUrl": ""
}
```

| Setting | Meaning |
|---|---|
| `OrganizationName` | Shown in the header and browser tab |
| `LogoPath` | PNG, JPG, GIF, SVG or WEBP, max 512 KB. Embedded in the page |
| `StaleAfterHours` | Red banner when the page is older than this (the report task has stopped) |
| `TimelineDays` | Default timeline length. Viewers can choose 30–365 or type 1–3650 |
| `EditorUrl` | Empty = `edit.html` next to the dashboard · `off` = no editor · or a URL |
</details>

### Object fields

<details>
<summary><b>All fields of an object</b></summary>

| Field | Type | Description |
|---|---|---|
| `id` | string | Unique id. Used in the alert history |
| `name` | string | Shown in alerts and the dashboard |
| `expireDate` | string | `yyyy-MM-dd`. Everything is calculated from this |
| `1dateTrigger` `2dateTrigger` `3dateTrigger` | number | Days before expiry for each alert window |
| `notifyMethodbyMail` | boolean | Send mail through Graph |
| `notifyMethodbyTeams` | boolean | Post to the Teams webhook |
| `mail` | object | `mailSender`, `mailSubject`, `mailBody`, `mailRecipients` (array) |
| `teams` | object | `teamSubject`, `teamBody`, `teamWebhookUrl` |
| `description` | string | *Action required* text in the alert |
| `servername` | string | Host or resource. Shown in every alert |
| `environment` | string | Context only |
| `template` | string | Free-text type tag. Context only |
| `owner` | string | Optional. Who is responsible |
| `status` | string | `Backlog` (default), `Active` or `Completed`. Does not affect alerts |

Added by the importers (leave them): `source`, `appId`, `entraKeyId`, `noCredentials`, `messageId`, `severity`, `messageLink`.

Objects with status **Completed** are copied to `Files\config\MonitorObjectComplete.json` on every report run and shown under **Completed**.

![Completed objects](https://raw.githubusercontent.com/fardinbarashi/psToDo/refs/heads/main/githubRepoContentDeleteIfYouWant/IMG/3.jpg)
</details>

### Graph permissions

All are **Application** permissions with admin consent. Teams needs none.

| Permission | Used by |
|---|---|
| `Mail.Send` | Alert mail |
| `Application.Read.All` | Entra importer |
| `ServiceMessage.Read.All` | Message Center importer |
| `Organization.Read.All` | Tenant name in imported Entra objects (optional) |

> `Mail.Send` lets the app send as any mailbox. Limit it with `Setup-SenderMailbox-and-AccessPolicy.ps1` (application access policy).

### Repository layout

<details>
<summary><b>Show folders and files</b></summary>

```text
psToDo-v1.3.ps1                         Alerts (daily)
psToDo-HTML-Report-v1.3.ps1             Dashboard index.html
psToDo-HTML-Report-Editable-v1.3.ps1    Editor edit.html
psToDo-Tools-v1.0.ps1                   Tools runner (every minute)

Install-help\
  Setup-EntraAppRegistration.ps1        App registration, certificate, permissions
  Setup-SenderMailbox-and-AccessPolicy.ps1  Sender mailbox + access policy
  Setup-IisReportSecurity.ps1           IIS site, Windows sign-in, viewers group
  Setup-IisReportEditor.ps1             Saving and Tools for the editors group
  Setup-ToolsRunner.ps1                 Scheduled task for Tools

Settings\
  Config\        MsGraphSettings.sample.json, ReportSettings.json, version.json
  Functions\     Shared functions
  plugin\        Importers + their defaults
  Tools\         Scripts used by Tools (test message, reset alert, health check)
  Web\           Dashboard and editor templates, psToDo-api.ashx

Files\
  db\            monitorobjects.json
  state\         sent-state.json (alert history)
  config\        MonitorObjectComplete.json
  report\        index.html, edit.html, psToDo-api.ashx, web.sample.config
  queue\         Tools requests and runs
  backup\        Automatic backups
Logs\            Run transcripts and the edit log
```
</details>

### Troubleshooting

| Symptom | Fix |
|---|---|
| HTTP 401 | Not in the viewers or editors group, or added recently — sign out and in again |
| HTTP 500.19 | Authentication set in `web.config`, or `--` in an XML comment. Run the IIS setup scripts again |
| No **Edit data** in the menu | Not in the editors group, or `psToDo-api.ashx` is old — run `psToDo-HTML-Report-Editable-v1.3.ps1` |
| Save fails: *access denied* | The app pool lacks Modify on `Files\db`, `Files\backup` or `Logs` — run `Setup-IisReportEditor.ps1` |
| Save refused: *changed by someone else* | Someone saved in between. Download your version, reload, apply again |
| Save refused: *Cross-site requests* | Internal and external URL differ (application proxy) |
| *Cannot find Graph settings file* | Rename `MsGraphSettings.sample.json` or run `Setup-EntraAppRegistration.ps1` |
| Graph returns 403 | The permission is *Delegated* instead of *Application*, or admin consent is missing |
| Tools: *task not seen* | The `psToDo Tools` scheduled task is not running |

---

## Changelog

**1.5**
- New dashboard: Overview, timeline with filters, upcoming and recent alerts, next and last alert per object, CSV export, print view, light and dark theme, organisation name and logo.
- The editor opens inside the dashboard, only for the editors group.
- **Tools** for editors through a queue and a scheduled task.
- `Setup-EntraAppRegistration.ps1` creates the app registration in one step.
- Settings ship as `*.sample.*` files so upgrades never overwrite them.
- Guide for Entra application proxy with MFA.

<details>
<summary>Earlier versions</summary>

**1.4** — Editable dashboard (`edit.html`) with Teams settings, saving for an AD editors group, IIS setup scripts. Fixes for Windows PowerShell 5.1, the Entra importer on second run, and running with F8. On-premises edition: [PstoDoOnPremEdition](https://github.com/fardinbarashi/PstoDoOnPremEdition/).

**1.3** — Kanban status, report tabs (Monitored, Completed, No channel, No credentials, Not monitored), Completed archive, delegated importers.

**1.2** — Status column; severity and admin-center link for Message Center objects.

**1.1** — Importers for Entra app registrations and Microsoft 365 Message Center.
</details>

---

<p align="center">
  Made by <a href="https://www.linkedin.com/in/fardin-barashi-a56310a2/">Fardin Barashi</a> · <a href="LICENSE">License</a>
</p>
