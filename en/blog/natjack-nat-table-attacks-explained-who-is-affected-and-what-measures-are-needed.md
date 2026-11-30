---
title: "NatJack: NAT Table Attacks Explained, Who Is Affected, and What Measures Are Needed"
navTitle: "NatJack explained"
description: "NatJack is a new class of attacks against NAT devices: An attacker behind the same router, firewall, or Docker bridge can hijack other TCP connections, intercept DNS responses, or disable NAT. How the attack works, which products are affected, when measures are needed, and which ones work."
date: "2026-10-28"
kategorie: "Security vulnerabilities"
timeToRead: "10 min read"
themen:
  - sicherheitsluecken
produkte:
  - "sicherheitsluecken"
protokolle:
  - "tcp"
  - "dns"
  - "container"
  - "haertung"
hauptthema: "sicherheitsluecken"
slug: "natjack-nat-table-attacks-explained-who-is-affected-and-what-measures-are-needed"
translationId: "article-223ba44d60e8cbc8"
translationOf: natjack-nat-tabellen-angriff
translationSourceHash: 442b087cb1a3d4a997d34be5509df356b0990b07821608a4440f4c5a532125a1
translationModel: gpt-5.6-terra
translatedAt: 2026-11-29T01:41:55.441Z
translationReview: automatic
aktualisiert: 2026-11-29
url: https://rafaelpfister.ch/en/blog/natjack-nat-table-attacks-explained-who-is-affected-and-what-measures-are-needed
---

# NatJack: NAT Table Attacks Explained, Who Is Affected, and What Measures Are Needed

NatJack is a class of attacks against devices that perform Network Address Translation (NAT): routers, firewalls, hypervisor networks, container bridges, and cloud NAT gateways. An attacker behind the same NAT device as their victim manipulates its NAT table so that responses from the internet no longer reach the victim but instead reach the attacker. This makes it possible to hijack existing TCP connections, intercept and forge DNS responses, or block the NAT device for all other users. The research was published by Malcolm Stagg (SODIUM-24, LLC) on August 6, 2026, at Black Hat USA, coordinated through CERT/CC (VU#268870) with 13 vendors. In 23 tested products, 95 individual findings were reported; according to the white paper, every tested device with NAT was vulnerable to at least some of the attacks.

In short: No action is required for a home network containing only your own devices. Measures are necessary where external or untrusted users and workloads use the same NAT device as your production systems: guest Wi-Fi on the corporate firewall, Docker and Kubernetes hosts with third-party images, test VMs in the NAT network of a Hyper-V host, hosting and co-working environments. The most effective measure is encryption (TLS internally as well, secured DNS); the second most effective is separating trust zones onto separate NAT devices.

<div class="notfall-hinweis">
<p class="notfall-hinweis__titel">Support with assessment</p>
<p>If you would like to check whether your firewall, container, or hypervisor environment is affected, please use the <a href="https://adeptio.ch/en">contact form on adeptio.ch</a>.</p>
</div>

## What a NAT Table Does

Behind a NAT device, devices have private RFC 1918 addresses, such as `10.0.10.21`. When a device establishes an outbound connection, the NAT device replaces the source address and port with its external address and an external port, and stores the mapping in the NAT table. When the server's response returns, the device looks up which internal device it belongs to in the table. On Linux, Netfilter handles this using its connection tracking `conntrack`; most off-the-shelf routers, OpenWRT, Docker, and Kubernetes use this code.

NAT was originally a temporary solution to IPv4 address scarcity, not a security boundary. In practice, however, it has become one: At Layer 2, VLANs, port isolation, Dynamic ARP Inspection, and vSwitch isolation cleanly separate devices from one another, and ARP spoofing is now rarely possible in well-maintained networks. At Layer 3/4, however, the separated networks often converge again in the same NAT device. This is precisely where NatJack comes in.

![Shared NAT device with two separate VLANs: the victim's NAT entry is replaced by an attacker entry, after which target server responses go to the attacker](../images/natjack-nat-tabellen-angriff/geteiltes-nat.svg)

## How the Attack Works

All NatJack variants follow the same pattern: The attacker causes the NAT device to remove the victim's table entry and immediately creates their own entry with the same external parameters. The NAT device then forwards the server's next response to the attacker. Neither the server nor the victim receives an error message.

This is made possible by behaviors designed for a cooperative network, where they are useful:

- **Loose mode:** By default, Netfilter also adds TCP connections to the table whose handshake it has not seen. This is intended to preserve connections after a router reboot or path change, but it also permits entries to be created without a valid connection setup.
- **Lenient validation of reset packets:** The NAT device checks sequence numbers less strictly than the endpoints themselves so that it does not discard valid packets. Packets an endpoint would ignore may still be treated by the NAT device as the end of a connection.
- **Port Preservation and Endpoint-Independent Mapping:** Where possible, Netfilter uses the internal port as the external port and reuses an assigned mapping for all destinations. Its behavior in port conflicts can reveal which ports other devices are currently using.
- **Finite table:** When the table is full, Netfilter randomly discards entries that have not yet been confirmed, such as open DNS queries. Confirmed connections remain for up to five days.

For most variants, the attacker must be able to send packets with a spoofed source address. If the attacker and victim are in the same subnet, a device or container with raw-socket privileges (`NET_RAW`) is sufficient. The upstream variant also works across subnet and VLAN boundaries; for this, the attacker additionally needs their own server on the internet that can send packets with a spoofed source address. The white paper describes the packet sequences and proof-of-concept code; the announced technical report with the test framework has not yet been published.

## The Five Vulnerabilities at a Glance

The white paper describes five vulnerabilities. The ratings are typical values; they vary by product.

| Vulnerability | Impact | CVSS 3.1 (typical) |
|---|---|---|
| Denial of Service | The attacker fills the NAT table with confirmed entries. No other device can establish new connections, for up to five days with Netfilter or until reboot. | 7.4 (High) |
| Port and IP disclosure | The attacker detects that another device is connected to a specific server and determines its port and internal address. This primarily serves as a preliminary step for the other attacks. | 4.7 (Medium) |
| DNS hijacking over UDP | With a certain probability, the attacker intercepts the DNS response for another device and sends a forged response, for example with the address of their own server. | 10.0 (Critical) |
| TCP hijacking (downstream) | The attacker hijacks an existing TCP connection of a device in the same subnet, reads the server's responses, and sends data in the victim's name. | 9.6 (Critical) |
| TCP hijacking (upstream) | As above, but across subnet and VLAN boundaries with the help of an external attacker-controlled server. | 10.0 (Critical) |

All protocols without strong encryption are affected: HTTP, DNS over UDP, Telnet-based management protocols, and mail protocols such as SMTP and IMAP when they run without TLS. With a TLS connection, the attacker can interrupt the connection, but cannot obtain readable data or inject anything. The white paper also notes that attack packets can be sent with a reduced TTL so that they reach the NAT device but do not travel any further into the network. This makes detection more difficult.

Compared with ARP spoofing, NatJack has a similar effect but bypasses established Layer 2 protection mechanisms. Earlier work by Yang et al. (CVE-2023-30305 through CVE-2023-30314) showed TCP hijacking through NAT tables in Wi-Fi routers with insecure non-standard options; NatJack works in the default configuration.

## Who Is Affected

According to the white paper, virtually all Linux-based routers are vulnerable, as are systems with entirely different code bases. The following overview summarizes the status of the patch matrix on natjack.io (last updated August 19, 2026).

| Area | Products | Status |
|---|---|---|
| Linux / Netfilter | Linux kernel, OpenWRT, DD-WRT, almost all Linux-based routers | Partial fix with CVE-2026-63913 starting with Linux 7.1 and in stable version 6.6.142.1; increases the effort required but does not provide complete protection. OpenWRT and DD-WRT need the Netfilter changes. |
| BSD | FreeBSD pf, OpenBSD pf | Significantly mitigated in FreeBSD starting with 15.0.0 by a change from OpenBSD; older versions are affected. OpenBSD has been significantly better protected since 2016. |
| Windows | Windows NAT (Hyper-V vSwitch with NAT) | CVE-2026-56181 (July 2026) and CVE-2026-56179 (August 2026), both rated moderate. The mitigation for CVE-2026-56179 is disabled by default and enabled through the Registry. Windows Internet Connection Sharing is under review. |
| Network devices | Cisco Firepower and Meraki, NETGEAR Nighthawk, Google Nest WiFi Pro, SpaceX Starlink, Amazon eero | Depending on the vendor, partial protection, configuration recommendations, or no update. eeroOS 7.16.1 enforces stricter connection-state validation; randomized NAT port assignment can also be enabled and defaults to “Direct.” |
| Hotspots | iOS Personal Hotspot, macOS Internet Sharing, Android hotspot | affected |
| Virtualization and containers | Hyper-V, KVM/QEMU, Apple Virtualization Framework, Docker (Bridge), FreeBSD Jails, GKE, MicroK8s with Calico or Flannel, Azure AKS | affected; protection primarily through configuration (see below) |
| Cloud | AWS NAT Gateway and NLB, Google Cloud NAT, Cloud Run, Azure Firewall, Azure NAT Gateway, Azure Functions | AWS has hardened its service-side infrastructure; customers do not need to do anything. AWS Lambda is protected because it lacks `NET_RAW`. Check natjack.io for the status of the remaining services. |

## Are Measures Necessary?

The decisive factor is who sits behind the same NAT device; whether your router model is on the list is secondary. Every variant requires that the attacker already controls a device, VM, or container behind the NAT. Where these are only your own trusted devices, an attacker with that access would already have easier options. Accordingly, the white paper states that most home users are not seriously affected, while the impact is considerably more severe for businesses and service providers.

![Three levels: no urgent need for action with only your own devices, review and harden with separate guest networks on the same firewall, measures necessary with external users or workloads on the same NAT](../images/natjack-nat-tabellen-angriff/massnahmen-noetig.svg)

For Swiss SMBs, the middle level is the most common case: Guest Wi-Fi is separated by VLAN but reaches the internet through the same firewall as the corporate network. VLAN separation prevents ARP spoofing and direct access, but both networks still share the NAT table. For the downstream variant, the attacker would need to be in the same subnet as their victim; the upstream variant works across the VLAN boundary, but is more complex and requires an external server. Measures are clearly necessary where outsiders are on the same subnet (hotel, medical practice, or school Wi-Fi without client isolation) and on container and Kubernetes hosts where workloads of different trust levels run. A compromised npm or PyPI package in a container is enough as a starting point there.

For mail services, it is worth taking a targeted look at internal connections without TLS: scanners, line-of-business applications, and monitoring systems that deliver unencrypted to an internal relay over port 25, as well as IMAP without TLS. The article [Sending mail through a relay: Checking TLS and authentication](/blog/mail-relay-tls-authentisierung-pruefen) explains how to check TLS and authentication at the relay.

## Measures

The white paper's recommendations can be organized into five layers. They differ in which vulnerabilities they help address.

![Five protection layers: encryption, trust-zone separation, anti-spoofing, NAT hardening, and monitoring, each with its effect on hijacking, port disclosure, and denial of service](../images/natjack-nat-tabellen-angriff/schutzschichten.svg)

### Encryption

TLS on all connections, including between internal systems, makes hijacked TCP connections worthless: The attacker can terminate them, but can neither eavesdrop nor inject data. For DNS, the white paper recommends DNSSEC against forged responses and DNS over HTTPS or DNS over TLS against interception. Encryption does not help against port disclosure or Denial of Service.

### Separating Trust Zones

Run untrusted devices and workloads in their own subnets and VLANs, with L3/L4 ACLs that prevent any access to trusted hosts. A separate NAT device or separate external address per trust zone is more effective, because without a shared NAT table there is no basis for any of the variants. In the cloud, this means not operating trusted and external workloads behind the same NAT Gateway and using dedicated rather than shared IP addresses for serverless services. In Kubernetes, untrusted pods run on their own nodes.

### Anti-Spoofing

Enable IP Source Guard or a comparable feature on the switch or access point, and uRPF (Reverse Path Filtering) on the router, so clients can send only with their own address. In containers, removing the `NET_RAW` capability prevents a compromised process from generating spoofed packets. Docker grants this capability by default.

```bash
docker run --cap-drop=NET_RAW --user 1000:1000 example/app:1.4
```

<details class="options-details">
<summary>Options explained</summary>

| Option | Effect |
|---|---|
| `run` | Starts a new container from an image |
| `--cap-drop=NET_RAW` | Removes the container's permission to use raw sockets; spoofed IP packets can no longer be generated |
| `--user 1000:1000` | Runs the process with user and group ID 1000 instead of as root |
| `example/app:1.4` | Container image and tag (example) |

</details>

`ping` requires `NET_RAW` in some images; on current kernels, it usually also works without it through unprivileged ICMP sockets. In Kubernetes, this is handled by the container's `securityContext`:

```yaml
securityContext:
  runAsNonRoot: true
  allowPrivilegeEscalation: false
  capabilities:
    drop:
      - NET_RAW
```

<details class="options-details">
<summary>Options explained</summary>

| Option | Effect |
|---|---|
| `runAsNonRoot: true` | Kubernetes does not start the container if it would run as root |
| `allowPrivilegeEscalation: false` | Prevents the process from gaining additional privileges, for example through setuid programs |
| `capabilities.drop: [NET_RAW]` | Removes the raw-socket capability, like `--cap-drop=NET_RAW` in Docker |

</details>

The Pod Security Standard `restricted` requires containers to drop all capabilities (`drop: [ALL]`), thereby covering `NET_RAW`.

### NAT Hardening

Install available updates: kernel or firmware with the Netfilter fix, the July and August 2026 Windows updates on Hyper-V hosts with a NAT network, and FreeBSD 15.0.0 or later. Whether your distribution's kernel includes the fix for CVE-2026-63913 is listed in the kernel package changelog.

On Linux routers and container hosts, loose mode can also be disabled. Netfilter will then add only TCP connections with a complete handshake to the table.

```bash
sysctl net.netfilter.nf_conntrack_tcp_loose
sudo sysctl -w net.netfilter.nf_conntrack_tcp_loose=0
echo "net.netfilter.nf_conntrack_tcp_loose = 0" | sudo tee /etc/sysctl.d/90-natjack.conf
```

<details class="options-details">
<summary>Options explained</summary>

| Option | Effect |
|---|---|
| `sysctl <schlüssel>` | Displays the current value; `1` means loose mode is active (default) |
| `-w` | Writes the value immediately to the running kernel, without a reboot |
| `nf_conntrack_tcp_loose=0` | Disables accepting connections without an observed handshake |
| `tee /etc/sysctl.d/90-natjack.conf` | Saves the setting permanently so it persists after a reboot |

</details>

Loose mode exists for a reason: After a router reboot or a failover in a cluster with `conntrackd`, existing connections terminate without it. Review this before making the change, especially with highly available firewalls. The white paper explicitly notes that several measures involve trade-offs between security, availability, and protocol compatibility.

Additional settings, where your product offers them:

- **Connection limit per client:** The white paper recommends an upper limit of around 10,000 simultaneous connections per client. On pf-based firewalls such as OPNsense and pfSense, the setting is in the advanced options of the firewall rule (pf: `max-src-states`).
- **Disable Port Preservation and Endpoint-Independent Mapping:** Makes port discovery more difficult. With pf, a NAT rule without `static-port` randomly replaces the source port. Note that some VoIP and peer-to-peer applications rely on fixed mappings.
- **ISN randomization:** In pf, use `modulate state` instead of `keep state`. You should avoid rules with `flags any` because they permit connections without a valid handshake.

### Monitoring

The white paper lists several signs of attack attempts: a full or nearly full NAT table, packet floods from a client across a large range of source ports, the same IP address on two MAC addresses or one MAC address with multiple IP addresses, floods of RST packets with varying sequence numbers, sequence numbers far outside the TCP window, and packets with a conspicuously low TTL. On Linux, table utilization is shown by comparing two values:

```bash
cat /proc/sys/net/netfilter/nf_conntrack_count /proc/sys/net/netfilter/nf_conntrack_max
```

<details class="options-details">
<summary>Options explained</summary>

| Option | Effect |
|---|---|
| `nf_conntrack_count` | Number of entries currently in use in the table |
| `nf_conntrack_max` | Maximum table size; depends on available memory (262,144 entries with 4 GB or more) |

</details>

If the first value is consistently close to the second, this warrants investigation regardless of NatJack. Many firewalls show the same metric as “State Table” or “Sessions” in the dashboard and can alert at a threshold.

## Assessment

NatJack exploits assumptions that have existed in NAT implementations for decades, not a single programming error. This is why there is no patch that fully eliminates the attack class: Linux and Windows have raised the bar, AWS has made service-side improvements, and many devices remain without an update. Sustainable measures lie in your own architecture: encrypted protocols even on the internal network, and no shared NAT device for systems to which you assign different levels of trust. Those who have implemented both can address NatJack through their normal patch cycle.

## Change Log

- **November 29, 2026:** Added: CVE-2026-63913 is included not only in Linux 7.1 but also in stable version 6.6.142.1. Clarified: eeroOS 7.16.1 enforces stricter connection-state validation; randomized NAT port assignment is optional.

## Sources

1.  [NatJack (natjack.io)](https://natjack.io/): Researcher's project page with patch matrix by product, CVE list, and recommendations; matrix status as of August 19, 2026.

2.  [NatJack White Paper 1.0 (PDF)](https://natjack.io/natjack_white_paper_1.0.pdf): Malcolm Stagg, SODIUM-24, LLC, August 2026; technical description of the five vulnerabilities, CVSS ratings, mitigations, and indicators.

3.  [Black Hat USA 2026: Breaking Trust Boundaries](https://blackhat.com/us-26/briefings/schedule/#breaking-trust-boundaries-exploiting-design-assumptions-in-network-infrastructure-53311): Presentation from August 6, 2026, through which the attack class became public.

4.  [Microsoft: CVE-2026-56181](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-56181): Windows NAT, downstream variant with Hyper-V; July 2026 update.

5.  [Microsoft: CVE-2026-56179](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-56179): Windows NAT, upstream variant with Hyper-V; August 2026 update, mitigation must be enabled through the Registry.

6.  [Linux kernel: Netfilter commit for CVE-2026-63913](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/net/netfilter/nf_conntrack_proto_tcp.c?id=2bb6d82b586ea5a4cb73bbdd6b7432e96096bc77): Partial mitigation in Netfilter TCP tracking.

7.  [FreeBSD: pf commit](https://github.com/freebsd/freebsd-src/commit/9485d22286603ef2ac2e2009dd7dfcc6a59e2283): Change adopted from OpenBSD that makes most variants significantly more difficult in FreeBSD 15.0.0.

8.  [eero: Protecting eero customers from NatJack](https://eero.com/blog/articles/protecting-eero-customers-from-natjack): eeroOS 7.16.1 enforces stricter connection-state validation and is deployed automatically.

9.  [eero: NAT port mode](https://eero.com/support/articles/what-is-nat-port-mode): “Randomized” uses random external ports; “Direct” is the default setting.

10.  [AWS: Troubleshoot NAT gateways](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-troubleshooting.html): Notes on port utilization following service-side hardening, to which AWS refers in its statement.

11.  [Linux kernel documentation: Netfilter Conntrack Sysctl](https://docs.kernel.org/networking/nf_conntrack-sysctl.html): Description of `nf_conntrack_tcp_loose`, `nf_conntrack_max`, and the remaining Conntrack parameters.
