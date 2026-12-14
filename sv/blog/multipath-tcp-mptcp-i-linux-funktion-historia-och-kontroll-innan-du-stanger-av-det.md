---
title: "Multipath TCP (MPTCP) under Linux: How it works, history and how to check before disabling it"
navTitle: "MPTCP under Linux"
description: "Multipath TCP distributes a TCP connection across multiple network paths. Since Go 1.24, many Go services on Linux listen via MPTCP without anyone having configured it. With CVE-2026-98432, this has become relevant. This article explains the protocol, its history and how to check whether you can disable MPTCP."
date: "2026-11-02"
kategorie: "Linux kernel"
timeToRead: "10 min read"
themen:
  - linux-kernel
  - sicherheitsluecken
produkte:
  - "linux-kernel"
  - "sicherheitsluecken"
protokolle:
  - "tcp"
  - "haertung"
hauptthema: "linux-kernel"
slug: "multipath-tcp-mptcp-i-linux-funktion-historia-och-kontroll-innan-du-stanger-av-det"
translationId: "article-1caab37cb0d7fce7"
translationOf: multipath-tcp-mptcp-erklaert
translationSourceHash: ed286b7e2e46aad3c6af5ec50235f2ec86e8c2479e47d26bc6bae91108b62236
translationModel: gpt-5.6-terra
translatedAt: 2026-12-14T03:21:09.584Z
translationReview: automatic
aktualisiert: 2026-12-13
url: https://rafaelpfister.ch/sv/blog/multipath-tcp-mptcp-i-linux-funktion-historia-och-kontroll-innan-du-stanger-av-det
---

When checking my home server for CVE-2026-98432, I discovered that several services were listening via Multipath TCP, including the Prometheus node exporter, the Pi-hole exporter and `tailscaled`, all written in Go. I had never configured this. The root exploit publicly described so far for this vulnerability requires precisely such an MPTCP listener.

In short: MPTCP has been in the official Linux kernel since kernel 5.6 and is allowed by default. Since Go 1.24, Go programs automatically open their listeners as MPTCP sockets. Whether you can disable MPTCP can be determined with two commands and a few kernel counters. On most servers, no client uses the protocol, and after it is disabled, Go automatically falls back to normal TCP.

## What Multipath TCP is

A normal TCP connection is bound to exactly one address pair: source IP and port, destination IP and port. If a smartphone switches from Wi-Fi to the mobile network, the source IP changes and the connection breaks. Multipath TCP extends TCP so that a connection can use multiple paths simultaneously or consecutively, such as Wi-Fi and mobile data.

Technically, an MPTCP connection consists of several `Subflows`. Each subflow is an ordinary TCP connection over one path as far as the network is concerned. The application sees none of this: it works with a single socket, and the kernel distributes the data across the subflows. To ensure data arrives in the correct order, MPTCP maintains its own 64-bit sequence number at connection level (Data Sequence Number), in addition to the sequence numbers of the individual subflows.

MPTCP is negotiated during the normal TCP handshake. SYN, SYN/ACK and the first ACK carry the TCP option `MP_CAPABLE` (Option Kind 30), through which both sides declare that they speak MPTCP and exchange keys. Further subflows join the connection later using the option `MP_JOIN`. If `MP_CAPABLE` is absent from the response because the peer does not know MPTCP or a middlebox removes the option, the connection continues as ordinary TCP. This fallback is part of the standard and is why MPTCP-capable servers work with all TCP clients.

Under Linux, MPTCP is opt-in per socket: an application must explicitly create the socket with protocol `IPPROTO_MPTCP` (value 262). A program that does not do this continues to use normal TCP, even when MPTCP is active in the kernel.

## The history

MPTCP originated at universities and entered large-scale operation through Apple. The Linux implementation remained outside the official kernel for more than a decade before being adopted in a new form.

| Time | Event |
|---|---|
| from around 2009 | Researchers at the Université catholique de Louvain (UCLouvain) develop the first Linux implementation as its own kernel branch (multipath-tcp.org). |
| March 2011 | RFC 6182 describes the architecture of Multipath TCP (Informational). |
| January 2013 | RFC 6824 specifies MPTCP Version 0 as an experimental protocol. |
| September 2013 | iOS 7 is released with MPTCP, the first large-scale commercial deployment. Apple uses MPTCP for Siri, among other things. |
| June 2015 | KT (Korea Telecom) launches a commercial service that combines Wi-Fi and LTE via MPTCP and enables smartphones to reach up to 1 Gbit/s; presented at IETF 93. |
| 2017 | iOS 11 opens MPTCP to app developers through `URLSession` (`multipathServiceType`). |
| March 2020 | RFC 8684 defines MPTCP Version 1 as a Proposed Standard and replaces RFC 6824. |
| 29 March 2020 | Linux 5.6 is released with initial MPTCP support in the official kernel, rewritten and only for Version 1. Additional subflows were added in subsequent versions. |
| 2020 | In Release 16, 3GPP specifies ATSSS (Access Traffic Steering, Switching, Splitting) for 5G; MPTCP distributes traffic there across mobile data and Wi-Fi. |
| August 2023 | Go 1.21 introduces `SetMultipathTCP` for dialers and listeners, disabled by default. |
| February 2025 | Go 1.24 enables MPTCP for listeners by default (`ListenConfig`), while dialers remain on TCP. |
| October 2026 | CVE-2026-98432: use-after-free in the IPv4 TCP code; the demonstrated root exploit requires an MPTCP listener. |

The UCLouvain out-of-tree branch supported Versions 0 and 1. The official kernel knows only Version 1; the project now recommends this implementation exclusively.

## Why MPTCP is active on many servers

Two defaults coincide. The kernel allows MPTCP sockets by default: the sysctl setting `net.mptcp.enabled` is set to `1`. And Go programs from version 1.24 create every listener as an MPTCP socket if the kernel permits it. Go services such as Prometheus exporters or Tailscale therefore listen via MPTCP as soon as they are built with Go 1.24 or later.

For normal clients, this changes nothing: they do not send `MP_CAPABLE`, and the connection runs as TCP. However, the additional attack surface arises on the server side because every client that includes `MP_CAPABLE` reaches the MPTCP code in the kernel.

## CVE-2026-98432

CVE-2026-98432 is a use-after-free when establishing IPv4 TCP connections with IP options (CVSS 3.1: 9.8). According to the CVE entry, Linux from version 4.4 is affected. The flaw itself affects every TCP listener, not only MPTCP. However, so far only a chain through an MPTCP listener has been demonstrated for exploitation up to root privileges; according to lilting.ch, Anthropic demonstrated it in a laboratory environment on 27 October 2026. Whether root privileges can also be reached without MPTCP remains open.

Upstream, the flaw is fixed in the stable kernels 5.10.272, 5.15.223, 6.1.190, 6.6.159, 6.12.113, 6.18.56 and 7.2.10 as well as in mainline 7.3 (commit “ipv4: free inet_opt and ireq_opt after an RCU grace period"). Ubuntu now provides the fixes for the LTS versions 22.04, 24.04 and 26.04: in `linux` 5.15.0-203.213, 6.8.0-149.149 and 7.0.0-43.43 respectively. Distributions backport fixes; the relevant version is therefore the package version from the distribution advisory, not the kernel major version.

Disabling MPTCP removes the prerequisite for the demonstrated exploit. The vulnerability in the IPv4 TCP code remains until the updated kernel is installed and booted.

## Checking whether MPTCP is active and used

### 1. Does the kernel allow MPTCP?

```bash
sysctl net.mptcp.enabled
```

`1` means applications may create MPTCP sockets. If `sysctl` reports that the key is unknown, MPTCP is not compiled into the kernel and is unavailable on this host.

### 2. Which services listen via MPTCP?

```bash
sudo ss -Mlnp
```

<details class="options-details">
<summary>Explanation of options</summary>

| Option | Effect |
|---|---|
| `-M` | show only MPTCP sockets |
| `-l` | show only listening sockets (listeners) |
| `-n` | show addresses and ports numerically, without name resolution |
| `-p` | show the process for the socket; requires root privileges for processes belonging to other users |

</details>

Every line is an MPTCP listener. The same port also appears with `ss -tln` as a TCP listener; this is normal because the kernel internally maintains a TCP socket for every MPTCP listener. The process names show which programs are affected. They are generally Go programs.

### 3. Has any client ever used MPTCP?

The kernel counts MPTCP handshakes since the last startup. The relevant counters are:

```bash
nstat -asz |
  grep -E 'MPTcpExt(MPCapable|MPCurrEstab)'
```

<details class="options-details">
<summary>Explanation of options</summary>

| Option | Effect |
|---|---|
| `-a` | show absolute values since system startup instead of the difference since the last invocation |
| `-s` | do not update the history file of `nstat` |
| `-z` | also output counters with a value of 0 |

</details>

| Counter | Meaning |
|---|---|
| `MPTcpExtMPCapableSYNRX` | incoming SYN with `MP_CAPABLE` at an MPTCP listener |
| `MPTcpExtMPCapableACKRX` | incoming MPTCP connections whose handshake was completed |
| `MPTcpExtMPCapableSYNTX` | outgoing SYN with `MP_CAPABLE`, i.e. connections this host wanted to establish via MPTCP |
| `MPTcpExtMPCapableSYNACKRX` | outgoing connections where the peer confirmed MPTCP |
| `MPTcpExtMPCapableFallbackACK` | connections that fell back to TCP on the server side during the handshake |
| `MPTcpExtMPCapableFallbackSYNACK` | connections that fell back on the client side |
| `MPTcpExtMPCurrEstab` | currently established MPTCP connections |

If `MPCapableSYNRX` and `MPCapableACKRX` are 0 after a representative uptime, no client has used MPTCP. If `MPCapableSYNTX` is greater than 0, an application on the host itself establishes outgoing MPTCP connections; you should identify that application before disabling it. `ss -Mani` shows existing MPTCP connections with details of their subflows.

The counters apply since the last reboot. A server that was booted only an hour ago therefore provides no reliable result. The kernel also counts per network namespace, more on this in the next section.

### 4. Check containers separately

`net.mptcp.enabled` applies per network namespace. Every container with its own network (Docker bridge, Podman, Kubernetes pods) has its own value, and a new namespace starts with the default value `1`, independently of the setting on the host. On my home server, after disabling it on the host, all bridge containers were still set to `1`; only containers with `network_mode: host` inherited `0`.

```bash
for c in $(docker ps -q); do
  pid=$(docker inspect -f '{{.State.Pid}}' "$c")
  name=$(docker inspect -f '{{.Name}}' "$c")
  echo "$name $(sudo nsenter -t "$pid" -n sysctl -n net.mptcp.enabled)"
done
```

<details class="options-details">
<summary>Explanation of options</summary>

| Option | Effect |
|---|---|
| `docker ps -q` | IDs of all running containers |
| `docker inspect -f '{{.State.Pid}}'` | PID of the main process in the container, through which `nsenter` finds the namespace |
| `nsenter -t <pid>` | enter the namespaces of the specified process |
| `-n` | enter only the network namespace; filesystem and tools remain those of the host |
| `sysctl -n` | output only the value, without the key name |

</details>

`nsenter` has the advantage that neither `sysctl` nor `cat` must be present in the container; many images (distroless, scratch) contain no shell. In the same way, `ss -Mln` and the `nstat` counters can be queried in a container's namespace.

## When you can disable MPTCP

Disabling it is unproblematic if the counters from step 3 show no MPTCP use on the host and in containers. Listening Go programs lose nothing as a result: Go tries the MPTCP socket, receives an error from the kernel and silently creates a TCP socket. Other programs that explicitly request `IPPROTO_MPTCP` receive the error `ENOPROTOOPT`. Whether they then fall back to TCP or stop depends on the software; test such services after the change.

Caution is advisable in these cases:

- **Hybrid access and link aggregation:** Routers or proxies that combine DSL, fibre and mobile data via MPTCP (such as OpenMPTCProuter or provider hybrid-access gateways) depend on MPTCP.
- **Servers for mobile apps:** Your own iOS app with `multipathServiceType` benefits during network changes only if the server speaks MPTCP. The counters `MPCapableACKRX` show whether such clients are present.
- **Outgoing MPTCP:** Programs started with `mptcpize` or running in Go with `GODEBUG=multipathtcp=1` or `3` establish outgoing MPTCP connections. This is indicated by `MPCapableSYNTX` greater than 0.

## Disabling MPTCP

There are three options, depending on the desired scope.

### For the entire host

```bash
echo "net.mptcp.enabled = 0" |
  sudo tee /etc/sysctl.d/99-no-mptcp.conf
sudo sysctl --system
```

<details class="options-details">
<summary>Explanation of options</summary>

| Option | Effect |
|---|---|
| `/etc/sysctl.d/99-no-mptcp.conf` | configuration file read at boot; the setting persists across reboots |
| `sysctl --system` | reload all files under `/etc/sysctl.d/` and the other standard paths, and apply them immediately |

</details>

The setting only prevents the creation of new MPTCP sockets. Already open listeners remain MPTCP sockets until the service restarts. Restarting the host is the simplest option; afterward, `ss -Mln` must return an empty list.

### For containers

In containers with their own network, set the value per container. Docker allows sysctls in the `net.*` area as long as the container does not use the host network:

```yaml
services:
  app:
    sysctls:
      net.mptcp.enabled: 0
```

For direct invocation, this corresponds to `docker run --sysctl net.mptcp.enabled=0 …`. The change takes effect the next time the container is recreated (`docker compose up -d`).

### Only for individual Go programs

Instead of disabling MPTCP in the kernel, the Go default behaviour can be reset for each service. The environment variable `GODEBUG=multipathtcp=0` disables MPTCP for listeners and dialers. For a systemd service, this is done through a drop-in:

```bash
sudo systemctl edit node_exporter
```

```ini
[Service]
Environment=GODEBUG=multipathtcp=0
```

If the service already sets a `GODEBUG` variable, the entries are combined in one variable separated by commas. This option works only for Go programs and only if the code does not call `SetMultipathTCP` itself; an explicit call in the program takes precedence over `GODEBUG`. For your own Go projects, the same setting is available as `godebug multipathtcp=0` in `go.mod` or as `//go:debug multipathtcp=0` in the main package.

## Verification after the change

```bash
sysctl net.mptcp.enabled
ss -Mln
```

Expected are `0` and no line below the table header of `ss`. The services then continue listening on the same ports, visible with `ss -tln`. You can undo the change by deleting the file under `/etc/sysctl.d/` and restarting the host.

## Change log

- **13 December 2026:** Added: Ubuntu provides fix packages for CVE-2026-98432 for 22.04, 24.04 and 26.04. Corrected: The previous note about Ubuntu fixes still pending is no longer current.

## Källor

1.  [RFC 8684: TCP Extensions for Multipath Operation with Multiple Addresses](https://datatracker.ietf.org/doc/html/rfc8684): Specification of MPTCP Version 1 (March 2020), including subflows, `MP_CAPABLE`, Data Sequence Number and fallback.

2.  [RFC 6824](https://datatracker.ietf.org/doc/rfc6824/): MPTCP Version 0, experimental (January 2013), replaced by RFC 8684.

3.  [RFC 6182: Architectural Guidelines for Multipath TCP Development](https://datatracker.ietf.org/doc/rfc6182/): Architecture document from March 2011.

4.  [Linux Kernel Documentation: Multipath TCP](https://docs.kernel.org/networking/mptcp.html): Opt-in via `IPPROTO_MPTCP`, error codes when creating sockets, path manager.

5.  [Linux Kernel Documentation: MPTCP Sysfs variables](https://docs.kernel.org/networking/mptcp-sysctl.html): Meaning and default value of `net.mptcp.enabled` and the other MPTCP sysctls.

6.  [mptcp.dev](https://www.mptcp.dev/): Upstream project website with FAQ, debugging guide (`ss -Mani`, `nstat`) and notes on macOS and iOS.

7.  [KernelNewbies: Linux 5.6](https://kernelnewbies.org/Linux_5.6): Release overview with the first MPTCP support in the official kernel.

8.  [Go 1.21 Release Notes](https://go.dev/doc/go1.21): Introduction of MPTCP support in the `net` package, disabled by default, with silent fallback to TCP.

9.  [Go 1.24 Release Notes](https://go.dev/doc/go1.24): MPTCP enabled by default for `ListenConfig` on Linux.

10.  [Go: GODEBUG settings](https://go.dev/doc/godebug): Values 0 to 3 of `multipathtcp` as well as `godebug` in `go.mod` and `//go:debug`.

11.  [Wikipedia: Multipath TCP](https://en.wikipedia.org/wiki/Multipath_TCP): Overview of implementations and deployments (UCLouvain, Apple, KT, 3GPP ATSSS).

12.  [Ubuntu Security: CVE-2026-98432](https://ubuntu.com/security/CVE-2026-98432): Status of Ubuntu kernels by release and fix packages.

13.  [Anthropic: Discovering and exploiting vulnerabilities in critical, real-world software with Claude](https://www.anthropic.com/research/discovering-vulnerabilities-with-claude): Documentation of the demonstrated root exploit against an MPTCP listener.

14.  [lilting.ch: CVE-2026-98432 Linux TCP Use-After-Free](https://lilting.ch/en/articles/linux-ipv4-tcp-options-uaf-mptcp-rce): Assessment of exploitability, the role of MPTCP and fixed stable-kernel versions.
