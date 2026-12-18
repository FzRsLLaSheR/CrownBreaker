# Crownbreaker

**Read-only security assessment for Active Directory.**

Crownbreaker answers one question first: *which accounts can become Domain Admin, and what is the smallest set of changes that stops all of them?* It then checks 85 configuration indicators and gives the domain a score.

It never changes anything. It only reads, from the computer where you run it, and everything stays on that computer: no cloud service, no telemetry, no account to create.

This is the free **Community edition**, for Active Directory. A full edition also covers Entra ID and Exchange Online, including the attack paths that cross between AD and the cloud. It is not published here: it is available as an assessment service from the author. See [Full edition](#full-edition) for what it adds.

Made by FzRsLLaSheR.

![Overview of the report](docs/report-overview.png)

## What it does

- **Tier 0 exposure.** It works out which objects are Tier 0: domain controllers, privileged groups and their members, PKI, the Entra Connect server and accounts, and so on. Then it finds every relationship that enters Tier 0 from outside it: ACLs, group memberships, GPOs, delegation, certificate templates, sessions, local admin rights.
- **Attack paths.** For every account or group with a way in, it finds the cheapest path to Tier 0, step by step, with the evidence behind each step (the ACE, the GPO setting, the session, the delegation).
- **Remediation plan.** It computes the smallest set of relationships to remove so that no account outside Tier 0 can reach it. For each fix it shows the routes it breaks and a PowerShell command to start from. Fixes are ordered by how many exposed accounts they protect.
- **Indicators.** 85 checks on accounts, Kerberos, delegation and ACLs, Group Policy, Certificate Services (ESC1, ESC3 to ESC10, ESC13, ESC15) and domain controllers. Each has a severity, the affected objects and how to fix it. Objects that sit on a path to Tier 0 weigh more in the score.
- **Scores.**
  - A score from 0 to 100 and a risk level for the domain.
  - Ratings by area: Tier 0 exposure, Account security, Kerberos, Delegation and ACLs, AD infrastructure, Group Policy, Certificate Services.
  - An overall grade that combines configuration hygiene with how exposed Tier 0 is.

The checks are written from public sources: the ANSSI Active Directory checklist, MITRE ATT&CK, Microsoft documentation and published security research.

## Download

Get `Crownbreaker.exe` from the [Releases](../../releases) page. It is a single file:
- no installation;
- no .NET runtime needed;
- no modules to install.

Each release lists the SHA-256 hash of the exe, so you can check the download:

```powershell
Get-FileHash .\Crownbreaker.exe -Algorithm SHA256
```

The exe is not code-signed yet. Windows SmartScreen may warn the first time you run it: choose *More info* → *Run anyway*.

## Requirements

- Windows 10 / 11 or Windows Server 2016 and later, with Windows PowerShell 5.1 (built into every supported Windows).
- A domain-joined computer and a domain account. A regular domain user can read almost everything. Some data needs more rights:
  - logged-on sessions and local admins on computers need an account that is local admin on them;
  - the domain controller registry checks need admin rights on the DCs.

## How to use it

### 1. Set up

![Set up](docs/app-setup.png)

- **Domain:** the domain of the computer is filled in for you. You can name a specific domain controller.
- **Account:** the account running Crownbreaker, or another account for reading the directory. The password is passed to the collector in memory and is never saved.
- **What to check:**
  - the directory;
  - the domain controller network checks;
  - passwords left in SYSVOL and NETLOGON;
  - optionally, logged-on sessions and local admins on computers (all computers or servers only).
- **Results folder:** by default `Documents\Crownbreaker`. Every run gets its own subfolder.

You can also **analyze an existing snapshot** (collected earlier, or on another computer), or **try the demo domain**. The demo is a fictitious domain full of known misconfigurations, so you can see the report without touching a real environment.

### 2. Run

![Run](docs/app-run.png)

The steps run one after the other with a live log: directory, domain controllers, computers, analysis and report. Cancel stops the collection at any time.

How long it takes depends on the size of the domain:
- a domain of a few hundred objects takes about a minute;
- the computer scan takes about 2 seconds per unreachable computer, 20 at a time.

### 3. Results

![Results](docs/app-results.png)

The results page shows:
- the score of the domain, with its findings by severity;
- how many accounts outside Tier 0 can obtain Domain Admin privileges;
- the main findings.

**Open the report** opens the full HTML report.

The results folder contains:

| File | What it is |
|---|---|
| `crownbreaker-report.html` | The report: one file, works offline, can be printed or saved as PDF |
| `crownbreaker-report.analysis.json` | The same results as data, for your own processing |
| `snapshot.json` | What was collected, so you can analyze it again later |
| `crownbreaker.log` | The log of the run |

## The report

The report is a single HTML file with no external dependencies. Send it to a colleague or open it on another computer. *Print or save as PDF* produces a document with every section.

| Section | What you find |
|---|---|
| **Overview** | Score, Tier 0 exposure, the top findings, the first fixes, ratings by area |
| **Active Directory** | Every finding with affected objects, MITRE ATT&CK references and how to fix it |
| **Attack paths** | Every path to Tier 0, step by step, with the evidence for each step |
| **Remediation plan** | The smallest set of fixes, in order, with the routes each one breaks and a command to start from |
| **Tier 0 perimeter** | Every relationship that enters Tier 0, most used first, with a graph |
| **Tier 0 inventory** | Everything classified as Tier 0, and why |

### Active Directory

![Active Directory findings](docs/report-ad.png)

### Attack paths

![Attack paths](docs/report-paths.png)

### Remediation plan

![Remediation plan](docs/report-choke.png)

### Tier 0 perimeter

![Tier 0 perimeter](docs/report-perimeter.png)

*Screenshots taken on the demo domain built into the app: every name in them is fictitious.*

## Full edition

> The screenshots in this section show the **Full edition**, which is **not** the one you can download here. The Community edition does not include anything in this section.

The Full edition assesses Active Directory, **Entra ID** and **Exchange Online** together. It is available as an assessment service from the author. Compared with the Community edition, it adds:

- **25 Entra ID checks**, among them:
  - privileged roles and who holds them;
  - Conditional Access and MFA coverage, with the gaps between policies;
  - applications with dangerous Microsoft Graph permissions;
  - partner access (GDAP);
  - guests;
  - Entra Connect, password writeback and Seamless SSO.
- **14 Exchange Online checks**, among them:
  - forwarding to external addresses, from mailboxes, inbox rules and transport rules;
  - inbox rules that delete or hide mail;
  - SMTP AUTH and legacy protocols;
  - auditing;
  - shared mailboxes that can sign in;
  - SPF, DKIM and DMARC.
- **One attack graph across AD and Entra ID.** It finds the paths from an AD account to Global Administrator and back, for example:
  - through synchronized admins;
  - through Entra Connect;
  - through Intune;
  - through application credentials.
- A score, ratings by area and the main findings for each technology, in the app and in the report.

### Full edition: overview of the report

![Full edition: overview of the report](docs/full-report-overview.png)

### Full edition: Entra ID

![Full edition: Entra ID findings](docs/full-report-entra.png)

### Full edition: Exchange Online

![Full edition: Exchange Online findings](docs/full-report-exo.png)

### Full edition: results in the app

![Full edition: results in the app](docs/full-app-results.png)

*These screenshots also come from the fictitious demo domain and tenant.*

## What it reads, and what it does not

Crownbreaker sends **read requests only**:
- LDAP queries;
- reads of files in SYSVOL;
- read-only Windows network APIs.

It does not create, change or delete anything in the domain or on computers.

- **Active Directory:**
  - users, computers, groups, OUs, GPOs, permissions (ACLs), delegation, certificate templates and CAs, trusts, DNS zones, password policies, LAPS coverage (whether a password is managed, never the password);
  - from SYSVOL: GPO security settings, and files that look like they contain a password. It records where the password is, never the password itself.
- **Domain controllers:** a few network probes that need no admin rights:
  - Print Spooler;
  - SMB signing and SMBv1;
  - LDAP signing, which sends one bind with a random non-existent user, so each DC logs one failed logon;
  - certificate web enrollment.

  With admin rights on the DCs, a few registry values are also read: NTLM level, LM hashes, certificate mapping, DNS settings, replication status.
- **Computers (optional):**
  - who is logged on;
  - who is in the local Administrators group.

Passwords and secrets are never collected.

**Traces it leaves:**
- normal LDAP read activity in the logs;
- one failed logon per DC from the LDAP signing probe;
- SMB connections to the scanned computers. Their sessions are not counted as logons.

Collection runs through a Windows PowerShell script built into the exe. While a run is in progress it is written to a temporary folder, so you can see exactly what runs.

## Known limitations

- **GPOs:** the scope of a GPO is computed from its links. Security filtering, WMI filters and blocked inheritance are not taken into account.
- **Deny ACEs** are ignored, so a path that a deny actually blocks may still be shown.
- **Sessions** are a picture of the moment of collection, and can only be read where the scanning account is local admin.
- **One domain** per snapshot.
- **Entra ID and Exchange Online** are not part of the Community edition.

## Disclaimer

Crownbreaker is provided as is, without warranty. Run it only on environments you are authorized to assess. Every fix in the report is a suggestion: review and test it before applying it, especially on Tier 0 objects and production services.

## License

Free for **non-commercial use only**: personal use, study, research, your own lab and non-profit organizations. Any commercial use, including use within a company or to assess the environments of customers, needs the author's written permission. Closed source. See [LICENSE](LICENSE).
