---
title: "Ignite 2026: Microsoft plans automatic security updates for Exchange, SharePoint, and Skype for Business on-premises"
navTitle: "Ignite: Securing On-Prem"
description: "In Ignite session BRK215, Microsoft announced automatic security updates for on-premises servers starting in December 2026, a default configuration mode, and Emergency Mitigation Service 2.0 for the first quarter of 2027. This article summarizes the session and shows what Exchange administrators can check today."
date: "2026-12-01"
kategorie: "Exchange On-Prem / Hybrid"
timeToRead: "7 min read"
themen:
  - exchange-onprem-hybrid
produkte:
  - "exchange-on-premises"
protokolle:
  - "haertung"
  - "migration"
slug: "ignite-2026-microsoft-plans-automatic-security-updates-for-exchange-sharepoint-and-skype-for"
translationId: article-d5b203708c04632f
translationOf: ignite-2026-on-prem-absichern
url: https://rafaelpfister.ch/en/blog/ignite-2026-microsoft-plans-automatic-security-updates-for-exchange-sharepoint-and-skype-for
translationSourceHash: 8d6c752efe035133b4717f52ba06a4766d4f10fa1baaa8f5e9654134f859ade9
translationModel: gpt-5.6-terra
translatedAt: 2026-12-01T13:22:21.989Z
translationReview: automatic
---

# Ignite 2026: Microsoft plans automatic security updates for Exchange, SharePoint, and Skype for Business on-premises

At Microsoft Ignite 2026, Microsoft explained in session BRK215, “Your On-prem estate: Act now. Reduce risk.,” how the company intends to protect on-premises Exchange, SharePoint, and Skype for Business servers against attacks. The session took place on November 19, 2026, and is available as a recording with slides. The speakers were Matt Swann (VP and Distinguished Engineer, responsible for Application Security, Intrusion Detection, and Incident Response for OneDrive and SharePoint) and John Bergin (Director, responsible for Exchange Server and Skype for Business Server). Three planned changes are relevant for administrators: automatic security updates starting in December 2026, a default configuration mode, and Emergency Mitigation Service 2.0, both announced for the first quarter of 2027.

## The starting point: Attacks on accessible, unpatched servers

Microsoft identifies three state-directed groups that attack on-premises infrastructure:

| Group | Approach according to Microsoft |
|---|---|
| Linen Typhoon | Exploits vulnerabilities in internet-accessible SharePoint servers and establishes persistent access. |
| Violet Typhoon | Scans exposed web infrastructure and installs web shells after successful exploitation. |
| Volt Typhoon | Attacks publicly accessible edge devices, uses existing system tools (Living off the Land), and prepares for later access. |

According to the slide, their shared target is privileged infrastructure that is accessible from the internet and receives security updates late. Linen Typhoon and Violet Typhoon are the groups Microsoft observed exploiting the SharePoint vulnerabilities (ToolShell) in July 2025.

As a second factor, Microsoft cites the use of AI by attackers. The slides refer to Anthropic’s report on Operation GTG-1002, in which a state-backed group used AI for reconnaissance, vulnerability discovery, exploitation, and post-compromise activities, as well as Google’s observations of AI use across the entire attack chain. During the session, the speakers also reported that Microsoft is receiving significantly more duplicate reports in its bug bounty program. Microsoft interprets this as an indication that many independent researchers are finding the same vulnerabilities with AI assistance.

Microsoft describes the combination of internet accessibility, known vulnerabilities, and delayed patching as the central risk. According to the slide, vulnerabilities are increasingly exploited within hours of a patch being released because attackers analyze updates and reconstruct the fixed flaw.

## The patch gap and division of responsibilities

Microsoft divides the lifecycle of a vulnerability into four phases: discovery, building the patch, publication, and installation. Until publication, the primary risk is that attackers find the vulnerability themselves. After publication, the risk of exploitation increases until the patch is installed on all servers.

| Responsibility | Task |
|---|---|
| Microsoft | Analyze the vulnerability, build the fix, test it, and release it; for high-risk issues, faster than in the regular cycle |
| Customer | Install the fix on all of their own servers; apply available mitigations until then |

In the session, the speakers identify three gaps they see most often in customer environments:

1.  **Unsupported versions**: Standard support and security updates have ended. According to the speakers, Microsoft still sometimes encounters Exchange 2007 in production in customer environments. Since the November SU, Exchange 2016 and 2019 have also stopped receiving updates (see [November 2026 Exchange security updates](/blog/exchange-security-updates-november-2026)).
2.  **Missing updates**: Known vulnerabilities remain open because updates are not installed or are installed late.
3.  **Direct internet accessibility and weak settings**: Servers without an upstream reverse proxy with pre-authentication and with protection features disabled. Internal servers must additionally be protected against lateral movement.

## What Microsoft is planning: Configure, Protect, Patch

Under the name “On-Premises Baseline Security Mode,” Microsoft groups together three work areas. They apply to supported versions of SharePoint Server, Exchange Server, and Skype for Business Server.

| Area | Available today | Planned |
|---|---|---|
| Configure | Configuration assessment | Default configuration mode with Microsoft-recommended security settings and detection of deviations over time (configuration drift) |
| Protect | Interim mitigations, for Exchange via the Emergency Mitigation Service (EM Service) | Emergency Mitigation Service 2.0, enabled by default and with expanded control options |
| Patch | Faster security releases for high-risk issues, outside the regular cycle if necessary (out of band) | Automatic installation of security updates when installation is delayed |

The slides list the following dates:

| Date | Change | Products |
|---|---|---|
| December 2026 | Automatic security updates | Connected installations of SharePoint Server, Exchange Server, and Skype for Business Server |
| Q1 2027 | Default configuration mode | Supported on-premises workloads |
| Q1 2027 | Emergency Mitigation Service 2.0 | Exchange Server and Skype for Business Server; SharePoint Server starting in January 2027 |

Microsoft itself states on the slide that availability and scope will follow the product teams’ announcements. These are planned features. Microsoft did not explain in detail during the session what “connected” technically requires or how automatic updates can be reconciled with maintenance windows and change processes. For environments with fixed maintenance windows, this is the most important open question. This article will be updated once Microsoft publishes documentation on the topic.

The speakers emphasize that Microsoft continues to invest in on-premises products. At the same time, they recommend migrating workloads to Microsoft 365 where possible. They cite Microsoft’s ability to distribute mitigations more quickly in the cloud and the availability of centralized telemetry there as reasons.

## What you can check today

Microsoft recommends a four-step sequence: create an inventory, migrate what can be migrated, update the remaining servers to supported versions, and enable updates and protection features.

### Maintain an inventory

For each server, Microsoft recommends recording the following information: product and build, installed update level, end of support, eligibility for security updates, internet accessibility and responsible person, and the next action with a due date. Servers that are internet-accessible or no longer supported have priority.

For Exchange, the Exchange Health Checker provides most of this information, including build, missing updates, Extended Protection, AMSI, and TLS settings:

```powershell
.\HealthChecker.ps1 -Server EX01
.\HealthChecker.ps1 -BuildHtmlServersReport
```

<details class="options-details">
<summary>Explanation of options</summary>

| Option | Effect |
|---|---|
| `-Server EX01` | Checks the specified Exchange server. Without an argument, the script checks the local server. |
| `-BuildHtmlServersReport` | Creates an HTML report covering all checked servers from the XML results of previous runs. |

</details>

For SharePoint, Microsoft refers to the SharePoint Health Analyzer.

### Check the Emergency Mitigation Service

The Exchange EM Service downloads mitigations for known vulnerabilities from Microsoft and applies them until the security update is installed. These commands in the Exchange Management Shell show whether it is active and which mitigations have been applied:

```powershell
Get-OrganizationConfig | Format-List MitigationsEnabled
Get-ExchangeServer |
    Format-Table Name, MitigationsEnabled, MitigationsApplied, MitigationsBlocked
```

<details class="options-details">
<summary>Explanation of options</summary>

| Option | Effect |
|---|---|
| `MitigationsEnabled` (organization) | Shows whether the EM Service is enabled for the entire organization. |
| `MitigationsEnabled` (server) | Shows whether the EM Service is enabled on the individual server. |
| `MitigationsApplied` | Lists the mitigations applied on the server. |
| `MitigationsBlocked` | Lists the mitigations blocked for the server. |

</details>

The EM Service requires an outbound connection to the Office Config Service (OCS). If the server is operated without internet access, it cannot retrieve mitigations.

### Reduce internet accessibility

Microsoft recommends not making OWA and SharePoint directly accessible from the internet, but instead publishing them through a supported reverse proxy with pre-authentication. The slides list the following hardening measures for the individual products:

| Product | Measures |
|---|---|
| Exchange | Extended Protection, Download Domains, TLS configuration |
| SharePoint | Administration with least privilege, AMSI integration, TLS, and certificate maintenance |
| Skype for Business | Role-based access, TLS and mutual TLS, certificate maintenance |

### AMSI and Defender Antivirus

Exchange and SharePoint pass HTTP requests to the installed antivirus solution through AMSI (Antimalware Scan Interface). Microsoft recommends verifying request body scanning via AMSI for both products and keeping the Defender Antivirus engine and signatures up to date. According to Microsoft, mitigations and AMSI buy time; they do not replace installing security updates.

### Plan migration

For workloads that can be migrated, Microsoft identifies the Mail Migration Advisor for Exchange and a scan for SharePoint as a first step. Eligible customers receive support through FastTrack for planning and implementation. After migration, the old servers should be decommissioned and associated access removed.

## Assessment

The main new feature is automatic security updates. Until now, installation was entirely the operator’s responsibility. If Microsoft automatically installs updates in the future once an operator has waited too long, control over timing shifts. This matters for environments with third-party product dependencies (encryption gateways, archiving solutions, transport agents), because updates have repeatedly caused side effects in the past. Therefore, as soon as the documentation is available, clarify how automatic installation can be controlled or delayed and what qualifies an installation as “connected.”

Regardless, the recommendations from the session that do not require a new feature remain valid: run only supported versions, install security updates within days, and do not make servers directly accessible from the internet.

## Sources

1.  [Microsoft Ignite 2026, Session BRK215: Your On-prem estate: Act now. Reduce risk.](https://ignite.microsoft.com/en-US/sessions/1787856605632001EFai-1791588269349001CPgM): Session page with recording, slides, and transcript; the basis for the dates and recommendations in this article.

2.  [Microsoft Learn: Exchange Emergency Mitigation Service](https://learn.microsoft.com/en-us/exchange/plan-and-deploy/post-installation-tasks/security-best-practices/exchange-emergency-mitigation-service): How the current EM Service works, its requirements, and configuration.

3.  [Microsoft Learn: Configure Windows Extended Protection in Exchange Server](https://learn.microsoft.com/en-us/exchange/plan-and-deploy/post-installation-tasks/security-best-practices/exchange-extended-protection): Requirements and configuration of Extended Protection.

4.  [CSS-Exchange: Exchange Health Checker](https://microsoft.github.io/CSS-Exchange/Diagnostics/HealthChecker/): Documentation and download for the script, including all parameters.

5.  [Microsoft Security Blog: Disrupting active exploitation of on-premises SharePoint vulnerabilities](https://www.microsoft.com/en-us/security/blog/2025/07/22/disrupting-active-exploitation-of-on-premises-sharepoint-vulnerabilities/): July 2025 analysis of Linen Typhoon and Violet Typhoon.

6.  [Anthropic: Disrupting the first reported AI-orchestrated cyber espionage campaign](https://www.anthropic.com/news/disrupting-AI-espionage): Report on Operation GTG-1002 referenced by the slides.
