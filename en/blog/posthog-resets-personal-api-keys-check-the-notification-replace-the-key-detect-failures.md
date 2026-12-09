---
title: "PostHog resets Personal API Keys: email header verified, notification is genuine"
navTitle: "PostHog Key Reset"
description: "PostHog is notifying customers by email about a security incident and resetting Personal API Keys as a precaution. There has been no public statement from the vendor so far. An examination of the email header shows that SPF, DKIM, and DMARC pass for posthog.com; the notification is genuine. The article includes the wording, header analysis, publicly traceable changes in the PostHog repository, and the necessary steps."
date: "2026-12-09"
kategorie: "Security vulnerabilities"
timeToRead: "8 min read"
themen:
  - sicherheitsluecken
produkte:
  - "sicherheitsluecken"
  - "mail-header-analyzer"
protokolle:
  - "mail-auth"
  - "haertung"
  - "apis"
hauptthema: "sicherheitsluecken"
slug: "posthog-resets-personal-api-keys-check-the-notification-replace-the-key-detect-failures"
translationId: article-23be33056892c527
translationOf: posthog-api-key-reset
translationSourceHash: d2a0cfe4c08a7c7dfeee7ea42087beb7b3df8c9feab1f26629edc07d0fe1a074
translationModel: gpt-5.6-terra
translatedAt: 2026-12-09T10:34:12.626Z
translationReview: automatic
url: https://rafaelpfister.ch/en/blog/posthog-resets-personal-api-keys-check-the-notification-replace-the-key-detect-failures
---

# PostHog resets Personal API Keys: email header verified, notification is genuine

Since December 8, 2026, PostHog has been sending security notices to customers and resetting Personal API Keys as a precaution. I received one such notification and checked its header: the email demonstrably originates from PostHog's sending infrastructure. As of December 9, 2026, I have not found a public statement from the vendor about the incident. The information about the incident therefore comes from the customer notification and is identified as such.

## The key points at a glance

| Feature | Details |
|---|---|
| Source | Customer notification from PostHog by email dated December 8, 2026, internal reference INC-1107; no public advisory (as of December 9, 2026) |
| Authenticity | SPF, DKIM, and DMARC pass for `posthog.com`; sent via Amazon SES, with a reply address at PostHog's Security team |
| Incident according to PostHog | On November 16, 2026, an attacker was able to read small portions of PostHog server memory through a flaw in an open-source library |
| Potentially affected | Personal API Keys and other data from requests processed at that time; login sessions that have since expired |
| Fixed according to PostHog | on all affected services by December 6, 2026, 21:29 UTC |
| Indications of exfiltration | according to PostHog, none, neither for keys nor for events, session recordings, or other product data |
| Consequence for customers | reset Personal API Keys are invalid; integrations using them will fail until a new key is stored |
| Not affected | the Project API Key (`phc_…`); it is public and intended only for sending events |

## The notification in full

![Security notice from PostHog by email titled “We're resetting your API key”: On November 16, an attacker allegedly read small portions of server memory through a flaw in a third-party library; the Personal API Key will be reset as a precaution, and the flaw was fixed by December 6 at 21:29 UTC](../images/posthog-key-reset-mail.png)

## What PostHog says

According to the notification, PostHog uses an open-source library to establish connections to customer databases. A flaw in this library allowed a database controlled by the attacker to read small portions of PostHog server memory. That memory could have contained Personal API Keys and other data from requests being processed simultaneously. PostHog says it blocked the attacker's accounts and is resetting all keys used during the period in question. A separate email is expected for each reset key.

PostHog recommends three steps: replace reset keys, change passwords and keys for connected data sources as a precaution, and check the organization in the Activity Log for unknown changes.

The notification does not name the library, a CVE number, or the number of affected customers. The incident is not yet listed on the Security Advisories page in the PostHog documentation.

## Is the email genuine? Email header verification

An email saying “security incident, please renew API Keys” is also a common phishing template. As long as the vendor does not publicly confirm the incident, authenticity can only be verified from the header and in the application itself. The relevant lines from the notification header, with the recipient and sender removed:

```text
Authentication-Results: mx.microsoft.com 1; spf=pass (sender IP is
 54.240.14.43) smtp.mailfrom=feedback.posthog.com; dkim=pass (signature was
 verified) header.d=posthog.com;dkim=pass (signature was verified)
 header.d=amazonses.com;dmarc=pass action=none
 header.from=posthog.com;compauth=pass reason=100
Received: from a14-43.smtp-out.amazonses.com (54.240.14.43) by
 ...mail.protection.outlook.com with Microsoft SMTP Server
 (version=TLS1_3, cipher=TLS_AES_256_GCM_SHA384);
 Tue, 8 Dec 2026 21:12:43 +0000
DKIM-Signature: v=1; a=rsa-sha256; q=dns/txt; c=relaxed/simple;
	s=ko7criftaufkxyak4pe4mulhgiqmgb6e; d=posthog.com; t=1796764362;
	h=From:Reply-To:To:Subject:MIME-Version:Content-Type:Message-ID:Date;
From: ... <...@posthog.com>
Reply-To: security@posthog.com
Return-Path: ...@feedback.posthog.com
```

| Check | Finding | Assessment |
|---|---|---|
| DKIM | `dkim=pass` with `header.d=posthog.com`; the signature covers `From`, `Reply-To`, `Subject`, `Date`, and `Message-ID` | The message was signed with a key whose public part is published in the DNS of `posthog.com`. The domain matches the sender domain (alignment). |
| DKIM selector | `ko7criftaufkxyak4pe4mulhgiqmgb6e._domainkey.posthog.com` is a CNAME pointing to `…dkim.amazonses.com` | Amazon SES Easy DKIM: only someone who manages the DNS zone for `posthog.com` can set this record. |
| SPF | `spf=pass` for `feedback.posthog.com`; the SPF record is `v=spf1 include:amazonses.com -all` | The envelope sender is a subdomain of `posthog.com`, which is sufficient for alignment in `aspf=r` mode. |
| DMARC | `dmarc=pass`; the policy for `posthog.com` is `p=quarantine; sp=reject` | A forged message with sender `posthog.com` would not have passed the DMARC check and would have been moved to quarantine. |
| Submitting server | `54.240.14.43`, PTR `a14-43.smtp-out.amazonses.com`, and the name resolves back to the same IP address | Sent through Amazon SES, region `us-east-1` (from `Message-ID` and `Feedback-ID`). |
| Timestamp | DKIM `t=1796764362` corresponds to December 8, 2026, 21:12:42 UTC, identical to the `Date` header; delivery occurred one second later | no anomaly |
| Reply address | `Reply-To: security@posthog.com` | Replies go to PostHog, not to an external domain. |
| Links | all links point to `app.posthog.com` and `posthog.com` | no reference to an external domain |
| Exchange Online | `compauth=pass reason=100`, `SCL:1`, `SFV:NSPM` | classified by Microsoft as authenticated and not spam |

The result: the email was sent through PostHog's sending infrastructure and signed with the DKIM key for the `posthog.com` domain. It is not phishing. Header verification proves where the message came from, but not the described sequence of events; for that, PostHog remains the only source.

### Reproducing the verification yourself

Copy the notification's complete header (in Outlook, via File, Properties, Internet headers) and analyze it, for example with the [Mail Header Analyzer](/tools/header-analyzer) on this website, which processes the header exclusively in the browser. The DNS records can also be queried independently:

```powershell
Resolve-DnsName -Type TXT _dmarc.posthog.com
```

```powershell
Resolve-DnsName -Type TXT feedback.posthog.com
```

```powershell
$selector = "ko7criftaufkxyak4pe4mulhgiqmgb6e"
Resolve-DnsName -Type CNAME "$selector._domainkey.posthog.com"
```

Regardless of the result: do not use links from the email. Open PostHog using your bookmark (`eu.posthog.com` or `us.posthog.com`) and check the status of your keys there.

## What can be publicly verified

Several changes to Data Warehouse sources are visible in the public repository `PostHog/posthog` around the stated fix time. They fit the notification in timing and substance. PostHog itself does not establish a connection; the attribution is my assessment.

| Time (UTC) | Change |
|---|---|
| December 3, 2026 | FreeTDS publishes two advisories concerning memory errors when processing server responses, fixed in version 1.5.22 (GHSA-p7hq-f8v8-57jp, GHSA-ggxg-8qfh-jq86) |
| December 6, 2026, 18:26 | PR #148798: Flag that can pause all syncs of a source type |
| December 7, 2026, 10:08 | PR #148862: The MSSQL source now uses `python-tds` instead of `pymssql` and FreeTDS |
| December 7, 2026, 15:31 | PR #149029: stricter handling of MSSQL connections |
| December 8, 2026, 22:56 | PR #149766: A source's secret must now be entered again if its URL or port changes |

FreeTDS is the C library through which `pymssql` communicates with Microsoft SQL Server. Advisory GHSA-p7hq-f8v8-57jp describes an out-of-bounds read that a crafted server can trigger. This matches the pattern PostHog describes. Whether this is the exact flaw has not been confirmed.

## Which keys are affected

PostHog has two types of keys that are often confused.

| Key | Prefix | Purpose | Affected by the reset |
|---|---|---|---|
| Project API Key | `phc_` | Send events; appears in the website or app snippet and is publicly visible | no |
| Personal API Key | `phx_` | Read and write access to the API on behalf of a user, limited by scopes | yes, if it was used during the period in question |

The potential impact of an exfiltrated Personal API Key depends on its scopes. A key with a single read scope permits only those queries. A key with full access permits everything the user can do, including changes to projects, members, and Feature Flags.

## Measures

1. **Check keys in PostHog:** Under Settings, Personal API keys, you can see which keys exist and when they were last used. Delete keys you can no longer identify.
2. **Inventory usage locations:** Find every location where a Personal API Key is stored: CI secrets, secret stores on cloud platforms, `.env` files, scripts on servers, BI tools, and third-party integrations.
3. **Create a new key with the minimum scope:** Limit the new key to the scopes and projects that the respective integration actually needs. PostHog displays the value only once. Store it directly in the secret store, not in code.
4. **Test the integration:** The API rejects a reset key with status 401. After replacing it, verify that each integration receives data again.
5. **Check the Activity Log:** Review the time since November 16, 2026 for changes you cannot identify: new members, new Personal API Keys, changed destinations, or exports.
6. **Change credentials for connected data sources:** If you have connected external data sources in the Data Warehouse, change their passwords and keys. These credentials are stored by PostHog and are among the data processed in requests.

## Detecting silent failures

A reset key is not always immediately noticeable. Integrations that produce a notification only for a particular result will no longer produce one with an invalid key, and this cannot be distinguished from a period without findings. Therefore, for every scheduled job that uses the PostHog API, check whether an authentication error (status 401 or 403) triggers its own notification. A vendor can revoke a key at any time, whether because of an incident, a detected leak, or an expiration date.

## Data protection assessment (Switzerland)

In this scenario, PostHog is a processor. Under Article 24(3) of the Data Protection Act (DPA), the processor must notify the controller of a data security breach as soon as possible. With the notification, PostHog is fulfilling this obligation.

The controller must assess independently whether notification to the FDPIC is necessary. Article 24(1) DPA requires it if the breach is likely to result in a high risk to the personality or fundamental rights of the affected persons. The relevant factors are the data accessible with the key and whether there are indications of access. Document the assessment in writing, including the date and reasoning. For controllers additionally subject to the GDPR, Article 33 GDPR applies, with a 72-hour deadline and a lower notification threshold.

## Sources

1.  [PostHog Handbook: Security advisories](https://posthog.com/handbook/company/security-advisories): List of published advisories; the incident is not listed there as of December 9, 2026.

2.  [PostHog Docs: API overview](https://posthog.com/docs/api): Personal API Keys, scopes, and authentication.

3.  [PostHog Docs: Revoke a leaked personal API key](https://posthog.com/docs/api/revoke-leaked-key): Process through which PostHog revokes detected keys and informs the owner.

4.  [FreeTDS: GHSA-p7hq-f8v8-57jp](https://github.com/FreeTDS/freetds/security/advisories/GHSA-p7hq-f8v8-57jp): Out-of-bounds read and write when processing Compute Results, fixed in 1.5.22.

5.  [FreeTDS: GHSA-ggxg-8qfh-jq86](https://github.com/FreeTDS/freetds/security/advisories/GHSA-ggxg-8qfh-jq86): Stack write for NUMERIC values with precision 75 to 77, fixed in 1.5.22.

6.  [PostHog PR #148798](https://github.com/PostHog/posthog/pull/148798): Flag for pausing all syncs of a source type.

7.  [PostHog PR #148862](https://github.com/PostHog/posthog/pull/148862): Migration of the MSSQL source from pymssql and FreeTDS to python-tds.

8.  [PostHog PR #149029](https://github.com/PostHog/posthog/pull/149029): Stricter handling of MSSQL connections.

9.  [PostHog PR #149766](https://github.com/PostHog/posthog/pull/149766): Re-entering a secret when a source's URL or port changes.

10.  [Fedlex: Data Protection Act (DPA), Art. 24](https://www.fedlex.admin.ch/eli/cc/2022/491/de#art_24): Notification of data security breaches.
