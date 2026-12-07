---
title: "SEPPmail 15.0.6 and 15.0.6.1: Security fixes and new admin features"
navTitle: "SEPPmail 15.0.6"
description: "SEPPmail released patch version 15.0.6 and hotfix 15.0.6.1 in July 2026. In addition to fixing vulnerabilities in PDF generation and PGP processing, the releases introduce a separate MFA field, LDAP authentication for the admin GUI, and fixes for RuleEngine, webmail and the REST API."
date: "2026-07-29"
kategorie: "SEPPmail"
timeToRead: "5 min. reading time"
themen:
  - seppmail
slug: "seppmail-15-0-6-og-15-0-6-1-sikkerhetsrettelser-og-nye-admin-funksjoner"
translationId: "article-3046fc35b259929b"
draft: false
translationOf: seppmail-releases-15-0-6-und-15-0-6-1
translationSourceHash: 2fa5491ad2cf0aa6549374d851702c9e389ced43aaf48c389d08d86586723596
translationModel: gpt-5.6-terra
translatedAt: 2026-12-07T03:27:36.108Z
translationReview: automatic
url: https://rafaelpfister.ch/no/blog/seppmail-15-0-6-og-15-0-6-1-sikkerhetsrettelser-og-nye-admin-funksjoner
---

# SEPPmail 15.0.6 and 15.0.6.1: Security fixes and new admin features

On 21 July 2026, SEPPmail released patch version 15.0.6, followed by hotfix 15.0.6.1 one day later. The patch release closes several vulnerabilities, updates OpenSSH and OpenSSL, and brings noticeable improvements for administration. The hotfix corrects two errors in the RuleEngine that were introduced or became apparent with 15.0.6. The changes also affect appliances operated as HIN Mailgateway, as they are based on the same SEPPmail firmware.

## Hotfix 15.0.6.1 of 22 July 2026

The hotfix resolves two issues in the RuleEngine. First, an undefined value in the message object prevented log entries from being written to the mail log. Affected messages therefore passed through the system without being logged. Second, the RuleEngine now detects the direction of archived emails so that their delivery is handled correctly.

Anyone who has already installed 15.0.6 or is planning the update should go straight to 15.0.6.1.

The HIN appliances apparently received the hotfix as well: a HIN Mailgateway with version 15.0.6-RC-42-g278c81f84 installed now reports 15.0.6-RC-88-g916e513cc as the next version in the 15.0 branch. The RC designations of the HIN firmware cannot be directly mapped to a SEPPmail release, but the timing of the offer points to the hotfix.

## Security fixes in 15.0.6

The most important part of the patch release consists of three fixes to the security architecture:

- A possible path traversal vulnerability in PDF generation was closed. It was discovered by InfoGuard.
- All content decrypted via PGP is now Base64-encoded to prevent MIME structure injection.
- The hashencrypt function was changed to AES-256-CBC with PBKDF2.

Updated libraries are also included: OpenSSH 10.4 and OpenSSL 3.0.21 fix more than twenty CVEs between them. These points alone make the update advisable for production systems.

## New features for administration

Three changes in the admin GUI stand out in day-to-day use:

- **Separate MFA input field:** The second factor no longer has to be appended to the password, but has its own field. This eliminates a long-standing source of login errors.
- **LDAP authentication for the admin GUI:** Administrators can now authenticate against an external LDAP server instead of maintaining local accounts on the appliance. Setup is described in the article on [connecting the admin GUI to Active Directory](/blog/seppmail-admin-gui-ldap-authentifizierung). Whether the HIN Mailgateway has also received this feature is still being tested, and I will add the result to the article afterwards; since HIN uses the same firmware base, I assume it has.
- **AutoRenew button for MPKI:** In the MPKI connector settings, automatic certificate renewal can be triggered manually using «Trigger AutoRenew...». 

In addition, the appliance now consistently uses valid time zones (default: Europe/Zurich), and the System Object ID under System >> Advanced View is validated as a valid OID.

## Mail processing and webmail

Four issues were corrected in the RuleEngine. Subject handling now also works with unknown encoding. Messages are bounced if a signature is explicitly requested but cannot be created; previously, such messages could continue unsigned. Archive copies now pass through the delivery function and thus receive ARC headers. And for PGP messages without MDC data, MDC errors are ignored instead of disrupting processing.

Four errors were fixed in webmail (GINA): automatic deletion of unregistered accounts after the grace period has expired works again, the hashdecrypt function returned a false-positive decryption result in certain cases, adding an attachment cleared the To and CC fields, and the time output in the SMS logs was incorrect.

## REST API, cluster and backup

The REST API receives fixes in several endpoints: /system/ifaliasconfig (handling null values), /system/applySysconfig (access configuration), /crypto/domain/{domainName} (uploading domain certificates), as well as GET and POST /ssl/csr. The timeout for REST calls was increased from 300 to 900 seconds, making long-running requests such as larger configuration changes more reliable.

In cluster operation, an existing CARP IP previously blocked the IP settings of a newly added member; this has been fixed. Before the daily snapshot is created, the backup now also checks for a corrupt database before writing the snapshot.

## Relation to the login outage under 15.0.5

When updating a cluster to 15.0.5, login could fail on both nodes. The issue and recovery are described in the article on the [login outage after the 15.0.5 update](/blog/hin-update-issue-version-15.0.5). The manufacturer was already aware of the issue at the time and announced a fix for a subsequent version.

The release notes for 15.0.6 now contain exactly one entry that matches this issue: «prevent password rehashing when cluster members use different firmware versions». During a cluster update, the nodes inevitably run temporarily with different firmware versions. If one node recalculates password hashes during this phase and replicates them to the cluster, the hashes no longer match on the other version, and login fails on both nodes, exactly as in the outage observed at the time. The release notes do not explicitly mention the login outage, but the entry covers precisely the situation that triggered it. The cause is therefore addressed in 15.0.6; the emergency procedure involving cluster dissolution that was necessary in 15.0.5 should no longer be required for future updates.

## Minor fixes

In the mail log, date sorting was corrected, which had previously sorted alphabetically rather than chronologically, and the displayed size of LFT messages is correct again. Accesses to non-existent X headers are no longer logged. The CertCentral connector of MPKI handles input and REST errors more robustly.

## Assessment

The two RuleEngine errors addressed by the hotfix suggest skipping 15.0.6 and deploying 15.0.6.1 directly. For clusters, create snapshots of both nodes before updating and follow the update sequence in the manufacturer's documentation. The login outage under 15.0.5 showed why this preparation is not merely a formality.

## Kilder

1.  [SEPPmail documentation – «Revision History»](https://docs.seppmail.com/ch/20_revision-history.html): Official release notes for 15.0.6 and 15.0.6.1, including all individual items.

2.  [HIN Mailgateway 15.0.5: Fixing login outage after the cluster update](/blog/hin-update-issue-version-15.0.5): Why snapshots and the correct update sequence in the cluster are crucial.
