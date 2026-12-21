---
title: "Pi-hole 2026.12.0: FTL 6.9.1, Core 6.7, and Web 6.6.2 Fix 21 Security Vulnerabilities"
navTitle: "Pi-hole 2026.12.0"
description: "The Pi-hole 2026.12.0 Docker image bundles FTL v6.9.1, Core v6.7, and Web v6.6.2 and fixes 21 security advisories, including an unauthenticated FTL crash (CVSS 7.5). Update promptly, then check temporary blocking disablement, SysV installations, and the Web Interface directory."
date: "2026-12-20"
kategorie: "Network and DNS"
timeToRead: "7 min read"
themen:
  - smart-home-iot
produkte:
  - "pihole"
protokolle:
  - "releases"
  - "dns"
  - "container"
slug: "pi-hole-2026-12-0-ftl-6-9-1-core-6-7-and-web-6-6-2-fix-21-security-vulnerabilities"
translationId: article-cd1f47c6ddb5325e
translationOf: pihole-2026-12-0
url: https://rafaelpfister.ch/en/blog/pi-hole-2026-12-0-ftl-6-9-1-core-6-7-and-web-6-6-2-fix-21-security-vulnerabilities
translationSourceHash: 920fd94f9c6085945a6cdc115730f24d3aafcc0b25498ea8c7495460850f45a6
translationModel: gpt-5.6-terra
translatedAt: 2026-12-20T19:37:12.329Z
translationReview: required
---

# Pi-hole 2026.12.0: FTL 6.9.1, Core 6.7, and Web 6.6.2 Fix 21 Security Vulnerabilities

Pi-hole released the 2026.12.0 Docker image on December 20, 2026. It includes Pi-hole FTL v6.9.1, Pi-hole Core v6.7, and Web Interface v6.6.2, which were released on the same day. Together, the releases fix 21 security advisories in FTL, Core, Web Interface, and the Docker image, seven of them rated High severity (CVSS 7.1 to 7.5). According to the vendor, four vulnerabilities can be exploited without authentication, including an FTL crash through nested JSON that stops DNS, DHCP, and Web Interface together. One advisory concerns the incomplete fix for `files.gravity` from the previous release. In addition, FTL and Core change behavior for temporarily disabling blocking, on SysV installations, and with `pihole -up`. The release is intended for all Pi-hole operators, both in Docker containers and as bare-metal installations. The previous version is described in the article on [Pi-hole 2026.11.0](/blog/pihole-2026-11-0).

## Version overview

| Version | Date | Type | Key points |
|---|---|---|---|
| Docker 2026.12.0 | 12/20/2026 | Image release | bundles FTL v6.9.1, Core v6.7, and Web v6.6.2; weekly Gravity job runs as `pihole`, Alpine 3.25.1, default adlist on new volumes |
| FTL v6.9.1 | 12/20/2026 | Patch release | twelve advisories (three High), dnsmasq v2.93+73, temporarily disabling blocking is now memory-only |
| Core v6.7 | 12/20/2026 | Minor release | six advisories (three High), `pihole -up` requires a root-owned Web Interface directory, FTL startup under SysV through `setpriv` |
| Web v6.6.2 | 12/20/2026 | Patch release | two Low advisories concerning HTML injection |

According to the release notes, FTL v6.9.1 backports fixes from branch `development` to v6.9, without including v7 development work. FTL v6.9.1 and Core v6.7 are coordinated: only with Core v6.7 does `pihole status` correctly display the blocking status during a timed disablement.

## High-severity security fixes

The advisories have been published since December 20, 2026. No CVE ID had been assigned to the reviewed advisories (as of December 20, 2026).

- **GHSA-x9cg-8x46-m9cp (FTL), CVSS 7.5:** FTL parses the body of every API request as JSON before authentication is checked. Deeply nested brackets overflowed the stack of web server threads (CWE-674); the entire `pihole-FTL` process crashed, taking DNS, DHCP, and Web Interface down with it. The only prerequisite is network access to the web port (by default, 80/443 on all interfaces). FTL through 6.9 is affected; the issue is fixed in 6.9.1 with a 1 MiB worker stack.
- **GHSA-6c3v-crx4-3m84 (FTL), CVSS 7.5:** With `debug.api` enabled, FTL wrote session IDs and CSRF tokens to the log, enabling an admin session takeover. Logging of these values has been removed.
- **GHSA-6pg7-pmq5-4h96 (FTL), CVSS 7.3:** `pihole-FTL --config` followed a crafted symlink as root in `/etc/pihole` and could overwrite files. Files are now created without following symlinks.
- **GHSA-w7rx-qw93-3qff (Core), CVSS 7.3:** `pihole -up`, `pihole -r`, and uninstallation ran git as root in the directory specified by `webserver.paths.webroot` in `pihole.toml` (CWE-73). Anyone able to execute code as user `pihole` could place a repository there; if an administrator then started `sudo pihole -up`, an attacker command ran as root. Core through 6.6 is affected.
- **GHSA-f93f-5q2v-8j5p (Core), CVSS 7.2:** A nonnumeric list type in a `gravity.db` imported through Teleporter was evaluated as Bash arithmetic in `gravity.sh`. An admin session or a restored backup could therefore be used to execute commands as user `pihole`. `gravity.sh` now skips such lists.
- **GHSA-vr2p-4hp8-g79m (Core), CVSS 7.2:** The fix in Core v6.6 for `files.gravity` was incomplete. A path derived from it was still used unprotected in two `sed` scripts and allowed command execution as `pihole`. The paths are now substituted as plain text.
- **GHSA-hpcg-cr66-qwx8 (Docker), CVSS 7.1:** The image's root crontab redirected output from the weekly Gravity update to `/var/log/pihole/pihole_updateGravity.log`, a directory belonging to user `pihole` (CWE-59). A symlink placed there allowed root to truncate and overwrite arbitrary files. The prerequisite is code execution as `pihole` in the container. Images through 2026.11.0 are affected; from 2026.12.0 onward, the job runs as `pihole`. According to the advisory, the cron template for bare-metal installations is not affected.

## Medium-severity security fixes

- **GHSA-98xj-5r5x-f23f (FTL), CVSS 5.9:** Heap overflow when rewriting a blocked CNAME response with EDNS0. According to the vendor, exploitable without authentication.
- **GHSA-26pj-8pxh-x5rj (FTL), CVSS 5.9:** Crash in FTL v6.7 through v6.9 for a regex response `;reply=CNAME` due to an invalid pointer. Only regex filters with this target are affected.
- **GHSA-rq38-vgp4-7mff (FTL), CVSS 6.6:** A log path under `/proc/self/root` bypassed the web-root check and allowed Lua execution as root.
- **GHSA-6xgq-xmm6-w3c4 (FTL), CVSS 4.3:** Unauthenticated responses could fill shared memory until FTL terminated.
- **GHSA-v533-5hm8-mf45 (Core), CVSS 6.7:** `pihole -r` and `pihole -up` ran `git reset --hard` and `chmod -R` as root on the directory specified in `pihole.toml`, without checking whether it was the Web Interface.
- **GHSA-x2mh-9q5v-9x64 (Core), CVSS 5.0:** `pihole -d` continued to read configured log paths outside `/var/log/pihole` as root; the fix in Core v6.6 covered only this directory.
- **GHSA-83v3-2gr8-2982 (Core), CVSS 4.4:** On systems without systemd or OpenRC, the SysV init script set FTL capabilities as file capabilities on a binary executable by everyone, giving them to every local user. FTL now starts through `setpriv` with ambient capabilities.

## Low-severity security fixes

- **GHSA-gf3w-7wxc-j4qx (FTL), CVSS 2.5:** On SysV installations, the custom DNS list was writable by everyone because FTL reset the umask.
- **GHSA-vq9w-xj6w-rh9q (FTL), CVSS 3.8:** A Teleporter import in v5 format ignored `misc.readOnly`. Imports are now rejected in read-only mode.
- **GHSA-p3p4-4hfw-mmww (FTL), CVSS 3.3:** There was no lockout for 2FA codes. Login is now locked after ten invalid codes.
- **GHSA-g8j4-29cw-fhvc (FTL), CVSS 3.1:** A login during a password change could succeed with the old password.
- **GHSA-mr56-6wh4-727j (FTL), CVSS 3.1:** With `debug.api`, password hashes and salts were logged and readable by read-only app sessions.
- **GHSA-hvwr-4qf7-6223 and GHSA-g47g-4gqx-cmf6 (Web), CVSS 2.8 each:** HTML injection in the version display in the footer and in the DHCP leases table by a local user `pihole`. Web v6.6.2 escapes both outputs.

If you have enabled `debug.api` and shared logs, GHSA-6c3v-crx4-3m84 and GHSA-mr56-6wh4-727j also affect those logs. The release notes and related blog post do not include a recommendation to change passwords (as of December 20, 2026).

## Changed behavior after the update

- **Temporarily disabling blocking:** FTL v6.9.1 now retains a timed disablement only in memory. Previously, it was written to `pihole.toml`; restarting before the timer expired left blocking disabled permanently. A restart now ends the disablement. While the timer is running, `dns.blocking.active` and `GET /api/config/dns/blocking/active` show the configured value, while `GET /api/dns/blocking` shows the actual value. Setting `active = true` takes effect only after the timer expires.
- **DNS cache:** Disabling blocking no longer clears the DNS cache; enabling it still does.
- **SysV installations:** Without systemd or OpenRC, FTL does not start if a required capability cannot be granted. The service reports which capabilities are missing.
- **`pihole -up`, `pihole -r`, and uninstallation:** The Web Interface directory must be a root-owned checkout, otherwise the commands refuse to run. Pi-hole scripts are also installed with root as owner.
- **Docker:** The weekly Gravity job runs as `pihole` instead of root. New volumes receive the default adlist in the Gravity database.

After updating, check scripts or integrations that temporarily disable blocking through the API and evaluate `dns.blocking.active`: `GET /api/dns/blocking` is authoritative for the actual state. On SysV installations, check after the update whether FTL has started.

## DNS and other fixes in FTL v6.9.1

The embedded dnsmasq is now at v2.93+73 and includes fixes from upstream branch `master` for DNSSEC validation and out-of-bounds memory access. FTL now answers regex matches with `;reply=CNAME` using `NOERROR`. Queries to be discarded are also discarded over TCP, and duplicate queries receive the response again. FTL now checks every domain in a CNAME chain from the cache. List entries with a trailing dot were previously counted as valid but never applied; they now take effect. Further fixes address counting errors for duplicate queries and upstream block pages answered from the cache, as well as reused IDs for domains and clients with `database.DBimport = false`.

With the web server, listening ports no longer reach forked TCP workers, and a stopped web server without a port no longer hangs. `GET /api/config` and `PATCH` responses could read a value that a simultaneous change had already released. WAL recovery after an unclean shutdown no longer appears as an error in the log. Apart from the dnsmasq update, the release notes mention no DHCP changes.

## Changes in Core v6.7 and the Docker image

Core v6.7 prevents concurrent runs of `pihole -g`, fixes backup restoration, and adopts list changes made during a Gravity run. `pihole status` now queries the blocking status from FTL, and `pihole tail` handles log paths containing spaces. Cron jobs for user `pihole` also run with cronie because the cron file sets `HOME=/`. Migration code for Gravity databases predating v5 has been removed.

The Docker image is based on Alpine 3.25.1 and creates SBOM attestations with BuildKit during the build.

## Recommended approach

Update to Docker image 2026.12.0 or, for bare-metal installations, to FTL v6.9.1, Core v6.7, and Web v6.6.2. The vendor identifies the update as the most important measure because four vulnerabilities are exploitable without authentication. If Pi-hole's Web Interface is accessible from the internet or untrusted networks, GHSA-x9cg-8x46-m9cp affects you directly. Create a backup first using Teleporter (Settings, Teleporter in the Web Interface, or `pihole-FTL --teleporter`) and read the changelogs, as recommended by the vendor. Update bare-metal installations with `pihole -up`; the Web Interface directory must be a root-owned checkout. According to the documentation, `pihole -up` and `pihole -r` are disabled in the container; replace the image there and retain the volumes. With Docker Compose, run the following commands in the directory of the `docker-compose.yml` according to the documentation:

```bash
docker compose pull
docker compose down
docker compose up -d
```

For installations using `docker run`, the documentation specifies `docker pull pihole/pihole:latest`, followed by `docker stop pihole` and `docker rm pihole`, and a new `docker run` with the previous arguments. Neither the release notes nor the blog post mention known issues or support periods; the article on 2026.11.0 likewise contained no open items (as of December 20, 2026).

## Sources

1.  [GitHub: pi-hole/docker-pi-hole Release 2026.12.0](https://github.com/pi-hole/docker-pi-hole/releases/tag/2026.12.0): Release notes for the Docker image with component versions, Docker changes, and a list of the 21 advisories.

2.  [GitHub: pi-hole/FTL Release v6.9.1](https://github.com/pi-hole/FTL/releases/tag/v6.9.1): twelve advisories, behavior changes when disabling blocking, dnsmasq v2.93+73, DNS and web server fixes.

3.  [GitHub: pi-hole/pi-hole Release v6.7](https://github.com/pi-hole/pi-hole/releases/tag/v6.7): six Core advisories, requirement for pihole -up, changes for SysV and Gravity.

4.  [GitHub: pi-hole/web Release v6.6.2](https://github.com/pi-hole/web/releases/tag/v6.6.2): two advisories concerning HTML injection and minor fixes.

5.  [GitHub Advisory GHSA-x9cg-8x46-m9cp](https://github.com/pi-hole/FTL/security/advisories/GHSA-x9cg-8x46-m9cp): unauthenticated FTL crash through nested JSON, CVSS 7.5, affected versions through 6.9.

6.  [GitHub Advisory GHSA-w7rx-qw93-3qff](https://github.com/pi-hole/pi-hole/security/advisories/GHSA-w7rx-qw93-3qff): git as root in a path from pihole.toml, CVSS 7.3, prerequisites.

7.  [GitHub Advisory GHSA-hpcg-cr66-qwx8](https://github.com/pi-hole/docker-pi-hole/security/advisories/GHSA-hpcg-cr66-qwx8): symlink in the Gravity job log directory in the Docker image, CVSS 7.1, bare metal not affected.

8.  [Pi-hole Blog: Pi-hole FTL v6.9.1, Core v6.7, Web v6.6.2 and Docker 2026.12.0 released](https://pi-hole.net/blog/2026/12/20/pi-hole-ftl-v6-9-1-core-v6-7-web-v6-6-2-and-docker-2026-12-0-released/): announcement with update guidance, Teleporter backup, and prioritization of unauthenticated vulnerabilities.

9.  [Pi-hole Docs: Upgrading Pi-hole in Docker](https://docs.pi-hole.net/docker/upgrading/): update commands for Docker Compose and docker run, pihole -up disabled in the container.
