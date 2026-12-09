---
title: "PostHog Resets Personal API Keys: Check the Notification, Replace the Key, Detect Failures"
navTitle: "PostHog Key Reset"
description: "PostHog is notifying customers about a security incident and precautionarily resetting Personal API Keys. A public statement from the vendor is still unavailable. This article distinguishes the information in the notification from what can be verified publicly, and describes the steps: check the notification, inventory keys, create new ones with minimal scope, and make silent automation failures visible."
date: "2026-12-09"
kategorie: "Cloudflare"
timeToRead: "7 min read"
themen:
  - sicherheitsluecken
produkte:
  - "cloudflare-workers"
protokolle:
  - "haertung"
  - "apis"
hauptthema: "sicherheitsluecken"
slug: "posthog-resets-personal-api-keys-check-the-notification-replace-the-key-detect-failures"
translationId: article-23be33056892c527
translationOf: posthog-api-key-reset
url: https://rafaelpfister.ch/en/blog/posthog-resets-personal-api-keys-check-the-notification-replace-the-key-detect-failures
translationSourceHash: 37db4b8741ad1d1e3fb57c615c1c9c481b53eb911c0b083c0e5dbf3fbef32135
translationModel: gpt-5.6-terra
translatedAt: 2026-12-09T09:41:47.336Z
translationReview: automatic
---

# PostHog Resets Personal API Keys: Check the Notification, Replace the Key, Detect Failures

Since early December 2026, PostHog has been sending security notices to customers and precautionarily resetting Personal API Keys. I received the notification as well: a Cloudflare Worker reads web analytics data through the Query API once a day, and that exact key is affected. I was unable to find a public PostHog statement on the incident as of December 9, 2026. The information below therefore comes from the customer notification and is identified as such.

## The essentials at a glance

| Item | Details |
|---|---|
| Source | Customer notification from PostHog by email, internal reference INC-1107; no public advisory (as of December 9, 2026) |
| Incident according to PostHog | On November 16, 2026, an attacker was able to read small portions of PostHog server memory through a flaw in an open-source library |
| Potentially affected | Personal API Keys and other data from requests processed at that time; login sessions that have since expired |
| Fixed according to PostHog | on all affected services by December 6, 2026, 21:29 UTC |
| Evidence of exfiltration | according to PostHog, none—for keys, events, or other product data |
| Consequence for customers | reset Personal API Keys are invalid; automations using them fail until a new key is configured |
| Not affected | the project key (`phc_…`) in the tracking snippet; it is public and intended only for sending events |

## What PostHog says

According to the notification, PostHog uses an open-source library to establish connections to customer databases. A flaw in this library allowed an attacker-controlled database to read small portions of PostHog server memory. That memory could contain Personal API Keys and other data from requests being processed at the same time. PostHog states that it disabled the attacker’s accounts and is resetting all keys used during the period in question. A separate email is expected for each reset key.

PostHog recommends three steps: replace reset keys, precautionarily change passwords and keys for connected data sources, and review the organization’s Activity Log for unknown changes.

The notification does not name the library, a CVE number, or the number of affected customers. The incident is not yet listed on the Security Advisories page in the PostHog documentation.

## What can be verified publicly

In the public repository `PostHog/posthog`, several changes to Data Warehouse sources are visible around the stated time of the fix. They align with the notification in timing and substance. PostHog itself does not establish a connection; the attribution is my assessment.

| Time (UTC) | Change |
|---|---|
| December 3, 2026 | FreeTDS publishes two advisories for memory flaws when processing server responses, fixed in version 1.5.22 (GHSA-p7hq-f8v8-57jp, GHSA-ggxg-8qfh-jq86) |
| December 6, 2026, 18:26 | PR #148798: Flag allowing all syncs of a source type to be paused |
| December 7, 2026, 10:08 | PR #148862: The MSSQL source now uses `python-tds` instead of `pymssql` and FreeTDS |
| December 7, 2026, 15:31 | PR #149029: Stricter handling of MSSQL connections |
| December 8, 2026, 22:56 | PR #149766: A source secret must now be re-entered when its URL or port changes |

FreeTDS is the C library through which `pymssql` communicates with Microsoft SQL Server. Advisory GHSA-p7hq-f8v8-57jp describes an out-of-bounds read that a crafted server can trigger. This matches the pattern described by PostHog. Whether this is the exact flaw has not been confirmed.

## Check the notification before taking action

An email saying “security incident, please renew API Keys” is also a common phishing template. Until the vendor publicly confirms the incident, authenticity can only be checked in the email itself and in the application.

- **Check headers:** The sender domain must be `posthog.com`, and DKIM and DMARC must pass (`dkim=pass`, `dmarc=pass` in the `Authentication-Results` header).
- **Do not use links in the email:** Open PostHog through your bookmark (`eu.posthog.com` or `us.posthog.com`) and sign in there.
- **View the status in the application:** Under Settings, Personal API keys, you can see which keys exist and when they were last used. A reset key is no longer valid there.

Never enter a key or password into a form reached through an email link. A new key is created exclusively in the PostHog application.

## Which keys are affected

PostHog has two types of keys that are often confused.

| Key | Prefix | Purpose | Affected by the reset |
|---|---|---|---|
| Project API Key | `phc_` | Send events; included in the tracking snippet and visible in the browser | no |
| Personal API Key | `phx_` | Read and write access to the API on behalf of a user, limited by scopes | yes, if used during the period in question |

The potential damage from an exfiltrated Personal API Key depends on its scopes. A key with only the `query:read` scope allows queries against data from authorized projects, but no changes to projects, users, or feature flags. A key with full access permits anything the user themselves may do.

## Actions

### 1. Inventory keys

Search all locations where a Personal API Key is configured: Cloudflare Worker secrets, GitHub Actions secrets, CI variables, `.env` files, scripts on servers, and BI tools. In code, search for the variable name; the value itself should only be stored in secret storage.

```powershell
npx wrangler secret list
```

```powershell
gh secret list --repo <owner>/<repo>
```

In my case, there was exactly one location: a secret on a Worker.

### 2. Create a new key with minimal scope

Create a new key in PostHog under Settings, Personal API keys. Restrict it to the scopes the automation actually needs and to the projects it reads. For read-only analysis through the Query API, `query:read` is sufficient. PostHog displays the value only once.

Then delete all old keys that you can no longer identify.

### 3. Replace the secret and test

For a Cloudflare Worker, the secret can be overwritten without deploying the code again. Wrangler prompts for the value interactively, so it does not appear in shell history.

```powershell
npx wrangler secret put POSTHOG_PERSONAL_API_KEY
```

A minimal query against the Query API shows whether the new key works:

```powershell
$params = @{
  Method      = "Post"
  Uri         = "https://eu.posthog.com/api/projects/<Projekt-ID>/query/"
  Headers     = @{ Authorization = "Bearer $env:POSTHOG_PERSONAL_API_KEY" }
  ContentType = "application/json"
  Body        = '{"query":{"kind":"HogQLQuery","query":"select 1"}}'
}
Invoke-RestMethod @params
```

<details class="options-details">
<summary>Explanation of the options</summary>

| Option | Effect |
|---|---|
| `Method` | HTTP method; the Query API expects `POST` |
| `Uri` | Query API endpoint; `eu.posthog.com` for the EU Cloud, `us.posthog.com` for the US Cloud, plus the numeric project ID |
| `Headers` | The Personal API Key as a bearer token; read here from an environment variable so it is not in the script |
| `ContentType` | The API expects JSON |
| `Body` | A HogQL query without data access (`select 1`) that checks only authentication and scope |

</details>

A valid key returns a result with the value `1`. A reset key returns status 401; a key without the appropriate scope returns 403.

### 4. Review the Activity Log and data sources

Review the organization’s Activity Log for the period since November 16, 2026 for changes you cannot account for: new members, new Personal API Keys, changed destinations, or exports. If you have connected external data sources in the Data Warehouse, change their passwords and keys. These credentials are stored by PostHog and are among the data processed in requests.

## Make silent failures visible

The reset revealed a weakness in my own automation. The Worker only sends an email if the analysis contains something worth reporting. A query error was merely written to the log. With an invalid key, the Worker would therefore stop sending email, and that would be indistinguishable from a day without findings.

The change is small: if the scheduled run fails, the Worker sends a short email containing the error message. For status 401 or 403, the subject states that the key is invalid.

```ts
ctx.waitUntil(
  runDigest(env).catch(async (err) => {
    console.error("digest failed:", err);
    await reportFailure(env, err).catch((e) =>
      console.error("failure mail failed:", e),
    );
  }),
);
```

This applies to every automation that normally reports nothing: an authentication failure needs its own notification. A vendor can revoke a key at any time, whether because of an incident, a detected leak, or an expiration date.

## Data protection legal assessment (Switzerland)

In this setup, PostHog is a processor. Under Article 24(3) of the Federal Act on Data Protection (FADP), the processor must notify the controller of a data security breach as soon as possible. With the notification, PostHog fulfills this obligation.

The controller—that is, the operator of the website or application—must assess independently whether notification to the FDPIC is required. Article 24(1) FADP requires this where the breach is likely to result in a high risk to the personality or fundamental rights of the data subjects. Relevant factors are the data accessible with the key and whether there are indications of access. For pseudonymized web analytics data without evidence of exfiltration, a high risk generally does not exist. Document the assessment in writing with the date and reasoning. For controllers also subject to the GDPR, Article 33 GDPR applies, with a 72-hour deadline and a lower reporting threshold.

## Sources

1.  [PostHog Handbook: Security advisories](https://posthog.com/handbook/company/security-advisories): List of published advisories; the incident was not listed there as of December 9, 2026.

2.  [PostHog Docs: API overview](https://posthog.com/docs/api): Personal API Keys, scopes, and authentication.

3.  [PostHog Docs: Revoke a leaked personal API key](https://posthog.com/docs/api/revoke-leaked-key): The procedure PostHog uses to revoke detected keys and notify the owner.

4.  [FreeTDS: GHSA-p7hq-f8v8-57jp](https://github.com/FreeTDS/freetds/security/advisories/GHSA-p7hq-f8v8-57jp): Out-of-bounds read and write when processing Compute Results, fixed in 1.5.22.

5.  [FreeTDS: GHSA-ggxg-8qfh-jq86](https://github.com/FreeTDS/freetds/security/advisories/GHSA-ggxg-8qfh-jq86): Stack write for NUMERIC values with precision 75 through 77, fixed in 1.5.22.

6.  [PostHog PR #148798](https://github.com/PostHog/posthog/pull/148798): Flag for pausing all syncs of a source type.

7.  [PostHog PR #148862](https://github.com/PostHog/posthog/pull/148862): Migration of the MSSQL source from pymssql and FreeTDS to python-tds.

8.  [PostHog PR #149029](https://github.com/PostHog/posthog/pull/149029): Stricter handling of MSSQL connections.

9.  [PostHog PR #149766](https://github.com/PostHog/posthog/pull/149766): Re-entering a secret when a source’s URL or port changes.

10.  [Cloudflare Docs: Secrets](https://developers.cloudflare.com/workers/configuration/secrets/): Setting and listing secrets for Workers.

11.  [Fedlex: Federal Act on Data Protection (FADP), Art. 24](https://www.fedlex.admin.ch/eli/cc/2022/491/de#art_24): Notification of data security breaches.
