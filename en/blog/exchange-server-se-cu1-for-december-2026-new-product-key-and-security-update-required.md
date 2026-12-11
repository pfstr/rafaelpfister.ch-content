---
title: "Exchange Server SE CU1 for December 2026: New product key and security update required"
navTitle: "Exchange SE CU1"
description: "Exchange Server SE CU1 and security update KB5133456 were released on December 10, 2026. CU1 introduces a new product key, among other changes; the SU must then be installed to address 13 vulnerabilities listed in the Security Update Guide."
date: "2026-12-10"
kategorie: "Exchange On-Premises / Hybrid"
timeToRead: "8 min read"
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
url: https://rafaelpfister.ch/en/blog/exchange-server-se-cu1-for-december-2026-new-product-key-and-security-update-required
translationSourceHash: 2849aa1bae1a84493018d14e2b46df96b8195ac5bcb90fedee01e7b2101c9d5b
translationModel: gpt-5.6-terra
translatedAt: 2026-12-10T23:22:19.843Z
translationReview: automatic
---

# Exchange Server SE CU1 for December 2026: New product key and security update required

Microsoft released Cumulative Update 1 (CU1) for Exchange Server SE and security update KB5133456 on December 10, 2026. The Security Update Guide lists 13 vulnerabilities addressed by the release; none were publicly known in advance or are being actively exploited. A special aspect of this release: CU1 alone does not protect against these vulnerabilities; the security update is also required after upgrading to CU1.

## Which Exchange versions the update is available for

As of December 10, 2026, the following builds are available for Exchange Server SE:

- **Exchange Server SE, Exchange Server SE CU1 Dec26SU**: KB5133456, Build 15.02.2956.6 (15.02.2956.006).
- **Exchange Server SE, Exchange Server SE CU1**: KB5086984, Build 15.02.2956.4 (15.02.2956.004).

You can compare your current version with the [Exchange build numbers](/tools/exchange-builds) overview.

Exchange Server 2016 and Exchange Server 2019 no longer receive updates, and the Period 2 ESU program has ended. Microsoft classifies both versions as permanently vulnerable and recommends Exchange Server SE for on-premises installations.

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

For [CVE-2026-132569](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132569), Microsoft rates exploitation as more likely in the current software version. The vulnerability has a CVSS score of 8.1 and is based on a heap-based buffer overflow (CWE-122). According to the FAQ, an unauthenticated attacker can send a specially crafted email attachment to an affected server and execute code on the server without user interaction.

[CVE-2026-118155](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-118155) is an elevation-of-privilege vulnerability with a CVSS score of 8.8. Microsoft describes improper authorization (CWE-863), through which an authenticated attacker can elevate their privileges over the network. Microsoft reports neither public disclosure nor active exploitation for all 13 CVEs.

## Install CU1 and the security update in the correct order

CU1 includes fixes for non-security issues and new features. Microsoft lists fixes for incorrect eDiscovery search results, the decryption of IRM messages after enabling UseMSIPC, the certificate configuration of POP and IMAP after an upgrade, and an Active Directory replication issue with Exchange SE PrepareSchema on a Windows Server 2025 schema master.

CU1 also changes requirements and licensing. CU1 requires .NET Framework, Visual C++ 14 Redistributable, and IIS URL Rewrite; UCMA and the Visual C++ Redistributables 2012 and 2013 are no longer required. When upgrading from Exchange Server 2019 or Exchange SE RTM to CU1, a new Exchange Server SE product key is generally required. Microsoft specifies an exception for servers used only for hybrid management. For a new installation for hybrid management, you can select the 180-day evaluation mode during setup and then run the Hybrid Configuration Wizard.

The Security Update Guide explicitly answers the protection question: CU1 without the December SU does not protect against the listed vulnerabilities. Therefore, install KB5133456 after KB5086984. The SU also fixes an issue with incorrect free/busy information from Microsoft Graph in an Exchange SE hybrid environment.

CU1 supports TLS 1.3 for SMTP. Inbound SMTP is enabled by default; outbound SMTP and Edge Transport require additional configuration. ECC certificates are enabled by default starting with CU1. For Federation Trust, the Exchange OAuth certificate, and configured AD FS claims-based authentication, Microsoft continues to list RSA certificates as a requirement.

## Known issues

As of December 10, 2026, the KB articles for CU1 and the SU contain no section on known issues. The Exchange Team announcement from December 8 covers only the SU for Exchange SE RTM; as of this date, no separate primary announcement for CU1 and KB5133456 was documented.

The open OWA vulnerability CVE-2026-145693 remains unaffected by the new SU. The permanent fix is planned for a future Exchange SE update. Mitigation M2.1.0 therefore remains required, as described in the [article on the December security updates](/blog/exchange-security-updates-dezember-2026). Servers with the mitigation for CVE-2026-42897 are already mitigated for CVE-2026-145693. Protection does not apply to OWA access using Internet Explorer or Microsoft Edge in Internet Explorer mode. M2.1.0 must appear under `MitigationsApplied` and must not be listed under `MitigationsBlocked`.

## Installation and follow-up steps

Before and after installation, use the [Exchange Server Health Checker](https://aka.ms/ExchangeHealthChecker) to check the update status and other required steps. Microsoft recommends restarting the server before installing an update. Install CU1 if the server is not yet at that level, then install KB5133456. Restart the server after setup is complete and verify that all Exchange services have started. According to Microsoft, disabled services indicate an interrupted installation. For errors during or after installation, Microsoft refers to the [SetupAssist script](https://aka.ms/ExSetupAssist).

According to Microsoft, Exchange Online is already protected against the vulnerabilities addressed by the SU. However, the SU must still be installed on Exchange servers as well as servers and workstations with Exchange Management Tools. After installing an SU, change the Auth certificate and run the Hybrid Configuration Wizard again. Security updates are cumulative; Microsoft advises against uninstalling them.

## Recommended approach

Plan the CU1 upgrade with the required product key and the new prerequisites. Then install KB5133456 on all Exchange SE servers and systems with Exchange Management Tools, check Build 15.02.2956.6 and the services, and keep mitigation M2.1.0 active. Migration to Exchange Server SE is required for Exchange Server 2016 and 2019 because these versions no longer receive security updates.

## Sources

1.  [Cumulative Update 1 for Exchange Server Subscription Edition: December 10, 2026 (KB5086984)](https://support.microsoft.com/help/5086984): CU1, fixed non-security issues, and download package.

2.  [Description of the security update for Microsoft Exchange Server Subscription Edition CU1: December 10, 2026 (KB5133456)](https://support.microsoft.com/help/5133456): Security update, CVE list, hybrid fix, and Health Checker note.

3.  [December 2026 Security Updates](https://api.msrc.microsoft.com/cvrf/v3.0/cvrf/2026-Dec): CVSS, vulnerability types, exploitation assessments, CWE, and FAQ for the 13 CVEs.

4.  [Exchange Server build numbers and release dates](https://learn.microsoft.com/en-us/exchange/new-features/build-numbers-and-release-dates): Builds for CU1 and CU1 Dec26SU, as well as the support status of older versions.

5.  [Release notes for Exchange Server Subscription Edition (SE)](https://learn.microsoft.com/en-us/exchange/release-notes): New requirements, licensing, TLS 1.3, and ECC certificates in CU1.

6.  [Upgrade to Exchange Server SE CU1 Product Key](https://learn.microsoft.com/en-us/exchange/plan-and-deploy/upgrade-to-exchange-server-se-cu1): Product key requirement and exception for hybrid management servers.

7.  [Released: December 2026 Exchange Server Security Updates](https://techcommunity.microsoft.com/blog/exchange/released-december-2026-exchange-server-security-updates/4579442): Installation guidance, Health Checker, Exchange Management Tools, and the pending fix for CVE-2026-145693.

8.  [Critical Zero-Day Vulnerability in Microsoft Exchange Server](https://cert.europa.eu/publications/security-advisories/2026-023/): Ongoing OWA mitigation M2.1.0 and the limitation for Internet Explorer clients.
