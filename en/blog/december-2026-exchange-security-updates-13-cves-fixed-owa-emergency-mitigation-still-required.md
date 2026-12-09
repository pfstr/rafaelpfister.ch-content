---
title: "December 2026 Exchange Security Updates: 13 CVEs Fixed, OWA Emergency Mitigation Still Required"
navTitle: "Exchange SU 12/2026"
description: "Security update KB5133455 for Exchange Server SE fixes 13 vulnerabilities and updates the server to build 15.2.2562.58. There is still no permanent fix for the actively exploited OWA vulnerability CVE-2026-145693: the Microsoft mitigation must remain active."
date: "2026-12-09"
kategorie: "Exchange OnPrem / Hybrid"
timeToRead: "7 min read"
themen:
  - exchange-updates
  - exchange-onprem-hybrid
  - sicherheitsluecken
produkte:
  - "exchange-updates"
protokolle:
  - "releases"
  - "powershell"
  - "haertung"
slug: "december-2026-exchange-security-updates-13-cves-fixed-owa-emergency-mitigation-still-required"
translationId: article-88e8948f56d8b0fd
translationOf: exchange-security-updates-dezember-2026
url: https://rafaelpfister.ch/en/blog/december-2026-exchange-security-updates-13-cves-fixed-owa-emergency-mitigation-still-required
translationSourceHash: 1638323a4686d1789e7878a0a529d71d422692d82ad4c42cf63d058aa9c765d3
translationModel: gpt-5.6-terra
translatedAt: 2026-12-09T09:20:47.669Z
translationReview: automatic
---

# December 2026 Exchange Security Updates: 13 CVEs Fixed, OWA Emergency Mitigation Still Required

On December 8, 2026, Microsoft released a security update (SU) for Exchange Server SE. KB5133455 fixes 13 vulnerabilities; according to the Security Update Guide, none of them were publicly known in advance or actively exploited. What is unusual this month is that the already actively exploited OWA vulnerability CVE-2026-145693 is not part of the SU: its emergency mitigation remains necessary.

## Which Exchange versions the update is available for

The December 8, 2026 SU is available for the following version:

- **Exchange Server SE, Exchange Server SE RTM Dec26SU**: KB5133455, build 15.2.2562.58 (15.02.2562.058).

You can compare your current version with the overview of [Exchange build numbers](/tools/exchange-builds).

Exchange 2016 and Exchange 2019 are no longer supported, are no longer tested for vulnerabilities, and no longer receive updates. The Period 2 ESU program has ended. Microsoft considers both versions permanently vulnerable and recommends migrating to Exchange Server SE. Exchange Online is already protected against the vulnerabilities fixed by this SU. In hybrid environments, however, the SU must still be installed on every Exchange server as well as on servers and workstations with Exchange Management Tools.

## Overview of the vulnerabilities

| CVE | Type | CVSS |
| --- | --- | --- |
| CVE-2026-118155 | Elevation of Privilege | 8.8 |
| CVE-2026-118158 | Remote Code Execution | 9.8 |
| CVE-2026-132569 | Remote Code Execution | 8.1 |
| CVE-2026-132570 | Elevation of Privilege | 6.5 |
| CVE-2026-132571 | Information Disclosure | 5.9 |
| CVE-2026-132572 | Remote Code Execution | 8.1 |
| CVE-2026-132573 | Spoofing | 9.3 |
| CVE-2026-132575 | Remote Code Execution | 9.8 |
| CVE-2026-132576 | Elevation of Privilege | 6.5 |
| CVE-2026-132577 | Denial of Service | 7.5 |
| CVE-2026-132578 | Spoofing | 7.4 |
| CVE-2026-139917 | Elevation of Privilege | 7.4 |
| CVE-2026-139921 | Elevation of Privilege | 5.4 |

Microsoft rates four Remote Code Execution vulnerabilities as *Critical*. [CVE-2026-118158](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-118158) and [CVE-2026-132575](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132575) each have a CVSS score of 9.8. With CVE-2026-118158, an unauthenticated attacker can send a crafted email with an attachment. Exchange processes the attachment automatically for indexing; the recipient does not need to open either the message or the attachment. Microsoft identifies a use-after-free error (CWE-416) as the cause.

[CVE-2026-132569](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132569) has a CVSS score of 8.1 and is the only one of the 13 vulnerabilities for which Microsoft rates exploitation as “Exploitation More Likely” for the current software version. According to the FAQ, an unauthenticated attacker can send a crafted email attachment and execute code on the server without user interaction. The cause is a heap-based buffer overflow (CWE-122).

[CVE-2026-118155](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-118155) also affects access to mailbox data: an authenticated attacker with delegated eDiscovery permissions can perform mailbox management operations outside their assigned scope. This can enable unauthorized access to mailbox contents and changes to mailbox objects. Microsoft rates the vulnerability at CVSS 8.8; the cause is improper authorization (CWE-863). Microsoft reports neither public disclosure nor active exploitation for any of the 13 CVEs.

## Two fixed functional issues

KB5133455 fixes two additional issues: Modern Auth with a New-AuthServer could fail because of an incorrect hash calculation for `federationmetadata.xml`. OAuth authentication could also trigger an excessive number of LDAP queries. The KB article does not list any additional post-installation steps for these two fixes.

## CVE-2026-145693: Mitigation remains required

The December SU does not fix the actively exploited OWA vulnerability [CVE-2026-145693](/blog/exchange-owa-zero-day-cve-2026-145693). Microsoft says a future Exchange SE update will provide a permanent fix; as of December 9, 2026, no release date is known. Under certain interaction conditions, the vulnerability allows JavaScript to be executed in the browser context when a user opens a crafted email in Outlook Web Access.

The mitigation is the same as for CVE-2026-42897. According to Microsoft, servers where the previous mitigation remains active are already mitigated for CVE-2026-145693. The Exchange Emergency Mitigation Service enables the measure automatically, provided it is active and Exchange is at least at the June 2026 level. For disconnected or isolated environments, Microsoft names the Exchange on-premises Mitigation Tool as an alternative. The mitigation does not protect access to OWA with Internet Explorer or Microsoft Edge in Internet Explorer mode because these clients do not support Content Security Policy.

Administrators who previously blocked mitigation M2.1.0 will not automatically receive it again through the Exchange Emergency Mitigation Service. CERT-EU provides the following command for verification:

```powershell
Get-ExchangeServer | Format-List Name, MitigationsApplied, MitigationsBlocked
```

M2.1.0 must appear under `MitigationsApplied` and must not appear under `MitigationsBlocked`. The [article about the OWA issue](/blog/exchange-owa-zero-day-cve-2026-145693) contains further information about the mitigation.

## Known issues

The KB5133455 article does not contain a Known Issues section, and the SU announcement does not mention any known issues for this update (as of December 9, 2026). Microsoft also notes that the documentation may still be incomplete at the time of publication. The mitigation for CVE-2026-145693 has known effects: the calendar print feature in OWA does not work, inline images may display incorrectly in the reading pane, the `OWACalendar.Proxy` health set may appear unhealthy, and published calendars may fail with error 500. Microsoft suggests the Outlook desktop client as an alternative for printing and inline images; calendar data can also be copied or captured as a screenshot.

## Installation and follow-up

Before installation, Microsoft recommends using the [Exchange Server Health Checker](https://aka.ms/ExchangeHealthChecker) to determine which CUs, SUs, or manual steps are required for the servers. Then install KB5133455, restart the server, and verify that all Exchange services have started. According to Microsoft, services disabled after setup indicate an interrupted installation. For errors during or after installation, Microsoft refers to the [SetupAssist script](https://aka.ms/ExSetupAssist).

The installation file is named `ExchangeSubscriptionEdition-KB5133455-x64-en.exe`; the update is designated SU13 and replaces the November SU KB5133453. SUs are cumulative, so installing the current SU on a supported version is sufficient. Microsoft advises against uninstalling security updates. After installing the SU, replace the Auth certificate and rerun the Hybrid Configuration Wizard in hybrid environments.

Also install Windows Server updates regularly. For the December cycle, Microsoft references CVE-2026-135353, which may affect Exchange, as well as the .NET update for CVE-2026-142748 for all Exchange servers.

## Recommended approach

Install KB5133455 promptly on all Exchange SE servers and systems with Exchange Management Tools. Then verify build 15.2.2562.58 and the Exchange services. At the same time, check the active M2.1.0 mitigation for CVE-2026-145693 and leave it in place until the announced permanent fix is available. Exchange 2016 and 2019 need to be replaced with Exchange Server SE, as Microsoft no longer provides security updates for these versions.

## Sources

1.  [Released: December 2026 Exchange Server Security Updates – Microsoft Community Hub](https://techcommunity.microsoft.com/blog/exchange/released-december-2026-exchange-server-security-updates/4579442): Announcement of the SU, supported version, installation guidance, and ESU and hybrid notes.

2.  [Description of the security update for Microsoft Exchange Server Subscription Edition RTM: December 08, 2026 (KB5133455) – Microsoft Support](https://support.microsoft.com/help/5133455): CVE list, fixed functional issues, installation file, and replaced November SU.

3.  [December 2026 Security Updates – Microsoft Security Response Center](https://api.msrc.microsoft.com/cvrf/v3.0/cvrf/2026-Dec): CVSS scores, CVE types, exploitation assessments, causes, and FAQ details for the 13 vulnerabilities.

4.  [Exchange Server build numbers and release dates – Microsoft Learn](https://learn.microsoft.com/en-us/exchange/new-features/build-numbers-and-release-dates): Build 15.2.2562.58 from December 8, 2026, and the support status of older Exchange versions.

5.  [Addressing the Exchange Server December 2026 vulnerability CVE-2026-145693 – Microsoft Community Hub](https://techcommunity.microsoft.com/blog/exchange/addressing-the-exchange-server-december-2026-vulnerability-cve-2026-145693/4579588): Active exploitation, mitigation still required, limitations, and the pending permanent fix.

6.  [Critical Zero-Day Vulnerability in Microsoft Exchange Server – CERT-EU](https://cert.europa.eu/publications/security-advisories/2026-023/): Verification of mitigation M2.1.0 and a note about unprotected Internet Explorer clients.

7.  [New security updates for Exchange Server (December 2026) – Frankys Web](https://www.frankysweb.de/neue-sicherheitsupdates-fuer-exchange-server-dezember-2026/): German-language assessment of the 13 CVEs and the OWA mitigation that remains required.

8.  [Exchange Server Health Checker – Microsoft CSS-Exchange](https://aka.ms/ExchangeHealthChecker): Verification of the update status and further required steps.
