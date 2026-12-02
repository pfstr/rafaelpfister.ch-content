---
title: "Entra Connect Sync 2.6.84.0: What changes and who should update now"
navTitle: "Entra Connect 2.6.84"
description: "The security release brings Passkey support and changes to app authentication, PowerShell, and Password Hash Sync. The previous version was withdrawn, so the update requires a phased decision."
date: "2026-07-17"
kategorie: "Microsoft Entra"
timeToRead: "11 min read"
themen:
  - microsoft-entra
  - active-directory-entra
slug: "entra-connect-sync-2-6-84-0"
translationOf: "entra-connect-2-6-84-0"
draft: false
translationId: article-85bd27acb917e406
translatedAt: 2026-12-02T10:55:56.342Z
translationReview: required
translationSourceHash: 4e86004e407daebf40b699b8d68db7ba6deace4a27e31e29e727635342d2dfd0
translationModel: gpt-5.6-terra
url: https://rafaelpfister.ch/en/blog/entra-connect-sync-2-6-84-0
---

# Entra Connect Sync 2.6.84.0: What changes and who should update now

Microsoft released Entra Connect Sync 2.6.84.0 as a security release on July 7, 2026, and recommends upgrading promptly. At the same time, the direct predecessor, 2.6.79.0, was withdrawn because of an installer issue discovered afterward. The consequence is neither “install immediately everywhere” nor “wait and ignore it”: affected systems and systems that will soon fall out of support should move quickly, while everyone else can test the update in a controlled manner first.

## Why this release warrants particular caution

The 2.6 line of Entra Connect Sync has had a bumpy start. A brief recap, because it is relevant to the update decision:

- **2.6.1.0** (February 2026) fixed, among other things, an issue where editing the Entra ID Connector configuration in Synchronization Service Manager deleted the Application-Based Authentication parameters, causing the wizard and certificate rotation to fail. For all 2.5 versions, the notable recommendation was therefore simply not to use the product’s management interface.
- **2.6.3.0** (March 2026) was a hotfix for an issue where auto-upgrade could unexpectedly stop the Entra Connect server. The workaround at the time: auto-upgrade detects manually modified configuration files and simply skips those servers.
- **2.6.79.0** (June 2026) was completely withdrawn after release. The installer is no longer available; according to Microsoft, anyone who installed the version should uninstall it and install 2.6.84.0. Microsoft does not document what exactly the issue was.

As of today, version 2.6.84.0 is available only for download through the Microsoft Entra Admin Center (“Released for download”). An auto-upgrade rollout has not yet been announced. That, too, is a signal: Microsoft itself is not yet broadly deploying the version to existing installations.

## New features

### Phishing-resistant sign-in in the setup wizard (Preview)

The setup wizard now supports sign-in with Passkeys and FIDO2 security keys through Windows Web Account Manager (WAM). The background: since 2024/2025, Microsoft has been gradually enforcing MFA for sign-ins to Azure and Entra management interfaces, and many organizations have restricted their admin accounts through Conditional Access to phishing-resistant methods (FIDO2, Passkeys, certificate-based authentication). Until now, those properly secured accounts could not sign in to the Entra Connect wizard because the embedded sign-in dialog did not support those methods. In practice, this led to awkward workarounds, such as dedicated “setup accounts” with weaker authentication requirements just to get through the wizard. This gap is now closing, albeit initially as a Preview.

### Support for the French Sovereign Cloud

2.6.84.0 adds support for the French Sovereign Cloud environment, including Pass-through Authentication, Seamless Single Sign-On, Password Writeback, and Health Agent monitoring. Along with this, an issue was fixed where the Application Proxy cloud name in the France Cloud was not resolved correctly and PTA registration failed with “EnvironmentName attribute is invalid.”

## Behavioral changes in detail

The most interesting part of the release is not the new features, but the changed behaviors. Several of them correct design decisions that have caused surprises in practice.

### Auto-upgrade no longer destroys customized configuration files

This is the change with the longest history. Until now, auto-upgrade completely overwrote the `miiserver.exe.config` file during an update. Manual customizations were lost. This may sound like an edge case, but it was not: Microsoft itself instructed administrators in FIPS environments to edit this exact file so that Password Hash Synchronization would work with FIPS mode enabled. Anyone who followed the official guidance therefore had a “modified” configuration file.

The consequences became apparent during upgrades to 2.5.190.0 and 2.6.1.0 as a known issue: if the installer detects a modified `miiserver.exe.config`, it leaves the file untouched; however, the new assembly binding is then missing, and the synchronization service fails after the upgrade with `System.IO.FileLoadException: Could not load file or assembly 'System.Diagnostics.DiagnosticSource, Version=6.0.0.1'`. The documented workaround: manually add a bindingRedirect in the `assemblyBinding` section of `miiserver.exe.config` (under `%programfiles%\Microsoft Azure AD Sync\Bin`):

```xml
<dependentAssembly>
  <assemblyIdentity name="System.Diagnostics.DiagnosticSource" publicKeyToken="cc7b13ffcd2ddd51" culture="neutral" />
  <bindingRedirect oldVersion="0.0.0.0-8.0.0.0" newVersion="8.0.0.0" />
</dependentAssembly>
```

Then restart the ADSync service. The 2.6.3.0 hotfix mitigated the issue only for auto-upgrade: affected servers were simply skipped and remained on the old version. With 2.6.84.0 comes the actual solution: the upgrade process merges customer customizations with the new configuration and validates the result before applying it. Anyone manually upgrading from an affected version should still check the state of their `miiserver.exe.config` beforehand and back up the file: the merge mechanism is new and therefore has not yet been proven in practice.

### Application-Based Authentication: no more silent fallback or silent migration

As a reminder: since 2.5.76.0, Application-Based Authentication (ABA) has been generally available and is the default. Instead of the old Directory Synchronization Account (a cloud account with a stored password), the sync server authenticates as an Entra ID application with a certificate, ideally protected by TPM. This is a much more robust architecture: no password that can leak, and a credential bound to the machine.

2.6.84.0 cleans up two behaviors that undermined this security gain:

**No more silent fallback.** If ABA setup failed in the wizard, setup previously fell back silently to the legacy account. The result: the administrator believed they had certificate-based sign-in, but the server was actually running with the old password account. A classic fail-open pattern. The wizard now stops with a clear error message (“Microsoft Entra Connect could not configure application-based authentication for this server. Setup cannot continue.”), so the root cause is fixed rather than concealed.

**No more automatic background migration.** Previously, Entra Connect automatically migrated existing servers from the legacy account to ABA while sync was running. Well-intentioned from a security perspective, but a significant operational risk: an authentication method changes without notice, without a change window, and without anyone knowing. And if something goes wrong in the process (TPM issues, Conditional Access conflicts, firewall), synchronization stops. The new rule is: only new installations configure ABA automatically; existing servers switch only when an administrator launches the wizard and explicitly selects **Configure application-based authentication to Microsoft Entra ID**. The change therefore returns to where it belongs: a planned change.

TPM handling has also been improved: setup now tests a certificate’s signing capability in advance and handles TPM signature verification correctly. On servers with faulty TPM firmware that cannot generate a valid signature, setup falls back in a controlled manner to a software-based certificate. This also has history: TPM-related ABA failures extended across several earlier releases (2.5.79.0, 2.5.190.0), including due to incompatibilities between TPM implementations and the standard signing method of the MSAL library.

### PowerShell cmdlets now require an explicit admin sign-in

A change script operators need to know about: the `Set-ADSyncAADCompanyFeature` and `Set-ADSyncAADPasswordSyncState` cmdlets, which change cloud configuration, now require the `-AADUsername` parameter for interactive admin authentication. The wizard itself also no longer writes cloud changes using stored service credentials, but through an interactive MSAL sign-in. And the uninstall wizard asks for admin credentials to clean up cloud configuration; if you skip this, cleanup takes place only locally.

The background is the same common thread as with ABA: actions against the tenant should be attributable to a real, traceable administrator identity rather than an anonymous service account. This aligns with a bug fix in the same release: previously, admin audit logging recorded the service account identity rather than the administrator actually making changes to synchronization rules—audit trail that fails its purpose. Together, the two changes produce usable auditing. The practical consequence: anyone who previously called these cmdlets unattended in scripts must redesign these workflows; interactive authentication and automation do not mix.

### PHS self-healing removed

The least conspicuous but conceptually interesting change: Password Hash Synchronization no longer re-enables its cloud feature flag automatically in the background. If the flag is disabled, an administrator must explicitly enable it again.

Previously, if PHS was disabled at the tenant level—deliberately or accidentally—the feature “healed” itself and turned back on. For environments that had intentionally disabled PHS, such as for compliance reasons because no password hashes may flow to the cloud, or during a migration phase, this was a feature overriding a documented administrator decision. It was difficult to justify that a mechanism synchronizing password hashes could reactivate itself on its own.

However, the downside should not be overlooked: self-healing also saved environments where the flag was disabled by an error or a failed script without anyone noticing. That safeguard is now gone. Anyone using PHS in production, even only as a fallback for emergency sign-in, should actively monitor PHS status in the future, for example through Entra Connect Health or by checking synchronization heartbeat values.

### Updated components: SQL LocalDB 2022, MSAL, VC++ runtime

Less spectacular but overdue is the modernization of bundled components:

- **SQL Server LocalDB 2019 → 2022.** Entra Connect’s internal database was previously based on SQL Server 2019 Express LocalDB, a version whose mainstream support ended in February 2025. With SQL Server 2022, the installation is once again on a version with active support.
- **MSAL 4.64.1 → 4.83.3.** The Microsoft Authentication Library is the central component for all token acquisition (ABA, wizard sign-in, PowerShell). The jump of around twenty minor versions includes the accumulated fixes and improvements in the library.
- **Visual C++ Redistributable 2013 → 2015–2022 (14.42).** What is notable here is less the update than the legacy dependency: until this release, Entra Connect required a runtime environment whose support ended in April 2024. The VC++ 2013 dependency has now been removed completely.

This aligns with the general note in the release notes that “multiple security vulnerabilities in bundled third-party dependencies” have been fixed. That is likely the main reason it is classified as a security release: outdated bundled components are not a cosmetic issue in a product running with near-Domain Admin privileges at the center of identity infrastructure.

## The remaining bug fixes

For completeness, the remaining fixes:

- **Metaverse search in Synchronization Service Manager** has been repaired. After the warning not to use the interface at all in older versions, it now appears to be maintained again.
- **PowerShell diagnostic report (HTML)** renders correctly again; relevant for anyone using `Invoke-ADSyncDiagnostics` for support cases.
- **Generic SQL Connector:** Profile creation failed because required parameters were not populated during configuration. This affects environments that connect additional directories through the GSQL connector.
- **China Cloud:** The instance name was not correctly resolved by the discovery endpoint API, which could cause cloud instance detection to fail.
- **Admin audit logging** now records the actual administrator rather than the service account for changes to synchronization rules (see above).

## Support deadlines: who still needs to act now

Since March 2023, Entra Connect Sync 2.x has followed a strict retirement policy: each version falls out of support twelve months after the release of its successor. The current deadlines:

| Version | End of support |
| --- | --- |
| 2.5.3.0 | **July 31, 2026** |
| 2.5.76.0 | September 1, 2026 |
| 2.5.79.0 | October 23, 2026 |
| 2.5.190.0 | February 2, 2027 |
| 2.6.1.0 | March 10, 2027 |
| 2.6.3.0 | July 7, 2027 |

Anyone still running 2.5.3.0 therefore has only two weeks of support remaining. The question here is not whether to update, but only which version to update to. Microsoft also emphasizes that out-of-support versions can “unexpectedly” stop working; synchronization for the retired 1.x versions has in fact already been disabled server-side. The minimum requirements remain .NET Framework 4.7.2 and TLS 1.2; the installer is available exclusively in the Entra Admin Center (Entra ID → Entra Connect → Get started), no longer in the Download Center.

## Recommendation by starting version

Microsoft recommends updating “as soon as possible.” However, that exact recommendation also appeared above version 2.6.79.0, the version that was subsequently withdrawn. The recent release history—withdrawn installer, hotfix for stopped servers, UI warnings across multiple versions—justifies a sober assessment rather than a reflex.

My assessment for typical environments:

**Waiting a few weeks is reasonable** if you are running a still-supported version (2.5.190.0 or later), none of the fixed issues affects you urgently, and none of the new features is needed. Based on the release notes, the fixed security vulnerabilities are in bundled third-party components; an Entra Connect server should in any case be isolated enough—no internet access except to Microsoft endpoints, no interactive sign-ins, Tier 0 treatment—that the window is defensible. If the version remains unrecalled for several weeks and Microsoft starts the auto-upgrade rollout, that is a much better quality signal than any announcement.

**You should act quickly** if any of these points applies:

- **You have 2.6.79.0 installed.** The instruction is clear: uninstall it and install 2.6.84.0; do not wait.
- **You are running 2.5.3.0** (end of support July 31, 2026) or an even older, already expired version.
- **One of the fixed issues directly affects you**, such as ABA setup on TPM servers, the GSQL connector, or the audit requirement that rule changes be attributed to the correct administrator.

For the upgrade itself, the usual approach applies—and is especially advisable given this release history: export the configuration beforehand (the wizard offers **View or export current configuration**), apply the update first on a staging mode server and test sync cycles, the wizard, and certificate rotation there, then update the active server. Anyone with a customized `miiserver.exe.config` should back it up before the update and verify afterward that the new merge mechanism has correctly retained the customizations. And anyone running scripts with `Set-ADSyncAADCompanyFeature` or `Set-ADSyncAADPasswordSyncState` should test them before the production rollout; otherwise, they will fail on the new mandatory parameter.

## Sources

1. [Microsoft Entra Connect: Version release history – Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/reference-connect-version-history): Official release notes for 2.6.84.0, including the withdrawal notice for 2.6.79.0, the retirement table, and the known issue with modified miiserver.exe.config.
1. [Microsoft Entra Connect: Upgrade from a previous version to the latest – Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-upgrade-previous-version): Upgrade procedure, including swing migration through a staging mode server.
1. [Authenticate to Microsoft Entra ID by using application identity – Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/authenticate-application-id): How Application-Based Authentication works to replace the legacy service account.
1. [Microsoft Entra Connect: Phishing-resistant authentication – Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-passwordless-authentication): The new Passkey/FIDO2 sign-in in the setup wizard through Windows Web Account Manager.
1. [Microsoft Entra Connect: Automatic upgrade – Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-install-automatic-upgrade): The mechanics and requirements of auto-upgrade, whose rollout for 2.6.84.0 is still pending.
1. [Auditing administrator events in Microsoft Entra Connect Sync – Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/admin-audit-logging): Admin audit logging, whose identity attribution for synchronization rules was corrected in this release.
1. [SQL Server 2019 – Microsoft Lifecycle](https://learn.microsoft.com/en-us/lifecycle/products/sql-server-2019): Support dates for the previously bundled LocalDB base, whose mainstream support ended in February 2025.
