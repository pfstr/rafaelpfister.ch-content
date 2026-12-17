---
title: "Zimbra Collaboration 10.1.23: 20 Security Fixes, Modern UI 5.0.0 with CSP, and a New Installation Order"
navTitle: "Zimbra Collaboration 10.1.23"
description: "Zimbra Collaboration 10.1.23, released on December 17, 2026, fixes 20 security issues, including two authenticated RCE vulnerabilities, a command injection, and Java4Shell in the bundled OpenJDK. Modern UI 5.0.0 is installed separately; custom Zimlets must be adapted beforehand and CSP must be disabled during the update."
date: "2026-12-17"
kategorie: "Zimbra"
timeToRead: "8 min read"
themen:
  - zimbra
produkte:
  - "zimbra"
protokolle:
  - "releases"
  - "haertung"
slug: "zimbra-collaboration-10-1-23-20-security-fixes-modern-ui-5-0-0-with-csp-and-a-new-installation"
translationId: article-c41cdb6af7612824
translationOf: zimbra-releases-10-1-23
url: https://rafaelpfister.ch/en/blog/zimbra-collaboration-10-1-23-20-security-fixes-modern-ui-5-0-0-with-csp-and-a-new-installation
translationSourceHash: a467b12f46acfe961aa0cf13a5fbae555a4c895c2eb0f4a8303162c8616976d5
translationModel: gpt-5.6-terra
translatedAt: 2026-12-17T09:37:25.579Z
translationReview: required
---

# Zimbra Collaboration 10.1.23: 20 Security Fixes, Modern UI 5.0.0 with CSP, and a New Installation Order

On December 17, 2026, Zimbra released patch release 10.1.23 of Zimbra Collaboration. The release notes list 20 security fixes, including two authenticated remote code execution vulnerabilities, a command injection, privilege escalation through `sudo`, an authorization bypass in mailbox delegation, and numerous XSS vulnerabilities in the Classic Web Client. The bundled OpenJDK is upgraded to 17.0.21.1, thereby fixing Java4Shell (CVE-2026-114938). The release also includes Modern UI 5.0.0 with Content Security Policy (CSP), MFA for Exchange ActiveSync, and around 20 bug fixes. The release changes the installation process: Modern UI packages are installed separately from `zimbra-patch`, and custom Modern Zimlets must be adapted beforehand. It is intended for all operators of Zimbra 10.1. The previous version with NGINX fixes in the proxy is described in the article on [Zimbra Collaboration 10.1.22](/blog/zimbra-releases-10-1-22).

## Version overview

| Version | Date | Type | Key points |
|---|---|---|---|
| 10.1.23 | December 17, 2026 | Patch release | 20 security fixes (including RCE, command injection, XSS, OpenJDK 17.0.21.1 for CVE-2026-114938), Modern UI 5.0.0 with CSP, MFA for ActiveSync, separate installation of Modern UI packages |

## Security fixes in 10.1.23

The table of security fixes in the release notes contains only a description for each entry, without a CVE ID, CVSS score, or severity rating; the two OpenJDK entries are exceptions. As of December 17, 2026, the Zimbra Security Advisories page did not yet contain entries for 10.1.23. None of the fixes is marked as exploited in the release notes.

Server-side fixes:

- **Authenticated remote code execution (two vulnerabilities):** In the Admin SOAP API, the `zimbraMtaMyNetworks` attribute is now strictly validated; when creating the configuration, the `zimbraSpamSubjectTag` attribute is properly escaped. Both vulnerabilities require authentication.
- **Command injection in `zmauditswatch`: ** The vulnerability allowed unauthorized system commands to be executed when `zimbra_additional_logging` is enabled.
- **Local privilege escalation:** `sudo` permissions for the `zmunbound` tool have been restricted.
- **Authorization bypass in mailbox delegation:** Zimbra removed the legacy SOAP handlers `GrantPermissionRequest` and `RevokePermissionRequest`. Check whether custom scripts or integrations still use these requests.
- **Sending through external virtual accounts:** External virtual accounts could send messages through modified SOAP requests and place them in internal users’ “Sent” folder. The server now verifies whether the account matches the signed-in user and whether the external account is allowed to send (ZBUG-5175).

Web Client fixes:

- **Reflected XSS on the login page** through the `zrememberme` GET parameter.
- **Stored XSS through crafted HTML emails** in the Classic Web App, which execute script code when viewed; the release notes classify this vulnerability as critical.
- **Additional XSS vulnerabilities in the Classic Web Client:** crafted organizer addresses in the calendar (when proposing a new meeting time), attendee addresses of calendar resources, sender display names, the Attach Mail picker, the HTML print view of conversations (subject) and shared folders (metadata), document previews (creator metadata from imported archives), contact images in shared address books, and XML attachments.

Fixes in bundled components:

- **zimbra-php** has been updated to 8.3.37; the release notes mention “multiple security vulnerabilities,” but no CVE IDs.
- **OpenJDK 17.0.21.1** fixes CVE-2026-114938 (Java4Shell). Oracle rates the vulnerability as CNA with CVSS 3.1 8.1 (heap-based buffer overflow, CWE-122, high attack complexity, no authentication over the network). The CISA ADP assessment in the CVE entry states “Exploitation: none.” The article [Java4Shell (CVE-2026-114938)](/blog/java4shell-cve-2026-114938) describes the background and conditions.
- **OpenJDK truststore:** Zimbra removed affected CA certificates from the truststore to fix CVE-2026-91403. Oracle rates this vulnerability in the JSSE component at CVSS 3.1 9.1 (no authentication over the network, impact on confidentiality and integrity); CISA ADP assigns it CWE-327 and notes “Exploitation: none.” The release notes do not specify which CA certificates were removed.

Neither CVE entry contains an entry in the CISA KEV catalog (as of December 17, 2026).

## Modern UI 5.0.0 and Content Security Policy

The Modern Web App moves from 4.x to Modern UI 5.0.0, which is based on Node.js 24 LTS and npm 11 and supports CSP natively. The policy is managed through the `zimbraReverseProxyModernCSPPolicy` attribute, and the mode through `zimbraReverseProxyModernCSP`. When using the CloudSuite Zimlets (Google Drive, Dropbox, Slack), their origins must be added to the policy.

Custom Modern Zimlets built for 10.1.22 or earlier must be rebuilt with Node.js 24, npm 11, and `@zimbra/zimlet-cli` 20.0.0 before installing the Modern UI packages, and adapted to the stricter CSP. According to the installation guide, Zimlets for the Classic Web App are not affected.

According to the installation guide, CSP is enabled by default in multi-server environments. Before the update, set CSP on the first LDAP server to `off`, check the value, and restart the proxy on every proxy server (as user `zimbra`):

```bash
zmprov -l mcf zimbraReverseProxyModernCSP off
zmprov -l gcf zimbraReverseProxyModernCSP
zmproxyctl restart
```

<details class="options-details">
<summary>Options explained</summary>

| Option | Effect |
|---|---|
| `-l` | `zmprov` writes to or reads directly from LDAP rather than through SOAP |
| `mcf` | modifyConfig: sets a global configuration attribute |
| `gcf` | getConfig: displays the current value of a global attribute |
| `off`, `report-only`, `enforce` | CSP disabled, report-only, or enforced |

</details>

Only after all servers have been updated and all Zimlets migrated should you set the value to `report-only` and check the browser console for CSP violations; if there are no violations, follow with `enforce`. After every change, `zmproxyctl restart` is required on every proxy server. CSP settings at the domain level can override the global setting.

## Additional new features

- **Authentication:** MFA for Exchange ActiveSync on domains with Okta authentication (password plus TOTP), IdP-based MFA for EAS (`custom:idp-ropc`), a Trusted Devices toggle in the Admin Console, and native OAuth2 for the Zimbra Native App. EAS MFA additionally requires the `zimbra-extension-thirdparty-mfa` package on all mailbox servers. Installation does not enable the feature. A domain may only be set to `custom:idp-ropc` once all mailbox servers are running 10.1.23 and the extension is installed. The release notes warn that deviating from the order in the Admin Guide can result in repeated login failures, rejection-cache lockouts, or locked Okta accounts.
- **Modern Web App:** 27 additional African languages, a calendar scaling setting, Lucide icons, search by sender and subject, new keyboard shortcuts, autocomplete through the `zimbra-zimlet-autocomplete` Zimlet, and dictionary-based spell checking that can be enforced before sending through `zimbraPrefSpellCheckBeforeSend`.

## Bug fixes

Of the fixed bugs, the following are particularly relevant for operations:

- ZBUG-5493: NullPointerException during MIME parsing, which caused LMTP delivery failures.
- ZBUG-5676: `zmrabbitmqctl` could prevent restarts.
- ZBUG-5664: Long passwords containing `]]` were incorrectly rejected.
- ZBUG-5079: OutOfMemoryError during REST export; ZBUG-4969: imports failed in maintenance mode.
- ZBUG-5723 and ZBUG-5655: “Send as Attachment” in ZCO 1952 and corrupted signature formatting in Outlook (ZCO, new build 1953).
- ZBUG-5267, ZBUG-4722, ZBUG-2512: EWS errors with other mailboxes in the sender field, during synchronization with Apple Mail, and with multiple EWS accounts.
- ZBUG-5440: Attachments in Boxer through ActiveSync did not finish loading.
- ZBUG-5487: Search in the Modern Web App was limited to 100 results.

## Installing the patch

For multi-server environments, the 10.1.23 installation guide specifies the order LDAP, LDS, MTA, Proxy, and finally Mailbox. Patches are cumulative, there is no automatic rollback, and it is not possible to return to the previous release after the update. Create a full backup beforehand and back up third-party configurations such as SAML, as the patch overwrites them.

On mailbox servers, the guide distinguishes two cases. Without custom Modern Zimlets, a system update (`yum update` or `apt upgrade`) can be performed, which also updates the Modern UI packages. With custom Modern Zimlets, packages are installed individually and the Modern UI packages only after adapting the Zimlets; under RHEL, the steps according to the guide are as follows (as `root`, restart as `zimbra`):

```bash
yum clean metadata
yum check-update
yum install zimbra-patch
yum install zimbra-modern-ui zimbra-modern-zimlets zimbra-zimlet-document-editor
su - zimbra
zmmailboxdctl restart
```

On Ubuntu, `apt-get update` replaces the two `yum` commands for updating metadata, and packages are installed with `apt-get install`. For the other roles, the guide lists the packages `zimbra-ldap-patch`, `zimbra-lds-patch`, `zimbra-mta-patch`, and `zimbra-proxy-patch` with the respective restarts. Starting with patch 10.1.24, planned for February 2027 according to the release notes, `zimbra-patch` will again install the Modern UI packages as well.

## Known issues

- **Expired GPG key on Ubuntu (open):** The installation guide for 10.1.23 continues to note that the GPG key for Zimbra packages on Ubuntu has expired and that a new key must be obtained before the update; the guide includes the command for doing so.
- **NGINX version in vulnerability scanners (unchanged):** The `zimbra-nginx` package in 10.1.23 is at build 1.24.0-1zimbra8.8b10, while the NGINX version in the package name remains 1.24.0. Scanners that evaluate only the version number may therefore continue to report the NGINX vulnerabilities fixed in 10.1.22. The release notes do not state what changed compared with build 8.8b9.
- The release notes for 10.1.23 do not list their own known issues.

## Support status of other branches

The Zimbra Releases page lists the end of General Support for 10.0 as June 30, 2025, and the end of Technical Guidance for 9.0 as June 30, 2025. The page does not give an end date for the 10.1 branch (as of December 17, 2026).

## Recommended approach

Update all Zimbra 10.1 servers to 10.1.23. First check whether custom Modern Zimlets are in use and, if necessary, rebuild them with Node.js 24, npm 11, and `@zimbra/zimlet-cli` 20.0.0. Create a full backup, back up SAML and other third-party configurations, set CSP to `off`, and apply the patch in the order LDAP, LDS, MTA, Proxy, Mailbox. Install the Modern UI packages only after adapting the Zimlets, then enable CSP using `report-only` and `enforce`. Enable EAS MFA only after all mailbox servers have been updated and the extension is installed. The Releases page does not list a patch with these fixes for 10.0 or 9.0; both branches have reached end of support.

## Sources

1.  [Zimbra Wiki: Zimbra Releases/10.1.23](https://wiki.zimbra.com/wiki/Zimbra_Releases/10.1.23): Release notes with date, new features, security fixes, bug fixes, and package list.

2.  [Zimbra Wiki: Patch Installation 10.1.23](https://wiki.zimbra.com/wiki/Zimbra_Releases/10.1.23/patch_installation): Installation steps, order, CSP commands, Modern UI packages, GPG key, and EAS MFA extension.

3.  [Zimbra Wiki: Zimbra Releases](https://wiki.zimbra.com/wiki/Zimbra_Releases): Version overview with current patch status and end of support for 10.0 and 9.0.

4.  [Zimbra Wiki: Zimbra Security Advisories](https://wiki.zimbra.com/wiki/Zimbra_Security_Advisories): Overview of security fixes; entries for 10.1.23 were still missing on December 17, 2026.

5.  [CVE.org: CVE-2026-114938](https://www.cve.org/CVERecord?id=CVE-2026-114938): Java4Shell, heap-based buffer overflow in OpenJDK, CVSS 3.1 8.1 (Oracle).

6.  [CVE.org: CVE-2026-91403](https://www.cve.org/CVERecord?id=CVE-2026-91403): Vulnerability in the JSSE component of Java SE, CVSS 3.1 9.1 (Oracle).

7.  [Zimbra Collaboration 10.1.22: Fixes for Five NGINX Vulnerabilities in the Proxy](/blog/zimbra-releases-10-1-22): Previous release article with the NGINX fixes and open issues.

8.  [Java4Shell (CVE-2026-114938)](/blog/java4shell-cve-2026-114938): Background on the OpenJDK vulnerability, affected configurations, and workaround.
