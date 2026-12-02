---
title: "OpenSSL 3.5.10, 4.0.4, and 4.1.1: 16 Security Fixes Across Three Branches"
navTitle: "OpenSSL 4.1.1"
description: "OpenSSL 4.1.1, 4.0.4, and the LTS release 3.5.10 were released on December 1, 2026, fixing up to 16 CVEs, mainly in QUIC, ECH, AES-GCM-SIV, and certificate validation. Operators and package maintainers should update to the new version in their branch; 3.6 is no longer listed among the supported versions."
date: "2026-12-01"
kategorie: "Security"
timeToRead: "6 min read"
themen:
  - e-mail-verschluesselung
produkte:
  - "openssl"
protokolle:
  - "releases"
  - "tls"
slug: "openssl-3-5-10-4-0-4-and-4-1-1-16-security-fixes-across-three-branches"
translationId: article-4025ee079d05a9ce
translationOf: openssl-4-1-1
translationSourceHash: 9e8845a9e3a363827f8994c29681976ec7c38f819af69edb1ef1242bbba478aa
translationModel: gpt-5.6-terra
translatedAt: 2026-12-02T10:50:19.860Z
translationReview: required
url: https://rafaelpfister.ch/en/blog/openssl-3-5-10-4-0-4-and-4-1-1-16-security-fixes-across-three-branches
---

# OpenSSL 3.5.10, 4.0.4, and 4.1.1: 16 Security Fixes Across Three Branches

The OpenSSL project released versions 4.1.1, 4.0.4, and 3.5.10 on December 1, 2026. These are patch releases only: 4.1.1 and 4.0.4 each fix 16 CVEs, while 3.5.10 fixes 13. Three vulnerabilities in 4.1.1 and 4.0.4 affect Encrypted Client Hello (ECH) and ASN.1 encoding; the others affect QUIC, AES-GCM-SIV, AES-SIV, DANE, CMS, and CRL validation. The project rates the most severe fixed vulnerability as “Moderate” in 4.1.1 and 4.0.4, and as “Low” in 3.5.10. Version 4.1.1 additionally fixes two known DTLS 1.3 issues from 4.1.0. The releases are intended for anyone building OpenSSL themselves or distributing it with applications, as well as operators of systems and appliances whose vendor integrates OpenSSL; for mail gateways such as SEPPmail, the new versions will only arrive with a vendor firmware update (see, for example, [SEPPmail 15.0.7, 15.1.0 and 15.1.0.1](/blog/seppmail-releases-15-1-0-1), where OpenSSL 3.5.8 was introduced).

## Versions at a Glance

| Version | Date | Type | Key points |
|---|---|---|---|
| 3.5.10 | 12/01/2026 | Patch release (LTS) | 13 CVEs, highest severity “Low,” supported until April 8, 2030 |
| 4.0.4 | 12/01/2026 | Patch release | 16 CVEs including ECH and ASN.1, highest severity “Moderate,” supported until May 14, 2027 |
| 4.1.1 | 12/01/2026 | Patch release | Same as 4.0.4, plus two DTLS 1.3 fixes (known issues from 4.1.0), supported until November 23, 2027 |

## Security Fixes Announced in Advance

OpenSSL had already published twelve of the vulnerabilities in three advisories before the release (November 10, 17, and 24, 2026), announcing that releases containing the fixes would follow on December 1, 2026. Until then, the fixes were available only in the Git repository. All twelve are rated “Low” and affect branches 4.1, 4.0, and 3.5. According to the advisories, the affected code is outside the FIPS module boundary in every case; the FIPS modules are not affected.

**QUIC:**

- **CVE-2026-88822:** Automatic peer address detection uses uninitialized stack bytes. This can result in an invalid address, disrupted connections, and possible disclosure of stack data to network observers.
- **CVE-2026-95691:** A malicious server can trigger a use-after-free read in the QUIC client through retransmitted `CRYPTO` frames (denial of service or leakage of a few bytes of heap data).
- **CVE-2026-124709:** A QUIC server that rejects streams opened by its peer retains their state until the connection ends when the peer resets them. A client can thus cause the server's memory usage to grow without limit; the default configuration reaches this path. CISA rates the vulnerability in the CVE entry at CVSS 3.1 7.5, exploitation “none.”
- **CVE-2026-84785:** Many out-of-order stream fragments can exhaust a server's memory. Only applications that accept incoming streams are affected; the default policy rejects them. CISA rating in the CVE entry: CVSS 3.1 6.5, exploitation “none.”
- **CVE-2026-107494:** An unbounded queue for `RETIRE_CONNECTION_ID` frames allows a malicious peer to cause an out-of-memory condition.

**Cryptography and Certificates:**

- **CVE-2026-88823:** AES-GCM-SIV treats an AAD update of length zero as a reset of all previously supplied Additional Authenticated Data. This data is then no longer protected and can be forged.
- **CVE-2026-95692:** AES-GCM-SIV reads beyond the buffer for an IV that is too short and truncates an IV that is too long instead of rejecting it. This weakens the binding between the IV and tag.
- **CVE-2026-107496:** `CMS_encrypt()` enters an infinite loop when a manipulated EC certificate specifies group order 1. Starting with 4.0, only builds with `enable-ec_explicit_curves` are affected. The vulnerability also affects 3.0, 1.1.1, and 1.0.2; fixes for those versions (3.0.24, 1.1.1zk, 1.0.2zt) are available only to customers with Premium Support.
- **CVE-2026-121482:** Applications that verify CMS or PKCS#7 SignedData with CRL checking enabled can be driven to high CPU usage with a crafted message. For gateways that validate S/MIME signatures with CRL checking, this is the most relevant vulnerability in the package.
- **CVE-2026-107493:** Use-after-free in `PEM_X509_INFO_read_bio_ex()` when an application passes an existing stack and continues using it after a failed read operation. OpenSSL’s own callers are not affected.

**TLS and DANE:**

- **CVE-2026-35190:** Servers that set `SSL_CTX_set_cert_flags()` with `SSL_CERT_FLAG_SUITEB_128_LOS` and leave TLS 1.3 enabled read beyond a static array during key-share processing. No data is sent to the client; the process may crash in hardened builds. Default configurations do not reach the code.
- **CVE-2026-84786:** TLS clients that combine DANE with traditional PKI can crash due to a NULL dereference. According to the advisory, DANE clients for SMTP are not affected.

## Vulnerabilities Published with the Release

The release notes on GitHub list four CVEs for which, as of December 1, 2026, there is no entry on OpenSSL’s advisory page or published CVE entry. A rating for each CVE is therefore not yet available; only the highest rating for each release is known.

- **CVE-2026-120665:** Bypass of server-name verification in ECH following a `HelloRetryRequest` (4.1.1, 4.0.4).
- **CVE-2026-123780:** Unbounded growth of the ECH transcript buffer through repeated `ClientHello` messages (4.1.1, 4.0.4).
- **CVE-2026-120667:** Heap buffer overflow when re-encoding cached ASN.1 elements above `INT_MAX` (4.1.1, 4.0.4).
- **CVE-2026-120666:** AES-SIV ignores Additional Authenticated Data supplied after the plaintext (4.1.1, 4.0.4, 3.5.10).

Since 3.5.10 also includes CVE-2026-120666 and reaches no higher than “Low,” the “Moderate” rating in 4.1.1 and 4.0.4 originates from one of the three vulnerabilities affecting only the 4.x branches. The available Sources do not yet indicate which one it is (as of December 1, 2026).

## DTLS Fixes in 4.1.1

Version 4.1.1 corrects two DTLS 1.3 errors that were listed as known issues for 4.1.0: handling of incoming `KeyUpdate` messages while the implementation’s own messages such as `KeyUpdate`, `NewSessionTicket`, or `CertificateRequest` are still pending (issue #32878), and the case where a `ACK` arrives for the first sent flight before the peer’s first flight (issue #33242). Versions 4.0.4 and 3.5.10 do not include these changes.

## Branch Support Status

According to OpenSSL’s Release Strategy (as of December 1, 2026), three branches are supported: 3.5 as LTS until April 8, 2030, 4.0 until May 14, 2027, and 4.1 until November 23, 2027. Versions 3.0, 1.1.1, and 1.0.2 receive security fixes only through paid Extended Support. Version 3.6 is listed neither on the Release Strategy page nor in the download table as a supported version, and the November 2026 advisories state that 3.6 was not analyzed. The last version in this branch was 3.6.5, released on September 29, 2026. The Sources reviewed do not state an explicit end-of-life date for 3.6.

## Known Issues

The two DTLS 1.3 known issues from 4.1.0 (#32878 and #33242) are fixed in 4.1.1. The release notes for the three versions do not list any open known issues (as of December 1, 2026).

## Recommended Course of Action

Update within your branch: 3.5.x to 3.5.10, 4.0.x to 4.0.4, and 4.1.0 to 4.1.1. For systems operated long-term, 3.5 is the obvious choice as the only LTS branch. You should move systems running OpenSSL 3.6 to a supported branch because 3.6 does not receive any of these fixes. Prioritize services that offer QUIC as a server, use ECH, or verify CMS and S/MIME signatures with CRL checking. For appliances and distribution packages, the fix arrives through the update from the respective vendor or distribution; check which OpenSSL version the next firmware or package includes.

## Sources

1.  [GitHub: OpenSSL 4.1.1](https://github.com/openssl/openssl/releases/tag/openssl-4.1.1): Release notes with 16 CVEs, a highest severity of “Moderate,” and the DTLS 1.3 fixes.

2.  [GitHub: OpenSSL Releases](https://github.com/openssl/openssl/releases): Release notes and release date for 4.0.4 and 3.5.10.

3.  [OpenSSL: Vulnerabilities](https://openssl-library.org/news/vulnerabilities/): Advisories from November 10, 17, and 24, 2026, covering impact, affected versions, and FIPS status.

4.  [OpenSSL Security Advisory of November 10, 2026](https://openssl-library.org/news/secadv/20261110.txt): Five vulnerabilities, announcement of releases for December 1, 2026, and branches not analyzed.

5.  [CVE.org: CVE-2026-124709](https://www.cve.org/CVERecord?id=CVE-2026-124709): QUIC memory growth for rejected streams, CISA-ADP CVSS 3.1 7.5.

6.  [CVE.org: CVE-2026-84785](https://www.cve.org/CVERecord?id=CVE-2026-84785): QUIC fragment reassembly, CISA-ADP CVSS 3.1 6.5.

7.  [OpenSSL: Release Strategy](https://openssl-library.org/policies/releasestrat/): Support periods for 3.5 (LTS), 4.0, and 4.1.

8.  [OpenSSL: Downloads](https://openssl-library.org/source/): Supported branches and the note that versions not listed no longer receive support.

9.  [SEPPmail 15.0.7, 15.1.0 and 15.1.0.1](/blog/seppmail-releases-15-1-0-1): Example of an appliance that ships OpenSSL 3.5 with its firmware update.

10.  [Testing SMTP on Linux](/blog/smtp-verbindung-testen-linux): TLS tests against mail servers using OpenSSL tools.
