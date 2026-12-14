---
title: "Exchange Server SE CU1 for December 2026: New Product Key and Security Update Required"
navTitle: "Exchange SE CU1"
description: "Exchange Server SE CU1 and security update KB5133456 were released on December 10, 2026. CU1 introduces a new product key, among other changes; the SU must then be installed to address 13 vulnerabilities listed in the Security Update Guide."
date: "2026-12-10"
kategorie: "Exchange On-Premises / Hybrid"
timeToRead: "10 min read"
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
slug: "exchange-server-se-cu1-for-december-2026-new-product-key-and-security-update-required"
translationId: article-08b353519fc8cb25
translationOf: exchange-se-cu1-dezember-2026
translationSourceHash: 13ff91998db8479dea6ee8f2a8b7e384149e1ca23198861147e0418850c63b7e
translationModel: gpt-5.6-terra
translatedAt: 2026-12-11T10:53:18.269Z
translationReview: automatic
aktualisiert: 2026-12-11
url: https://rafaelpfister.ch/en/blog/exchange-server-se-cu1-for-december-2026-new-product-key-and-security-update-required
---

# Exchange Server SE CU1 for December 2026: New Product Key and Security Update Required

Microsoft released Cumulative Update 1 (CU1) for Exchange Server SE and security update KB5133456 on December 10, 2026. The Security Update Guide lists 13 vulnerabilities addressed in this release; none were publicly known in advance or are being actively exploited. A special aspect of this release: CU1 alone does not protect against these vulnerabilities; the security update is also required after upgrading to CU1.

## Which Exchange versions have the update available

As of December 10, 2026, the following builds are available for Exchange Server SE:

- **Exchange Server SE, Exchange Server SE CU1 Dec26SU**: KB5133456, Build 15.02.2956.6 (15.02.2956.006).
- **Exchange Server SE, Exchange Server SE CU1**: KB5086984, Build 15.02.2956.4 (15.02.2956.004).

You can compare your current version with the overview of [Exchange build numbers](/tools/exchange-builds).

Exchange Server 2016 and Exchange Server 2019 no longer receive updates; the Period 2 ESU program has ended. Microsoft considers both versions permanently vulnerable and recommends Exchange Server SE for on-premises installations.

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

[CVE-2026-118158](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-118158) and [CVE-2026-132575](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132575) are critical remote code execution vulnerabilities with a CVSS score of 9.8. Microsoft identifies a use-after-free flaw (CWE-416) for both, through which an unauthenticated attacker can execute code over the network.

For [CVE-2026-132569](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132569), Microsoft assesses exploitation as more likely in the current software version. The vulnerability has a CVSS score of 8.1 and is based on a heap-based buffer overflow (CWE-122). According to the FAQ, an unauthenticated attacker can send a specially crafted email attachment to an affected server and execute code on the server without user interaction.

[CVE-2026-118155](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-118155) is an elevation of privilege vulnerability with a CVSS score of 8.8. Microsoft describes improper authorization (CWE-863), through which an authenticated attacker can elevate their permissions over the network. For all 13 CVEs, Microsoft reports neither public disclosure nor active exploitation.

## Install CU1 and the security update in the correct order

CU1 includes fixes for non-security issues and new features. Microsoft lists, among other things, fixes for incorrect eDiscovery search results, decrypting IRM messages after enabling UseMSIPC, the certificate configuration of POP and IMAP after an upgrade, and an Active Directory replication issue during Exchange SE PrepareSchema on a Windows Server 2025 schema master.

CU1 also changes prerequisites and licensing. CU1 requires .NET Framework, Visual C++ 14 Redistributable, and IIS URL Rewrite; UCMA and the 2012 and 2013 Visual C++ Redistributables are no longer required. According to the Exchange Team announcement, you can remove the older Redistributables after the upgrade if no other software on the server uses them.

### New product key

Exchange SE RTM still accepted the Exchange 2019 key. Starting with CU1, a dedicated Exchange SE product key is required for every in-place upgrade from Exchange Server 2019 or Exchange SE RTM using a Standard or Enterprise key, as well as for every fresh CU1 installation. Without a new key, the server runs in evaluation mode with limited functionality. According to Microsoft, you can find the volume licensing key in the Microsoft 365 admin center under **Billing > Your products > View downloads and keys** (German interface: Billing > Your products).

Setup prompts for the key after successfully checking prerequisites. For an unattended upgrade, provide it as a parameter:

```powershell
.\Setup.exe /m:Upgrade /IAcceptExchangeServerLicenseTerms_DiagnosticDataON /ProductKey:"<Produktkey>"
```

<details class="options-details">
<summary>Explanation of options</summary>

| Option | Effect |
|---|---|
| `.\Setup.exe` | Starts Setup from the current directory. Microsoft requires the full path or the `.\` prefix; see [Installation and follow-up steps](#installation-und-nachbereitung). |
| `/m:Upgrade` | Updates the existing Exchange installation to CU1. |
| `/IAcceptExchangeServerLicenseTerms_DiagnosticDataON` | Accepts the license terms and enables diagnostic data submission; with `_DiagnosticDataOFF`, it remains disabled. The old switch without the addition has not worked since the September 2021 CUs. |
| `/ProductKey:"<Produktkey>"` | Stores the new Exchange SE key. With `0000-0000-0000-0000-0000`, the server continues to run in evaluation mode. |

</details>

According to Microsoft, the switch is a one-time process: once a server is on CU1 or later, you do not need to enter the key again for subsequent CUs. Microsoft notes an exception for servers used only for hybrid management: the in-place upgrade does not require a new key, and for a new installation, you can select the 180-day evaluation mode during Setup and then run the Hybrid Configuration Wizard.

### Security update after CU1

The Security Update Guide explicitly answers the protection question: CU1 without the December SU does not protect against the vulnerabilities mentioned. Therefore, install KB5133456 after KB5086984. The SU also fixes an issue with incorrect free/busy information from Microsoft Graph in an Exchange SE hybrid environment.

### TLS 1.3, certificates, and ActiveSync

CU1 supports TLS 1.3 on Windows Server 2022 and 2025 for all protocols, now including SMTP; TLS 1.3 is not available on Windows Server 2019. For a new CU1 installation on these operating systems, TLS 1.3 is enabled by default. According to the Exchange Team, upgrading to CU1 does not change existing TLS settings. For SMTP, only inbound TLS 1.3 on the Mailbox server frontend is enabled automatically. For outbound connections, set `FrontendProxyEnabled` on the Send connector; Edge Transport servers require a registry value:

```powershell
# Mailbox server: outbound SMTP over TLS 1.3
Set-SendConnector "Name des Connectors" -FrontendProxyEnabled $true

# Edge Transport server: SMTP over TLS 1.3
New-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\ExchangeServer\v15\Diagnostics" -Name "Tls13AdditionalProcesses" -Value "EdgeTransport" -Type String
```

<details class="options-details">
<summary>Explanation of options</summary>

| Option | Effect |
|---|---|
| `-FrontendProxyEnabled $true` | Routes the connector's outbound email through the Front End Transport service, which supports TLS 1.3. This changes mail flow; verify delivery afterward. |
| `Tls13AdditionalProcesses` = `EdgeTransport` | Also enables TLS 1.3 for the Edge server's transport process. |

</details>

ECC certificates are enabled by default starting with CU1; the registry key previously required for ECC is no longer needed. Microsoft continues to list RSA certificates as a requirement for Federation Trust, the Exchange OAuth certificate, and when AD FS claims-based authentication is configured.

The Exchange Team announcement also mentions two smaller enhancements. The validity period of self-signed certificates was previously fixed at five years; with CU1, `New-ExchangeCertificate` receives the `-NotBefore` and `-NotAfter` parameters, which let you set the start and end of validity yourself. In addition, very old or unsupported Exchange ActiveSync clients can now be blocked by client version using a Setting Override. Documentation for both features was not yet available as of December 11, 2026: the cmdlet reference does not yet list the two parameters, and the linked instructions for EAS blocking are not yet accessible. Microsoft itself notes in the announcement that documentation may be incomplete at release.

## Known issues

As of December 10, 2026, the KB articles for CU1 and the SU do not contain a section on known issues. The Exchange Team announcement of December 8 covers only the SU for Exchange SE RTM; as of that date, a separate primary announcement for CU1 and KB5133456 was not documented.

The unresolved OWA vulnerability CVE-2026-145693 remains unaffected by the new SU. The permanent fix is expected in a future Exchange SE update. Mitigation M2.1.0 therefore remains required, as described in the [article on the December security updates](/blog/exchange-security-updates-dezember-2026). Servers with mitigation for CVE-2026-42897 are already mitigated for CVE-2026-145693. Protection does not apply to OWA access with Internet Explorer or Microsoft Edge in Internet Explorer mode. M2.1.0 must appear under `MitigationsApplied` and must not be listed under `MitigationsBlocked`.

## Installation and follow-up steps

Before and after installation, use the [Exchange Server Health Checker](https://aka.ms/ExchangeHealthChecker) to check the update status and additional required steps. Microsoft recommends restarting the server before installing an update so that pending Windows updates are fully completed. If possible, test CU1 in a lab environment first. For an unattended installation, start Setup using the full path to `Setup.exe` or, from the CU directory, with the `.\` prefix. Otherwise, according to the Exchange Team, Setup may report success even though the installation did not complete. Install CU1 if the server is not yet at that level, then install KB5133456. Restart the server after Setup completes and check whether all Exchange services have started. According to Microsoft, disabled services indicate an interrupted installation. For errors during or after installation, Microsoft refers to the [SetupAssist script](https://aka.ms/ExSetupAssist).

According to Microsoft, Exchange Online is already protected against the vulnerabilities addressed by the SU. However, the SU must still be installed on Exchange servers and on servers and workstations with Exchange Management Tools. If you change the authentication certificate after installing an SU, run the Hybrid Configuration Wizard again. Security updates are cumulative; Microsoft advises against uninstalling them.

## Recommended approach

Plan the CU1 upgrade with the required product key and new prerequisites; on Windows Server 2022 and 2025, also check whether you want to enable TLS 1.3 for outbound SMTP and on Edge servers. Then install KB5133456 on all Exchange SE servers and systems with Exchange Management Tools, verify Build 15.02.2956.6 and the services, and keep Mitigation M2.1.0 enabled. Migration to Exchange Server SE is required for Exchange Server 2016 and 2019 because these versions no longer receive security updates. Exchange SE RTM remains supported under the N-1 rule and, according to the Exchange Team, receives security updates until the next CU is released. Hybrid environments and cloud archives for on-premises mailboxes, however, require the latest CU.

## Sources

1.  [Cumulative Update 1 for Exchange Server Subscription Edition: December 10, 2026 (KB5086984)](https://support.microsoft.com/help/5086984): CU1, resolved non-security issues, and download package.

2.  [Description of the security update for Microsoft Exchange Server Subscription Edition CU1: December 10, 2026 (KB5133456)](https://support.microsoft.com/help/5133456): Security update, CVE list, hybrid fix, and Health Checker note.

3.  [December 2026 Security Updates](https://api.msrc.microsoft.com/cvrf/v3.0/cvrf/2026-Dec): CVSS, vulnerability types, exploitation assessments, CWE, and FAQ for the 13 CVEs.

4.  [Exchange Server build numbers and release dates](https://learn.microsoft.com/en-us/exchange/new-features/build-numbers-and-release-dates): CU1 and CU1 Dec26SU builds and support status of older versions.

5.  [Release notes for Exchange Server Subscription Edition (SE)](https://learn.microsoft.com/en-us/exchange/release-notes): New prerequisites, licensing, TLS 1.3, and ECC certificates in CU1.

6.  [Upgrade to Exchange Server SE CU1 Product Key](https://learn.microsoft.com/en-us/exchange/plan-and-deploy/upgrade-to-exchange-server-se-cu1): Product key requirement and exception for hybrid management servers.

7.  [Released: December 2026 Exchange Server Security Updates](https://techcommunity.microsoft.com/blog/exchange/released-december-2026-exchange-server-security-updates/4579442): Installation guidance, Health Checker, Exchange Management Tools, and pending fix for CVE-2026-145693.

8.  [Critical Zero-Day Vulnerability in Microsoft Exchange Server](https://cert.europa.eu/publications/security-advisories/2026-023/): Continuing OWA Mitigation M2.1.0 and limitation for Internet Explorer clients.

9.  [Released: Exchange Subscription Edition (SE) Cumulative Update 1 – Microsoft Community Hub](https://techcommunity.microsoft.com/blog/exchange/released-exchange-subscription-edition-se-cumulative-update-1/4581076): December 10, 2026 announcement with product key, prerequisites, TLS 1.3, certificate validity period, EAS client blocking, installation guidance, and support rules.

10. [Exchange Server TLS configuration best practices – Microsoft Learn](https://learn.microsoft.com/exchange/plan-and-deploy/post-installation-tasks/security-best-practices/exchange-tls-configuration): TLS 1.3 support by operating system and commands for outbound SMTP and Edge Transport.

11. [Upgrade Exchange to the latest Cumulative Update – Microsoft Learn](https://learn.microsoft.com/exchange/plan-and-deploy/install-cumulative-updates): Syntax for unattended upgrades and licensing switches.
