---
title: "Tailscale 1.104.4 through 1.106.3: SSH and Serve Fixes, Post-Quantum Handshake"
navTitle: "Tailscale 1.106.3"
description: "Tailscale 1.104.4 through 1.104.7 close four vulnerabilities in Tailscale SSH and Serve, a privilege escalation in the Windows installer, and a vulnerability in the Kubernetes Operator API server proxy. 1.106.3 protects WireGuard handshakes with ML-KEM-768 and brings the Windowed UI as a beta to Windows. Update clients to 1.106.3."
date: "2026-12-03"
kategorie: "Networking and VPN"
timeToRead: "6 min read"
themen:
  - tailscale
  - vpn-fernzugriff
produkte:
  - "tailscale"
protokolle:
  - "releases"
  - "ssh"
  - "verschluesselung"
slug: "tailscale-1-104-4-through-1-106-3-ssh-and-serve-fixes-post-quantum-handshake"
translationId: article-bf403f0f4a474256
translationOf: tailscale-1-106-3
url: https://rafaelpfister.ch/en/blog/tailscale-1-104-4-through-1-106-3-ssh-and-serve-fixes-post-quantum-handshake
translationSourceHash: 3c34d8848adfc79004104863ec1a15a507d10fc94f208b909c215973bf0fb515
translationModel: gpt-5.6-terra
translatedAt: 2026-12-03T00:31:35.748Z
translationReview: required
---

# Tailscale 1.104.4 through 1.106.3: SSH and Serve Fixes, Post-Quantum Handshake

Between October 28 and December 2, 2026, Tailscale released client versions 1.104.4, 1.104.5, 1.104.6, 1.104.7, and 1.106.3. The four patch releases in the 1.104 branch fix Security Bulletins TS-2026-014 through TS-2026-017 in Tailscale SSH and Tailscale Serve, a privilege escalation in the Windows installer, several connectivity issues, and, with Kubernetes Operator 1.104.7, Bulletin TS-2026-018. 1.106.3 is the new stable release: WireGuard handshakes between supported peers use ML-KEM-768, Windows receives the Windowed UI as a beta and new policies, and there are fixes for all platforms. The releases are relevant to all operators of Tailscale clients, especially admins using Tailscale SSH, Tailscale Serve, or the Kubernetes Operator. The article [What exactly is Tailscale, and what advantages does it offer over traditional VPN connections?](/blog/tailscale-vorteile-vpn) explains the basics of Tailscale.

## Versions at a glance

| Version | Date | Type | Key points |
|---|---|---|---|
| 1.104.4 | 10/28/2026 | Security release | TS-2026-014 through TS-2026-017 (Tailscale SSH and Serve) |
| 1.104.5 | 11/02/2026 | Patch release | Privilege escalation in the Windows .exe installer fixed, SSH and Serve fixes |
| 1.104.6 | 11/10/2026 | Patch release | Connectivity issues with idle connections, after Modern Standby (Windows), and with DNS (macOS) |
| 1.104.7 | 11/12/2026 | Patch release | Go 1.27.4 (TLS ClientHello issue with middleboxes), Kubernetes Operator fix for TS-2026-018 |
| 1.106.3 | 12/02/2026 | Stable release | ML-KEM-768 in the WireGuard handshake, Windowed UI (beta) on Windows, new policies, fixes for all platforms |

According to the changelog, 1.104.3 was released internally only; 1.106.0, 1.106.1, and 1.106.2 were release candidates exclusively for testing.

## Security fixes in 1.104.4

All four bulletins are dated October 26, 2026 and were fixed in 1.104.4. Tailscale lists neither CVE numbers nor CVSS scores or a severity on the bulletin page (as of December 3, 2026).

- **TS-2026-014, Unix socket forwarding in Tailscale SSH:** Path validation was only lexical, while operations ran as root. `ssh -L` allowed privileged connections, `ssh -R` could replace sockets, and a race condition bypassed the path allowlist. This could provide access to root-only sockets such as the Docker socket or the local API socket of `tailscaled`. Tailscale SSH is affected when access policies permit local or remote forwarding. Since 1.104.4, forwarding runs in the name of the authenticated user. As a workaround, the bulletin specifies the environment variable `TS_SSH_DISABLE_FORWARDING=1` for the `tailscaled` service, followed by a restart; Tailscale SSH remains active.
- **TS-2026-015, denial of service in Tailscale SSH:** Repeated window-change messages and appended environment variables could cause the memory usage of `tailscaled` to grow without limit, even after the connection ended. This results in an OOM kill of `tailscaled`, interrupting all connections on the node. It requires an authenticated SSH session permitted by policy.
- **TS-2026-016, Tailscale Serve with Unix backends:** TCP forwarding to Unix sockets ran as root, while symlink protection applied only when loading the configuration. According to the bulletin, the local API socket could enable a complete takeover of the node. Affected are nodes where a local operator can write Serve configurations or local users have write access to configured backend paths. Version 1.104.4 rechecks backend paths for every connection.
- **TS-2026-017, capabilities in Tailscale Serve:** A race condition involving concurrent HTTP/2 streams could cause `Tailscale-App-Capabilities` from one mount to enter requests to another mount. Serve with TLS and at least two mounts with different capability requirements on the same node is affected.

Review which nodes in the tailnet policy permit Tailscale SSH with forwarding and which nodes have Serve configured with Unix socket backends or multiple mounts. Update these nodes first.

## Windows installer and connectivity fixes in 1.104.5 and 1.104.6

According to the changelog, 1.104.5 fixes an issue in the Windows .exe installer that could lead to privilege escalation during installation. According to the vendor, existing installations do not need to be reinstalled. Tailscale does not provide a bulletin number for this issue. On all platforms, 1.104.5 fixes connection stalls in Tailscale SSH, Serve, and tsnet on networks with packet loss. SSH sessions are no longer disconnected when a check-mode grant expires, and SSH restarts no longer hang. On macOS, iOS, and tvOS, connections are more reliable when the network reports a destination as unreachable.

Version 1.104.6 fixes a rare connectivity issue with idle connections. On Windows, devices without Always On or Unattended mode reconnect correctly after waking from Modern Standby. On macOS, error handling for multiple Network Extensions has improved, a race condition in DNS configuration has been fixed, and MagicDNS no longer selects a suffix-bound resolver as the global resolver when changing networks.

## Go 1.27.4 and Kubernetes Operator in 1.104.7

Client 1.104.7 is built with Go 1.27.4. This fixes a TLS ClientHello issue in which certain middleboxes interfered with connections to the control plane. Apart from library updates, the 1.104.7 container image contains no changes.

Kubernetes Operator 1.104.7 fixes TS-2026-018 from November 12, 2026: The API server proxy identified callers using the header `X-Forwarded-For` as a fallback. A host without its own Tailscale identity that was reachable through a subnet route could therefore impersonate any node in the tailnet, including a node with cluster-admin permissions. Affected are ProxyGroups with `spec.type: kube-apiserver` or `k8s-proxy` in standalone operation if `acceptRoutes` is enabled and an ACL grant permits connections from hosts in subnets. The Operator's in-process proxy is not affected. Since 1.104.7, only the connection source address applies. If hosts from the subnets could reach the proxy, the bulletin recommends reviewing Kubernetes audit logs for unexpected identities.

## New features in 1.106.3 for all platforms

- **Post-quantum protection:** WireGuard handshakes between supported peers use ML-KEM-768 (Noise IKhfs) to protect against “store now, decrypt later” attacks.
- **Workload Identity Federation:** Automatic ID token generation is now also supported on Microsoft Azure. The new `auth-exchange-attempts` flag for `tailscale up` determines how often token exchange is attempted for Workload Identity Federation or OAuth clients.
- **Fixes:** Client logs are uploaded again after a network failure without restarting Tailscale, and `tailscale status` no longer displays irrelevant health warnings at startup.

The changelog does not specify which peers support the ML-KEM handshake (as of December 3, 2026). Based on the available information, protection applies between peers that both use a supported version; older clients in the tailnet do not benefit from it.

## Platform-specific changes in 1.106.3

### Windows

The Windowed UI is available as a beta on 64-bit devices running Windows 10 version 1903 or later when side loading is enabled, and it is installed by default on eligible devices. It can be blocked with the new `HideWindowedUI` policy. The `HiddenNetworkDevices` policy is also new on Windows. Device posture warnings and notifications appear in the Windowed UI. The tray menu applies changes to `AlwaysOn.Enabled` without restarting the client.

Among the fixes are: an error when restarting the GUI during an upgrade that could roll back the entire upgrade; failed DNS configuration when another process such as the Windows DNS Client had the hosts file open; system policies changed directly in the registry that `tailscale syspolicy reload` reported but did not enforce until the service restarted; and a client that incorrectly appeared disconnected after startup with `AlwaysOn.OverrideWithReason` active. Outbound connections, including DNS over HTTPS, start faster on devices with many routes or network interfaces.

Those deploying Tailscale by policy who do not want to introduce the Windowed UI yet can set `HideWindowedUI` before rolling out 1.106.3.

### macOS

Managed configurations from MDM now take precedence over user-writable local defaults; previously, the opposite was true. After updating, check that your MDM profiles contain the desired values. Also fixed are a startup issue caused by the “Launch Tailscale at login” setting, MagicDNS selecting a suffix-specific local resolver as the global resolver, an issue that prevented MagicSock from receiving packets, and a DNS cache that was not cleared when peers changed. Large Taildrop transfers require less memory.

### Linux

Throughput increases when Tailscale communicates with multiple peers simultaneously. `tailscale status` once again reports when a newer version is available; the same fix is also included on Windows.

### iOS and tvOS

On iOS, Tailscale can be used to sign in on a tvOS device; on tvOS, this is the default method, while the QR code and auth key remain available through the Play/Pause button. The `ExitNodesPicker=hide` policy hides the exit node picker on iOS. On the Top Shelf, tvOS shows quick actions for connecting, using, or operating as an exit node. On both platforms, the DNS cache issue when peers changed and a buffer issue that could block connections have been fixed. Background information on exit nodes is available in the article [Tailscale: Exit Node and subnet routes compared](/blog/tailscale-exit-node-subnet-routes).

### Android

Launcher shortcuts for connecting and disconnecting are available by long-pressing the app icon and can be used by automation apps. DNS resolution is more reliable when switching between Wi-Fi and mobile data. Fixes include a background crash, missing backend updates in large or heavily used tailnets, and a device list that showed devices from the previous tailnet after signing out or switching accounts.

## Known issues

The changelog lists no known issues for 1.104.4 through 1.106.3 (as of December 3, 2026). The requirements from 1.104.1 still apply: macOS 13 Ventura or later and iOS 16 or later are required. The changelog does not indicate whether 1.106.3 changes these requirements.

## Recommended approach

Update clients to 1.106.3. At minimum, version 1.104.4 should be running everywhere, as it fixes TS-2026-014 through TS-2026-017; nodes using Tailscale SSH and forwarding or Serve should take priority. Until updating, forwarding in Tailscale SSH can be disabled with `TS_SSH_DISABLE_FORWARDING=1` in the environment of `tailscaled`, as specified by TS-2026-014. Update the Kubernetes Operator to 1.104.7 or later if ProxyGroups of type `kube-apiserver` or `k8s-proxy` with `acceptRoutes` are in use, and review the audit logs. On Windows, decide before rolling out 1.106.3 whether to block the Windowed UI using `HideWindowedUI`; on macOS, verify after updating that MDM values apply as expected. The changelog and bulletins do not provide support end dates for older client versions (as of December 3, 2026).

## Sources

1.  [Tailscale: Changelog](https://tailscale.com/changelog): entries for 1.104.4, 1.104.5, 1.104.6, 1.104.7, and 1.106.3 with dates and changes for each platform, plus notes on 1.104.3 and release candidates 1.106.0 through 1.106.2.

2.  [Tailscale: Security Bulletins](https://tailscale.com/security-bulletins): TS-2026-014 through TS-2026-017 (fixed in 1.104.4) and TS-2026-018 (fixed in 1.104.7), with descriptions, requirements, and mitigations.

3.  [What exactly is Tailscale, and what advantages does it offer over traditional VPN connections?](/blog/tailscale-vorteile-vpn): Tailscale basics.

4.  [Tailscale: Exit Node and subnet routes compared](/blog/tailscale-exit-node-subnet-routes): background information on exit nodes and subnet routes.
