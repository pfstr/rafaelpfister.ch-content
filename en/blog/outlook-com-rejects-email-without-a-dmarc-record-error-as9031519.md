---
title: "Outlook.com rejected mail without a DMARC record: Error AS9031519"
navTitle: "Outlook.com: AS9031519"
description: "From November 5 to 9, 2026, Outlook.com, Hotmail, and Live rejected messages from domains without a DMARC record with 550 5.7.1 and the addition AS9031519, including at low sending volumes. Microsoft rolled back the faulty spam rule. What operators measured, how to check your own domain, and what the mail security index shows for Swiss municipalities."
date: "2026-11-10"
kategorie: "SMTP and Mail Flow"
timeToRead: "8 min read"
themen:
  - smtp-mailflow
  - microsoft-365-exchange
hauptthema: "smtp-mailflow"
produkte:
  - "exchange-online"
protokolle:
  - "mail-auth"
  - "dns"
  - "smtp"
  - "troubleshooting"
related:
  - dns-records-e-mail-stolpersteine
  - microsoft-365-compauth-reason-codes
slug: "outlook-com-rejects-email-without-a-dmarc-record-error-as9031519"
translationId: "article-84656f0bf3da2006"
translationOf: outlook-com-dmarc-ablehnung-as9031519
translationSourceHash: 7eb25d0198524295a5139024e4b3a8f0c4d749e29bd94b14d1e8f03abb6ebf1e
translationModel: gpt-5.6-terra
translatedAt: 2026-12-20T01:41:35.097Z
translationReview: required
aktualisiert: 2026-12-20
url: https://rafaelpfister.ch/en/blog/outlook-com-rejects-email-without-a-dmarc-record-error-as9031519
---

# Outlook.com rejected mail without a DMARC record: Error AS9031519

From November 5 to 9, 2026, Outlook.com, Hotmail, Live, and MSN rejected some messages from domains without a DMARC record with the following error:

```text
550 5.7.1 Message rejected: Message lacks SPF/DKIM/DMARC Auth Records
(AS9031519)
```

Microsoft rolled back the change to its spam rules and confirmed that mail flow had been restored.

## What Microsoft documents

Outlook.com's postmaster policies still contain only the rule from May 5, 2025: Domains that send more than 5,000 messages per day to Outlook.com accounts must pass SPF and DKIM and publish a DMARC record with at least `p=none`, aligned through SPF or DKIM. Messages that do not meet these requirements are initially placed in the Junk Email folder and may later be rejected with the following error:

```text
550; 5.7.515 Access denied, sending domain [SendingDomain] does not meet
the required authentication level.
```

For all other senders, the same page merely makes a recommendation. The addition `AS9031519` and the error text `Message lacks SPF/DKIM/DMARC Auth Records` appear neither in the postmaster policies nor in the support article about 5.7.515.

In Microsoft Q&A, a moderator labeled “Microsoft External Staff” confirmed after the incident had ended that a change to spam rules had incorrectly classified legitimate messages as SPF violations. Microsoft rolled back the change, and the status was “Service Restored.” The public postmaster policy still does not state a general DMARC requirement for senders with low sending volumes.

## What operators measured

The most reliable data comes from mail providers that analyzed their logs and published the results on the mailop mailing list and in their own blog posts (MailRoute, Mythic Beasts, MXroute, Fastmail, one.com, EasyDMARC). For the period of the incident, the observations are consistent:

- **Trigger:** The sender domain had no DMARC record. SPF and DKIM were valid and aligned in the documented cases. Although the error text mentions all three mechanisms, the rejections affected domains without a DMARC record.
- **Volume:** Domains with only a few messages per week were also affected, far below the threshold of 5,000 per day.
- **Recipients:** Only consumer mailboxes were affected (outlook.com, hotmail.com, live.com, msn.com, and country variants such as hotmail.de or outlook.be). Based on the available reports, Exchange Online tenants as recipients did not reject messages with this error.
- **Inconsistent:** Only some messages were rejected. Resending the same message could succeed.
- **Resolution:** In the documented cases, a record with `v=DMARC1; p=none` was sufficient. After publication, it took between a few minutes and about an hour and a half before Outlook.com accepted messages again.

Two analyses narrow down the trigger further: At one.com, only domains whose query for `_dmarc.<domain>` ended with `NXDOMAIN` were rejected. Domains where the name existed but had no TXT record (`NOERROR` without an answer) were not affected there. MXroute found 367 rejected sender domains in one log, 286 of them with `NXDOMAIN` for `_dmarc`. This narrowing is based on data from individual operators and has not been conclusively clarified.

Microsoft later confirmed that a change to spam rules caused the rejections, rolled it back, and restored mail flow.

## Special case: Microsoft 365 as sender

Tenants in Microsoft 365 were disproportionately affected as senders. Microsoft 365 does not create a DMARC record for a custom domain, and until DKIM is enabled for the domain, Exchange Online signs with the tenant’s `onmicrosoft.com` domain. The non-delivery report additionally wrapped the rejection in a second status code referring to SPF:

```text
550 5.7.23 The message was rejected because of Sender Policy Framework
violation -> 550 5.7.1 Message rejected: Message lacks SPF/DKIM/DMARC
Auth Records (AS9031519)
```

The SPF record was generally correct in these cases. The decisive part was the inner error after the arrow.

## Checking your own domain

The TXT record queried is under `_dmarc.<domain>`:

```bash
dig +short TXT _dmarc.example.com
```

```powershell
Resolve-DnsName -Type TXT -Name _dmarc.example.com
```

<details class="options-details">
<summary>Options explained</summary>

| Option | Effect |
|---|---|
| `+short` | `dig` outputs only the record contents |
| `TXT` or `-Type TXT` | Query record type |
| `_dmarc.example.com` or `-Name` | Queried name: the label `_dmarc` before the sender domain |

</details>

Empty output with `dig +short` or the error `DNS name does not exist` with `Resolve-DnsName` means that no DMARC record exists. For subdomains: If `news.example.com` sends mail and has no record of its own, RFC 7489 specifies that the record of the organizational domain `example.com` applies.

The [Mail DNS Check](https://rafaelpfister.ch/tools/mail-check) on this site checks DMARC together with SPF, DKIM, and alignment in a single pass.

## Immediate measure and the path forward

During the incident, this entry restored delivery to Outlook.com in the documented cases:

```text
_dmarc.example.com.  3600  IN  TXT  "v=DMARC1; p=none; rua=mailto:dmarc-reports@example.com"
```

`p=none` does not change how your mail is handled by other recipients and can therefore be published without preparatory work. The `rua` tag was not required for acceptance by Outlook.com during the incident. Without `rua`, however, no aggregate reports are requested, and without those reports there is no basis for any further step. The address must reach a mailbox or analysis service that processes the XML reports.

`p=none` does not protect the domain from abuse. During the incident, the record merely met the incorrectly applied acceptance condition. For effective protection, follow these steps:

1. Identify all systems that send using the domain (mail servers, newsletter service, ERP, online store, scanners).
2. Keep SPF complete and valid for these systems, with no more than ten DNS lookups.
3. Enable DKIM using your own domain, for each domain in the Microsoft 365 Defender portal.
4. Analyze aggregate reports for several weeks and correct unaligned sources.
5. Raise the policy to `p=quarantine` and then to `p=reject`.

The [Guide for DNS Admins](https://rafaelpfister.ch/blog/dns-records-e-mail-stolpersteine) describes common errors when publishing these records (duplicate SPF records, DKIM keys that are too long, automatically appended zone names).

## The impact in Switzerland: 152 municipalities in five days

The [Swiss Mail Security Index](https://dns-drift.com/) checks the DNS records of 3,364 Swiss organizations every night, including 2,078 municipalities. The [change log](https://dns-drift.com/aenderungen) shows a wave of newly published DMARC records since November 6. The date shown is that of the nightly comparison.

| Comparison | Organizations newly with a DMARC record | Municipalities among them |
|---|---|---|
| October 19 through November 5 | no more than 5 per day | no more than 4 per day |
| November 6 | 4 | 4 |
| November 7 | 22 | 21 |
| November 8 | 1 | 1 |
| November 9 | 2 | 2 |
| November 10 | 140 | 124 |

Within five days, 169 organizations published a DMARC record for the first time, including 152 municipalities. The number of organizations without DMARC in the index fell from 817 to 650. The timing coincides with the rejections at Outlook.com. I did not ask the municipalities themselves about the reasons.

The records have the following characteristics:

- **Policy:** 139 of the 152 municipalities set `p=none`, five set `p=quarantine`, and three set `p=reject`. For five, the record consists only of `v=DMARC1` without a `p=` tag and is therefore invalid.
- **Reports:** 114 records contain only `v=DMARC1; p=none`. In total, 124 of the 152 municipalities have not entered a `rua` address and therefore receive no reports.
- **Centralized changes:** The changes occur in clusters. On November 10, 32 municipalities in Geneva were added, all of whose mail servers run under `acg-geneve.ch`, along with 26 municipalities in Zurich and 19 in Fribourg. On November 7, there were eight municipalities in Nidwalden and seven in Ticino. The clustering by mail server and canton suggests that IT service providers set the records for all managed municipalities in one pass.

During the incident, these records were sufficient for delivery to Outlook.com in the documented cases. They do not yet protect municipal domains against forged senders: Without `rua`, no aggregate reports are requested to prepare a later policy increase. At that time, 537 of the 2,078 municipalities in the index still had no DMARC record.

## Assessment

Microsoft rolled back the faulty spam rule. The published requirements for high-volume senders remain unaffected: Since May 2025, Microsoft has required SPF, DKIM, and DMARC from domains sending more than 5,000 daily messages to Outlook.com and recommends these mechanisms to all senders. The incident shows that a DMARC record with `p=none` and `rua` is also a sensible foundation for smaller senders. It allows sending sources to be analyzed before the policy is raised to `quarantine` or `reject`.

## Change history

- **December 20, 2026:** Corrected: AS9031519 was not a new general DMARC requirement for low-volume senders. Microsoft rolled back the faulty spam rule and confirmed that mail flow had been restored.

## Sources

1.  [Outlook.com Postmaster: Policies, Practices, and Guidelines](https://substrate.office.com/ip-domain-management-snds/postmaster/Policies): Official sender requirements; states the threshold of 5,000 messages per day, error 5.7.515, and the recommendation for all senders.

2.  [Microsoft Support: Fix NDR error 550 5.7.515 in Outlook.com](https://support.microsoft.com/en-us/outlook/fix-ndr-error-550-5-7-515-in-outlook-com): Support article about the documented error for high-volume senders.

3.  [Microsoft Q&A: SPF Validation Error](https://learn.microsoft.com/en-us/answers/questions/6063210/spf-validation-error): Forum thread with moderator responses about the incident and the rolled-back spam rule; refers to Service Health notice EX1545193.

4.  [MailRoute: Outlook.com Rejected Mail From Domains Without DMARC](https://mailroute.net/blog/outlook-rejecting-email-without-dmarc): Analysis of a mail provider’s outgoing logs for the incident from November 5 to 9, 2026, and the rollback of the spam rule.

5.  [Mythic Beasts: Microsoft are rejecting your mail](https://www.mythic-beasts.com/blog/2026/11/09/microsoft-are-rejecting-your-mail/): Hosting provider report with more than 500 rejections on the first day and resolution through `p=none`.

6.  [mailop: Microsoft requiring DMARC now or just us?](https://www.mail-archive.com/mailop@mailop.org/msg27569.html): Operator mailing-list thread with measurements from MXroute, Fastmail, and one.com, including the narrowing to `NXDOMAIN`.

7.  [EasyDMARC: Microsoft Briefly Rejected Mail From Domains Without DMARC](https://easydmarc.com/blog/microsoft-rejecting-emails-without-dmarc/): Reproduced test with valid and aligned SPF and DKIM but no DMARC record, plus information about the rollback of the spam rule.

8.  [heise online: Outlook.com: The email is genuine, but it still does not arrive](https://www.heise.de/news/Outlook-com-Die-Mail-ist-echt-und-sie-kommt-trotzdem-nicht-an-11517776.html): German-language summary of the reports from November 9, 2026.

9.  [RFC 7489: Domain-based Message Authentication, Reporting, and Conformance (DMARC)](https://datatracker.ietf.org/doc/html/rfc7489): Specification, including determination of the record through the organizational domain.

10.  [Swiss Mail Security Index: Change log](https://dns-drift.com/aenderungen): Daily changes to the DNS records of 3,364 Swiss organizations; basis for the figures on municipalities.
