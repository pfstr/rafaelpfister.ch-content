---
title: "RustDesk 1.5.4: Unix IPC with peer validation, Telegram 2FA without TLS fallback, and installer without firewall rules"
navTitle: "RustDesk 1.5.4"
description: "RustDesk 1.5.4 verifies senders of IPC messages on Linux and macOS, keeps the Telegram bot token out of logs and connections without a valid certificate, and enforces keyboard permission on Android. New features include an installer parameter to prevent firewall rules and DRM capture in all Linux packages. Updating all clients is recommended."
date: "2026-12-07"
kategorie: "Remote support and assistance"
timeToRead: "6 min read"
themen:
  - fernwartung
produkte:
  - "rustdesk"
protokolle:
  - "releases"
  - "haertung"
slug: "rustdesk-1-5-4-unix-ipc-with-peer-validation-telegram-2fa-without-tls-fallback-and-installer"
translationId: article-7749e048aece8765
translationOf: rustdesk-1-5-4
url: https://rafaelpfister.ch/no/blog/rustdesk-1-5-4-unix-ipc-with-peer-validation-telegram-2fa-without-tls-fallback-and-installer
translationSourceHash: 7cdeb674e741531d9d4a541605cf6c2aeb9e07e7c34e567a0d9ea63012af02ca
translationModel: gpt-5.6-terra
translatedAt: 2026-12-07T04:25:32.850Z
translationReview: automatic
---

# RustDesk 1.5.4: Unix IPC with peer validation, Telegram 2FA without TLS fallback, and installer without firewall rules

RustDesk released version 1.5.4 of the client on 5 December 2026, nearly four weeks after 1.5.3. The release brings ten new features, two changes and 54 bug fixes. Relevant to security are verification of peer credentials for Unix IPC on Linux and macOS, handling of the Telegram bot token during two-factor authentication, enforced keyboard permission on Android, and omission of the preset address book password during Sysinfo upload. The manufacturer does not mention a CVE or Security Advisory for this (as of 7 December 2026). Also relevant to administrators are the new installer parameter `FIREWALLRULES` on Windows, DRM capture in all Linux packages, and the configurable heartbeat interval to the API server. The previous status is described in the article [RustDesk 1.5.3: Connection with approval, verified relay targets and hardened Windows IPC](/blog/rustdesk-1-5-3).

## Versions at a glance

| Version | Date | Type | Key points |
|---|---|---|---|
| 1.5.4 | 05.12.2026 | Client release | Unix IPC authentication, Telegram token without log and TLS fallback, Android keyboard permission, no address book password in Sysinfo upload, `FIREWALLRULES` for the Windows installer, DRM capture in all Linux packages, heartbeat interval, rustls 0.23.46, 54 bug fixes |

Only the Nightly build is listed on the releases page between 1.5.3 and 1.5.4. The open-source server (`rustdesk-server`) has not received a new release; the latest version remains 1.1.16 from 20 July 2026.

## Security-relevant fixes

### Unix IPC with peer credential verification (PR #17235)

On Linux and macOS, the main listener verifies the kernel's peer credentials before processing IPC messages. According to the PR, this affects configuration synchronisation as well as password and credential changes, which were previously not checked against the sender's identity. The listener now accepts only root or its own UID and, for installed versions, additionally only the expected executable. Root management commands verify the server's UID and executable before sending configuration or credentials, and service sync messages from non-root clients must match the UID and PID of the process holding the user's socket. The PR was merged on 30 November 2026.

The PR mentions the following limitations:

- If a listener still running after a package upgrade cannot resolve its own executable path, it rejects the takeover. According to the PR, the remedy is to restart the process holding the socket.
- If installed and portable copies share a UID and socket, the result depends on which copy holds the socket. Manage an installed listener using the GUI of the same installation.
- On Nix, the listener rejects peers whose executable points to a different `/nix/store` path. According to the author, an upgrade with mixed generations has not been tested.

### Telegram bot token during two-factor authentication (PR #17375)

The Telegram Bot API expects the token in the URL path. According to the PR, RustDesk previously wrote the token to the log file during every 2FA login if `api.telegram.org` was unreachable. In the event of a TLS error, the client also repeated the request while accepting invalid certificates, allowing a party on the network path to obtain the token and 2FA code. RustDesk now sends Telegram requests once via rustls with certificate verification (on desktop against the operating system's root certificates), without fallback and without the URL in error messages. Debug output masks the token fields.

Networks with TLS interception whose CA is not trusted by the operating system can therefore no longer reach Telegram; the author describes this as intentional. If you use Telegram for 2FA behind such a proxy, the interception CA must be in the system certificate store or Telegram must be excluded from interception. The PR does not mention measures for log files from older versions.

### Further fixes

- **Android keyboard permission (PR #17061):** According to the PR, mouse, touch and keyboard input from a remote party was forwarded even when keyboard permission was disabled. All three handlers now check permission first. As a behavioural change, a click from the remote party no longer wakes the screen when input is not allowed; for view-only sessions, the user must turn on the screen on the device.
- **Sysinfo upload (PR #17130):** The preset address book password is no longer sent to the API server with system information. The remaining system information continues to be transmitted.
- **Privacy Mode (PR #17090, #17333):** Fixes for initialisation and recovery after a display crash.
- **Root terminals on Linux (PR #17395):** Restricted to the active root desktop.
- **Clipboard (PR #17065, #17113):** Clipboard services start only after authorisation; a leak in clipboard responses has been fixed on Windows.
- **rustls (PR #17371):** Updated to 0.23.46.

## New features for operations and deployment

### Windows installer without firewall rules (PR #17107)

The installer supports the parameter `FIREWALLRULES`. The PR lists the following commands:

```powershell
msiexec /i RustDesk.msi /qn FIREWALLRULES=N
RustDesk.exe --silent-install FIREWALLRULES=N
```

<details class="options-details">
<summary>Explanation of options</summary>

| Option | Effect |
|---|---|
| `/i RustDesk.msi` | installs the MSI package |
| `/qn` | installation without a user interface |
| `--silent-install` | silent installation with the EXE installer |
| `FIREWALLRULES=N` | creates no firewall rules; `Y`, `y` or `1` create them, while `N`, `n` or `0` omit them |

</details>

Without a parameter, the installer uses the saved choice; otherwise, it creates the rules. Both installers save the choice in the registry, so MSI upgrades and EXE reinstallations adopt it. An uninstallation always removes the firewall rules and also deletes the saved choice; after a complete uninstallation, a new installation requires the parameter again. The option is available only on the command line. According to the PR, upgrade uninstallation of an older package can temporarily recreate the rules before the new package removes them.

### DRM capture in all Linux packages (PR #17089)

DRM/KMS capture is no longer in the separate package `rustdesk-unattended-wayland`, but is included in all Linux packages (deb, rpm, SUSE-rpm, Arch). The deb package replaces `rustdesk-unattended-wayland`. The feature is disabled by default and is activated through the option `allow-drm-capture`: in the GUI (the “Use DRM screen capture” checkbox in the Wayland section of general settings), via `sudo rustdesk --option allow-drm-capture Y` or through a policy or Custom Client.

According to the PR:

- Anyone switching from `rustdesk-unattended-wayland` will find DRM capture disabled and must enable it.
- Changing the option restarts all `--server` processes, disconnects active sessions and closes open terminal sessions.
- Any local user able to open the GUI can enable the option for the entire system. If this should not be possible, set the value through a policy or Custom Client.
- If libdrmtap cannot be loaded, for example due to an old glibc, the option and notice are hidden and capture continues via PipeWire.

### Further enhancements

- **Heartbeat interval (PR #17256):** The option `api-idle-heartbeat-interval-seconds` specifies how often an inactive device sends a heartbeat to the API server. The default is 15 seconds; 15 to 300 seconds are allowed. According to the PR, this is intended for devices with volume-based connections. A heartbeat is sent immediately when changing the API server.
- **Custom Clients (PR #16968, #17092, #17318):** Custom text for the Quit button on incoming-only clients, hiding username and password login, and hiding actions and menus in the session toolbar.
- **macOS (PR #17135):** Display of a remote camera.
- **Further:** Keyboard mode in display settings (PR #17236), Linux build for riscv64 in CI (PR #16374), resizable sidebars for the address book and accessible devices (PR #17153). The obsolete SELinux hint card has been removed (PR #17197).

## Bug fixes by platform

- **macOS:** Panic on startup, audio recording stopping when the ScreenCaptureKit stream is interrupted, ejecting the DMG during update, file URLs in the clipboard.
- **Windows:** Drive display when sorting, file sizes in file lists, Unicode in Auto-Type, navigation keys with Extended flag, update checking in the registry, notice when the service is missing, 32-bit terminal helper (ConPTY), icon sizes.
- **Linux:** Window layout after minimising, horizontal scrolling via uinput, relative mouse movement, empty X11 cursors, transparent background from Flutter 3.27, no start of `--server` while suspended, AppImage on aarch64.
- **Wayland:** Unassigned streams, portals only with DMA-BUF (e.g. niri), no selection notice when a restore token exists, discrete scroll steps.
- **Android:** Log switch, Input Service synchronisation, virtual mouse orientation, file manager above the navigation bar.
- **Further:** Language selection for Norwegian, libsodium initialisation order, error forwarding for TCP and WebSocket, delivery of the closing reason during shutdown, file comparison using modification time in whole seconds.

## Known issues

- **Rollback protection for signed updates (from 1.5.1):** Open. The 1.5.4 release notes do not mention a change.
- **Portable variant on Windows (from 1.5.1):** The 1.5.4 release notes do not mention a change.
- **Trusted Devices V2 (from 1.5.1):** The known limitations (asynchronous revocation, expiration based on the host's system clock) are not addressed in the 1.5.4 release notes.
- **Relay fallback with `--mask` (from 1.5.3):** The 1.5.4 release notes do not mention a change.
- **Pipe name pre-occupied (from 1.5.3):** The 1.5.4 release notes do not mention a change.
- **Policy responses (from 1.5.3):** Still unauthenticated. The 1.5.4 release notes do not mention a change.
- **Takeover of the Unix IPC listener (new):** Following a package upgrade, takeover can fail if the old listener cannot resolve its executable path (PR #17235). According to the review, on macOS the old listener logs a rejection although takeover succeeds.
- **Android gestures (new):** If permission is withdrawn during a swipe or drag gesture, the Input Service can, according to PR #17061, remain in the middle of the gesture.
- **DRM capture (new):** According to PR #17089, aarch64 and Arch packages, the GDM greeter and SELinux on Fedora/RHEL had not been verified at the time of merge.

## Recommended approach

Update all clients to 1.5.4. On Linux and macOS, assume that the running RustDesk process must be restarted after the package upgrade if the GUI does not connect to the listener (PR #17235). Before rollout, check whether you use Telegram 2FA behind a TLS interception proxy, whether firewall rules should be suppressed on Windows using `FIREWALLRULES=N`, and whether Linux devices have previously used `rustdesk-unattended-wayland`; DRM capture must be enabled there after the update. The open-source server does not need to be updated for this release. The release notes contain no information on support periods (as of 7 December 2026).

## Sources

1.  [GitHub: RustDesk Release 1.5.4](https://github.com/rustdesk/rustdesk/releases/tag/1.5.4): Release notes with date, new features, changes and bug fixes.

2.  [GitHub: RustDesk Releases](https://github.com/rustdesk/rustdesk/releases): Version list; only the Nightly build between 1.5.3 and 1.5.4.

3.  [GitHub: PR #17235, Unix IPC auth](https://github.com/rustdesk/rustdesk/pull/17235): Peer credential verification, compatibility and limitations.

4.  [GitHub: PR #17375, Telegram bot token](https://github.com/rustdesk/rustdesk/pull/17375): Token in logs, TLS fallback and behaviour behind TLS interception.

5.  [GitHub: PR #17061, Android keyboard permission](https://github.com/rustdesk/rustdesk/pull/17061): Permission enforcement and behavioural change.

6.  [GitHub: PR #17130, Sysinfo without address book password](https://github.com/rustdesk/rustdesk/pull/17130): Removal of the password from the upload.

7.  [GitHub: PR #17107, Installer without firewall rules](https://github.com/rustdesk/rustdesk/pull/17107): Parameter `FIREWALLRULES`, commands and behaviour during upgrade and uninstallation.

8.  [GitHub: PR #17089, DRM capture in all Linux packages](https://github.com/rustdesk/rustdesk/pull/17089): Option `allow-drm-capture`, package transition and pending checks.

9.  [GitHub: PR #17256, Heartbeat interval](https://github.com/rustdesk/rustdesk/pull/17256): Option `api-idle-heartbeat-interval-seconds`, default and range.

10.  [GitHub: RustDesk Security Advisories](https://github.com/rustdesk/rustdesk/security/advisories): No published advisories (as of 7 December 2026).

11.  [GitHub: rustdesk-server Releases](https://github.com/rustdesk/rustdesk-server/releases): Latest server version 1.1.16 from 20 July 2026.

12.  [RustDesk 1.5.3: Connection with approval, verified relay targets and hardened Windows IPC](/blog/rustdesk-1-5-3): Previous release status.
