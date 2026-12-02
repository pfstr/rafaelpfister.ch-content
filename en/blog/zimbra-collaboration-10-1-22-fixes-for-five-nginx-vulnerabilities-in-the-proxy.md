---
title: "Zimbra Collaboration 10.1.22: Fixes for five NGINX vulnerabilities in the proxy"
navTitle: "Zimbra Collaboration 10.1.22"
description: "Zimbra Collaboration 10.1.22, released on December 2, 2026, fixes five vulnerabilities in the bundled NGINX component of the Zimbra proxy, including three rated CVSS 4.0 9.2. Only the proxy package is updated; operators with the proxy role should install it promptly."
date: "2026-12-02"
kategorie: "Zimbra"
timeToRead: "5 min read"
themen:
  - zimbra
produkte:
  - "zimbra"
protokolle:
  - "releases"
  - "tls"
slug: "zimbra-collaboration-10-1-22-fixes-for-five-nginx-vulnerabilities-in-the-proxy"
translationId: article-482f34aa133a431f
translationOf: zimbra-releases-10-1-22
url: https://rafaelpfister.ch/en/blog/zimbra-collaboration-10-1-22-fixes-for-five-nginx-vulnerabilities-in-the-proxy
translationSourceHash: 0d9025142eadd568636c8807d78b1ba5d5df9b948d30e5fe1a1e165cd91a01c2
translationModel: gpt-5.6-terra
translatedAt: 2026-12-02T09:25:59.028Z
translationReview: required
---

# Zimbra Collaboration 10.1.22: Fixes for five NGINX vulnerabilities in the proxy

On December 2, 2026, Zimbra released patch release 10.1.22 of Zimbra Collaboration (Daffodil). It is a security-only release: Zimbra backported the applicable upstream fixes for five NGINX vulnerabilities, which the vendor groups together as “NGINX2Root vulnerabilities,” into the bundled NGINX component of the Zimbra proxy. F5, acting as CNA, rates three of the vulnerabilities CVSS 4.0 9.2, one 8.7, and one 8.3. The release notes list no new features, additional bug fixes, or known issues. The release is intended for all operators of Zimbra 10.1 whose servers have the proxy role installed. Zimbra was most recently in the spotlight here due to the exploited SNMP vulnerability; see [CVE-2026-73570: Zimbra Command Injection via SNMP](/blog/zimbra-snmp-cve-2026-73570).

## Versions at a glance

| Version | Date | Type | Key points |
|---|---|---|---|
| 10.1.22 | 12/02/2026 | Patch release | NGINX fixes in the proxy: CVE-2026-123007, CVE-2026-123633, CVE-2026-113425, CVE-2026-118899, CVE-2026-97629 |

## Security fixes in 10.1.22

The release notes list the five CVE IDs but leave the CVSS score column blank. The following details come from the CVE records published by F5 as CNA for NGINX. The affected versions listed there refer to NGINX Open Source and NGINX Plus, not Zimbra.

- **CVE-2026-123007, CVSS 4.0 9.2 (CVSS 3.1 8.1):** Integer underflow and out-of-bounds write (CWE-191, CWE-787) in the `ngx_http_v2_module` module. In configurations with HTTP/2, the flow-control window can exceed the permitted value. This results in a heap buffer overflow, usually crashing the worker process; code execution is possible if ASLR is disabled or bypassed. Published November 18, 2026.
- **CVE-2026-123633, CVSS 4.0 9.2 (CVSS 3.1 8.1):** Use-after-free (CWE-416) in the `ngx_http_v2_module` module. Configurations that use HTTP/2 toward clients and forward to a backend are affected. A crafted request can trigger the error in a worker that runs out of `worker_connections`. The consequences are denial of service and, if ASLR is disabled or bypassed, potentially code execution. Published November 18, 2026.
- **CVE-2026-113425, CVSS 4.0 9.2 (CVSS 3.1 8.1):** Use-after-free (CWE-416) in the `ngx_mail_proxy_module` module. A remote unauthenticated attacker can crash a worker or corrupt its memory; code execution is possible if ASLR is disabled or bypassed. As a workaround, the CVE record recommends restricting listeners to trusted networks. Published November 18, 2026.
- **CVE-2026-118899, CVSS 4.0 8.7 (CVSS 3.1 7.5):** Infinite loop (CWE-835) in the `ngx_http_core_module` module. If the `ssl` parameter is set on a `listen` directive in the `http` block and TLSv1.3 is enabled, a crafted TLS connection can trigger an infinite loop in the worker while reading the request body. The worker subsequently stops accepting connections. This is an unauthenticated denial of service. Published November 18, 2026.
- **CVE-2026-97629, CVSS 4.0 8.3 (CVSS 3.1 6.5):** Use of an uninitialized resource (CWE-908) in the `ngx_http_ssl_module` module. If `ssl_session_cache shared:name:size` is used without its own `ssl_session_ticket_key` file, an unauthenticated attacker can forge client SSL sessions and may thereby bypass client certificate validation. According to the CVE record, systems with `ssl_session_tickets off` are not affected. Published October 14, 2026.

The CISA ADP assessment in all five CVE records is “Exploitation: none”; none of the records notes that the vulnerabilities are listed in the CISA KEV Catalog (as of December 2, 2026). However, the CVE records for CVE-2026-123007 and CVE-2026-123633 reference published research on remote code execution, including work by Wiz, Rapid7, and Xint.io. The release notes do not specify which of the listed configuration conditions (HTTP/2, mail proxy, TLSv1.3, session cache) apply to a Zimbra proxy in its default configuration.

## Changed packages

According to the release notes, 10.1.22 contains packages exclusively for the proxy:

| Package | Version |
|---|---|
| `zimbra-proxy-patch` | 10.1.22.1795848496-1 |
| `zimbra-proxy-components` | 1.0.17-1zimbra8.8b1 |
| `zimbra-nginx` | 1.24.0-1zimbra8.8b9 |

The NGINX version in the package name remains 1.24.0; the fixes were backported, and the change is visible only in the build identifier. Vulnerability scanners that evaluate the NGINX version number alone may therefore continue reporting the vulnerabilities even after the update. In that case, check the installed package version of `zimbra-nginx`.

## Installing the patch

The release notes refer to the patch installation guide for 10.1. For multi-server systems, it specifies the order LDAP, LDS, MTA, proxy, and finally mailbox. Patches are cumulative, there is no automatic rollback, and it is not possible to return to the previous release after the update. The vendor therefore recommends a full backup before every patch, as well as backing up third-party configurations such as SAML, since the patch overwrites them.

On the proxy server under RHEL, the steps according to the guide are as `root`:

```bash
yum clean metadata
yum check-update
yum install zimbra-proxy-patch
su - zimbra
zmproxyctl restart
zmmemcachedctl restart
```

On Ubuntu, `apt-get update` replaces the two `yum` commands used to update metadata, and the package is installed with `apt-get install zimbra-proxy-patch`; restarting the proxy and Memcached is identical. If SNMP is installed on the proxy server, the guide additionally lists the package `zimbra-snmp-components`. For Ubuntu, the guide notes that the GPG key for Zimbra packages has expired and that a new key must be obtained before the update; the guide includes the command for doing so.

## Support status of other branches

The Zimbra Releases page notes the end of General Support for 10.0 on June 30, 2025 (last patch 10.0.18), and the end of Technical Guidance for 9.0 on June 30, 2025 (last patch 46). The page does not state an end date for the 10.1 branch (as of December 2, 2026). No patch containing the NGINX fixes is listed on the page for the older branches.

## Recommended approach

The target version is 10.1.22. Since the release changes only the proxy packages, the update affects servers with the proxy role; for installations not yet on 10.1.21, the cumulative patch also includes the fixes from the interim versions, which must then be installed on all roles in the specified order. Create a full backup beforehand, back up SAML and other third-party configurations, and restart the proxy and Memcached after installation. Until the update is installed, the CVE records list the following workarounds: restrict mail proxy listeners to trusted networks (CVE-2026-113425), and for CVE-2026-97629 either set `ssl_session_tickets off` or load ticket keys from a file using `ssl_session_ticket_key`. The Sources do not describe whether or how these settings can be permanently configured in the Zimbra-generated proxy configuration. No patch with these fixes is listed for 10.0 and 9.0; according to the Releases page, both branches have reached end of support.

## Sources

1.  [Zimbra Wiki: Zimbra Releases/10.1.22](https://wiki.zimbra.com/wiki/Zimbra_Releases/10.1.22): Release notes with the date, the five CVE IDs, and the package list.

2.  [Zimbra Wiki: Zimbra Releases](https://wiki.zimbra.com/wiki/Zimbra_Releases): Version overview with current patch status and end of support for 10.0 and 9.0.

3.  [Zimbra Wiki: Patch Installation 10.1](https://wiki.zimbra.com/wiki/Zimbra_Releases/10.1.0/patch_installation): Installation steps, order for multi-server deployments, and notes on backups and the GPG key.

4.  [Zimbra Wiki: Zimbra Security Advisories](https://wiki.zimbra.com/wiki/Zimbra_Security_Advisories): Overview of security fixes; entries for 10.1.22 were still missing on December 2, 2026.

5.  [CVE.org: CVE-2026-123007](https://www.cve.org/CVERecord?id=CVE-2026-123007): Integer underflow in ngx_http_v2_module, CVSS 4.0 9.2.

6.  [CVE.org: CVE-2026-123633](https://www.cve.org/CVERecord?id=CVE-2026-123633): Use-after-free in ngx_http_v2_module, CVSS 4.0 9.2.

7.  [CVE.org: CVE-2026-113425](https://www.cve.org/CVERecord?id=CVE-2026-113425): Use-after-free in ngx_mail_proxy_module, CVSS 4.0 9.2, workaround via trusted networks.

8.  [CVE.org: CVE-2026-118899](https://www.cve.org/CVERecord?id=CVE-2026-118899): Infinite loop with TLSv1.3 in ngx_http_core_module, CVSS 4.0 8.7.

9.  [CVE.org: CVE-2026-97629](https://www.cve.org/CVERecord?id=CVE-2026-97629): Forged SSL sessions in ngx_http_ssl_module, CVSS 4.0 8.3, with workarounds.

10.  [CVE-2026-73570: Zimbra Command Injection via SNMP](/blog/zimbra-snmp-cve-2026-73570): Previous Zimbra article on the exploited SNMP vulnerability, fixed in 10.1.20.
