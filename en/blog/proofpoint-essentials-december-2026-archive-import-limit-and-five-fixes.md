---
title: "Proofpoint Essentials December 2026: Archive Import limit and five fixes"
navTitle: "Proofpoint Essentials 12/14/2026"
description: "The Proofpoint Essentials release of December 14, 2026 limits individual EML files in Archive Import to 375 MB and fixes five errors, including issues with Release & Approve and the expiration date of the Azure Client Secret. No action is required for the release itself; the Mail-Advanced.ReadWrite.All Graph permission from the November release must still be added before the end of the year."
date: "2026-12-14"
kategorie: "Proofpoint"
timeToRead: "3 min read"
themen:
  - proofpoint
  - microsoft-365-exchange
produkte:
  - "proofpoint-essentials"
  - "proofpoint-releases"
  - "exchange-online"
  - "entra"
protokolle:
  - "releases"
  - "apis"
slug: "proofpoint-essentials-december-2026-archive-import-limit-and-five-fixes"
translationId: article-4ca94bfdde66871d
translationOf: proofpoint-essentials-dezember-2026
url: https://rafaelpfister.ch/en/blog/proofpoint-essentials-december-2026-archive-import-limit-and-five-fixes
translationSourceHash: 131f5ca6acce0b589447f742fe8c1e59fe21038eb0f3a889142e8217b52af995
translationModel: gpt-5.6-terra
translatedAt: 2026-12-14T13:26:05.752Z
translationReview: required
---

# Proofpoint Essentials December 2026: Archive Import limit and five fixes

On December 14, 2026, Proofpoint published release notes for Proofpoint Essentials, the cloud email security service for small and medium-sized businesses. According to Proofpoint, the release will be available to all customers by December 18, 2026 and requires no action. It introduces a 375 MB size limit per EML file in Archive Import and fixes five errors, including one where bulk actions using Release & Approve could incorrectly add addresses from the organization's own domain to the Safe Senders List. The release notes do not list security fixes with CVEs. The release is intended for administrators and partners managing Proofpoint Essentials; it does not affect operators of Proofpoint Protection Server (PPS, on-premises). The change from the November 12, 2026 release described in the article on [Proofpoint Essentials November 2026](/blog/proofpoint-essentials-november-2026) remains outstanding: One-Click Message Pull and Automatic Remediation will require the Microsoft Graph permission `Mail-Advanced.ReadWrite.All` as of January 1, 2027.

## Version overview

| Version | Date | Type | Key points |
|---|---|---|---|
| Release of December 14, 2026 | 12/14/2026 (rollout through 12/18/2026) | Improvement and fixes | EML files in Archive Import limited to 375 MB, five fixes (Safe Senders List, CSV import, log details, error banner, Azure Client Secret expiration date) |

## Archive Import: maximum 375 MB per EML file

According to the release notes, Archive Import now has a limit for individual EML files: each file may be no larger than 375 MB. The release notes do not state how Proofpoint Essentials handles larger files (as of December 14, 2026). If you are planning an import of legacy data, check beforehand whether any individual EML files exceed 375 MB and handle them separately.

## Fixes

According to Proofpoint, the release fixes these errors:

- **Release & Approve as a bulk action:** Addresses from the organization's own domain could incorrectly be added to the Safe Senders List. After the release has been rolled out, check whether your organization's Safe Senders List contains entries with addresses from your own domain that were created through this bulk action, and remove them if necessary. The release notes do not specify a separate step for this and do not mention existing entries.
- **CSV import:** A user's primary address was repeated in the alias columns.
- **Log details:** For messages with attachments, the log details displayed “Attachment: none".
- **Integrations:** An error banner appeared for a successful integration.
- **Azure Client Secret:** The expiration date of the Azure Client Secret now matches, in the customer table and Azure settings, the secret actually used by Proofpoint Essentials. Use the displayed expiration date after the rollout to plan renewal of the secret in the Entra app.

## Known issues

The release notes from December 14, 2026 do not list any known issues. One item remains outstanding from the previous article:

- **Graph permission `Mail-Advanced.ReadWrite.All` (outstanding):** According to the November 12, 2026 release, One-Click Message Pull and Automatic Remediation will require this application permission after January 1, 2027. According to the Microsoft 365 Developer Blog, Microsoft will enforce the restriction on editing sensitive properties of sent or received messages through the Graph API starting December 31, 2026; the page does not mention a postponement (as of December 14, 2026). The December release does not change this. The steps for the Microsoft Integration App and manually created Entra applications are available in the article on [Proofpoint Essentials November 2026](/blog/proofpoint-essentials-november-2026).

## Recommended approach

No action is required for the December 14, 2026 release; Proofpoint will roll it out to all customers by December 18, 2026. If you have not already done so, add the permission `Mail-Advanced.ReadWrite.All` in the Entra app for Proofpoint Essentials before December 31, 2026 and have admin consent granted. After the rollout, check the now correctly displayed expiration date of the Azure Client Secret and review the Safe Senders List for entries with addresses from your own domain. Before an Archive Import, check whether individual EML files exceed the 375 MB limit.

## Sources

1.  [Proofpoint Essentials: Release Notes](https://help.proofpoint.com/Essentials/Additional_Resources/Release_Notes): entries from December 14, 2026 (rollout through December 18, 2026, Archive Import limit, five fixes) and November 12, 2026 (permission `Mail-Advanced.ReadWrite.All` from January 1, 2027).

2.  [Microsoft 365 Developer Blog: Graph API updates to sensitive email properties](https://devblogs.microsoft.com/microsoft365dev/graph-api-updates-to-sensitive-email-properties/): enforcement from December 31, 2026, Mail-Advanced permissions with admin consent, no postponement noted.
