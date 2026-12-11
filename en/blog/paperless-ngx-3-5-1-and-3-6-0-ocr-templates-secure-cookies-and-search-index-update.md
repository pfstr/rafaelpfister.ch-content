---
title: "Paperless-ngx 3.5.1 and 3.6.0: OCR Templates, Secure Cookies, and Search Index Update"
navTitle: "Paperless-ngx 3.6.0"
description: "Paperless-ngx 3.6.0 introduces OCR Templates and the PAPERLESS_COOKIE_SECURE option, rebuilds the search index with tantivy 0.27, and fixes issues with locks, uploads, and API calls. Update to 3.6.0, review the cookie option for HTTPS-only access, and plan for the required reindex."
date: "2026-12-11"
kategorie: "Paperless-ngx"
timeToRead: "6 min read"
themen:
  - paperless-ngx
produkte:
  - "paperless-ngx"
protokolle:
  - "releases"
slug: "paperless-ngx-3-5-1-and-3-6-0-ocr-templates-secure-cookies-and-search-index-update"
translationId: article-5e7eaf764beff600
translationOf: paperless-ngx-3-6-0
url: https://rafaelpfister.ch/en/blog/paperless-ngx-3-5-1-and-3-6-0-ocr-templates-secure-cookies-and-search-index-update
translationSourceHash: b699c993611ae85066c1e2627f38aa26c8a9f29863f4c31028e69eb04092d88e
translationModel: gpt-5.6-terra
translatedAt: 2026-12-11T06:47:05.855Z
translationReview: required
---

# Paperless-ngx 3.5.1 and 3.6.0: OCR Templates, Secure Cookies, and Search Index Update

Paperless-ngx 3.5.1 was released on November 18, 2026, followed by version 3.6.0 on December 11, 2026. The patch release fixes issues in AI chat, tasks without an audit log, and bulk editing. Version 3.6.0 adds OCR Templates, can mark session, CSRF, and language cookies as Secure, and includes a forced reindex following the tantivy update. It also fixes, among other things, deadlocks during simultaneous document editing and processing. The updates are intended for operators of Paperless-ngx 3.x. The previous status is described in the article [Paperless-ngx 3.4.1, 3.4.2, and 3.5.0: Stricter ALLOWED_HOSTS, Corrected OIDC 2FA, Asynchronous Bulk Operations](/blog/paperless-ngx-3-5-0).

## Versions at a Glance

| Version | Date | Type | Key points |
|---|---|---|---|
| 3.5.1 | 11/18/2026 | Bugfix release | Chat streaming adjustments, fix for tasks without an audit log, selection remains after queued bulk editing |
| 3.6.0 | 12/11/2026 | Feature release | OCR Templates, `PAPERLESS_COOKIE_SECURE`, tantivy 0.27 with reindexing, fixes for locks, uploads, Redis cache, and API |

## 3.5.1: Chat and Bulk Editing

Version 3.5.1 adjusts the timing of chat streaming and fixes the streaming of AI chat responses under ASGI. Another fix prevents tasks from using `set_actor` when the audit log is disabled. After a bulk operation is queued, the selection remains in bulk editing. The release notes list no security notice and no Known Issues.

## 3.6.0: OCR Templates for Similar Documents

OCR Templates read text from defined areas of a document and write the result to a Custom Field, the title, the archival serial number, or the creation date. Each template has a matching mechanism that determines from the document contents whether it is applied automatically. For exclusively manual use, `None` is provided as the match setting.

The areas refer to the page of the sample document. Templates are therefore primarily suited to documents with identical layouts. If multiple templates match, the alphabetically first one fills a value; subsequent templates do not overwrite it. Area OCR started manually or in bulk overwrites the fields it fills. If an area does not return a value, the field remains unchanged. Managing OCR Templates requires the relevant permissions; to run one, a user needs permission to modify the respective documents and to view the template.

## 3.6.0: Secure Cookies and Proxy Configuration

With `PAPERLESS_COOKIE_SECURE=<bool>`, session, CSRF, and language cookies can all be assigned the Secure attribute. Browsers then send these cookies only over HTTPS. Paperless-ngx recommends this setting when access occurs exclusively over HTTPS, such as behind a reverse proxy with TLS termination. Do not enable the option while Paperless-ngx must also remain accessible via HTTP, because browsers will not send cookies marked this way there.

The configuration documentation also clarifies `PAPERLESS_ALLAUTH_TRUSTED_PROXY_COUNT`: the value represents the number of trusted proxy hops in each `X-Forwarded-For` header, not the number of IP addresses. An `X-Forwarded-For` header may only be considered when untrusted clients cannot access Paperless-ngx directly. The value also affects which address Django REST Framework uses for API token throttling.

When `PAPERLESS_URL` is set, Paperless-ngx now accepts the loopback hosts `localhost`, `127.0.0.1` and `[::1]` in addition to its host names. Additional hosts can still be added with `PAPERLESS_ALLOWED_HOSTS`. The value `*` allows any host.

## 3.6.0: Search Index, Locks, and Other Fixes

Paperless-ngx updates tantivy to 0.27 and rebuilds the search index. The new stemmer produces different word stems for individual words. The project therefore increases the schema version so that a reindex is required at the next startup. After updating, check the index status and run the documented reindex if necessary.

A fix prevents deadlocks between database locks and the global filesystem lock. They could occur with sufficiently many concurrent document changes or ingestions on databases with row locks. In this state, subsequent save operations waited behind the filesystem lock until restart. The change moves file operations until after the database transaction has ended.

Other operationally relevant fixes include:

- Uploads are streamed to the scratch directory instead of being read entirely into memory.
- Cache entries are signed so that values placed in Redis are not deserialized.
- Nonmatching API URLs and nonnumeric document IDs return JSON 404 responses; enabling TOTP without a secret or code returns HTTP 400.
- The autocomplete limit is capped so that a very high value does not terminate the process.
- The password list is now split only at line breaks. This fixes issues when removing PDF passwords containing commas.
- The fix for token throttling behind trusted proxies complements the proxy configuration described above.

The release notes also list updated dependencies with open security advisories. They do not assign CVE numbers, CVSS scores, or affected versions to these updates. A security assessment of these individual dependency updates is therefore pending as of December 11, 2026.

## Known Issues

- **Local 2FA with OIDC despite AMR `mfa` (3.4.0 through 3.4.2):** The issue documented in the previous article has been fixed since 3.5.0.
- **Known Issues:** The release notes for 3.5.1 and 3.6.0 list no Known Issues (as of December 11, 2026).
- **GHSA-c8f3-pqr2-rr24:** The advisory affects versions 3.0 through 3.3.2 and is fixed as of 3.3.2. It has no CVE entry and a CVSS score of 4.3 (Moderate). Version 3.6.0 is not affected.

## Recommended Approach

Update to 3.6.0. Before doing so, create a backup with the Document Exporter; API tokens are not included and must be recreated after an import. For a Docker installation, stop the stack, pull the image with `docker compose pull`, and start it again. `docker compose up` runs new database migrations. For a bare-metal installation, the documentation requires removing the existing source tree before unpacking a new version, except for persistent directories and configuration; then update the Python dependencies. If necessary, run the reindex with `python3 manage.py document_index reindex --if-needed` in the `src` directory. Before restarting, check whether `PAPERLESS_COOKIE_SECURE` is appropriate for HTTPS access and whether the number of trusted proxy hops is set correctly.

## Sources

1.  [GitHub: Paperless-ngx Release v3.5.1](https://github.com/paperless-ngx/paperless-ngx/releases/tag/v3.5.1): Release notes on chat streaming, audit log, and bulk editing.

2.  [GitHub: Paperless-ngx Release v3.6.0](https://github.com/paperless-ngx/paperless-ngx/releases/tag/v3.6.0): Features, bug fixes, and dependency updates.

3.  [GitHub API: Release v3.5.1](https://api.github.com/repos/paperless-ngx/paperless-ngx/releases/tags/v3.5.1): Release date and complete release text.

4.  [GitHub API: Release v3.6.0](https://api.github.com/repos/paperless-ngx/paperless-ngx/releases/tags/v3.6.0): Release date and release text.

5.  [Paperless-ngx: Configuration Documentation 3.6.0](https://raw.githubusercontent.com/paperless-ngx/paperless-ngx/v3.6.0/docs/configuration.md): `PAPERLESS_COOKIE_SECURE`, allowed hosts, and proxy hops.

6.  [Paperless-ngx: Usage Documentation 3.6.0](https://raw.githubusercontent.com/paperless-ngx/paperless-ngx/v3.6.0/docs/usage.md): How OCR Templates work, matching, and permissions.

7.  [GitHub: Pull Request #14989](https://github.com/paperless-ngx/paperless-ngx/pull/14989): tantivy 0.27, changed word stems, and forced reindexing.

8.  [GitHub: Pull Request #14765](https://github.com/paperless-ngx/paperless-ngx/pull/14765): Cause and fix for deadlocks during concurrent editing and processing.

9.  [Paperless-ngx: Administration Documentation 3.6.0](https://raw.githubusercontent.com/paperless-ngx/paperless-ngx/v3.6.0/docs/administration.md): Backup, Docker update, bare-metal update, and reindexing.

10.  [GitHub Security Advisory GHSA-c8f3-pqr2-rr24](https://github.com/paperless-ngx/paperless-ngx/security/advisories/GHSA-c8f3-pqr2-rr24): Affected and fixed versions and CVSS score.
