---
title: "RustDesk 1.5.5: IPC protection for portable Windows services and uinput during session changes"
navTitle: "RustDesk 1.5.5"
description: "RustDesk 1.5.5 authenticates the IPC service of the portable variant on Windows and revokes uinput connections on Linux when logind sessions change. The release adds options for custom clients and fixes issues with the clipboard, connection rejections, and keyboard operation. Update clients to 1.5.5 and consider the known limitations."
date: "2026-12-09"
kategorie: "Remote Support and Assistance"
timeToRead: "6 min read"
themen:
  - fernwartung
produkte:
  - "rustdesk"
protokolle:
  - "releases"
  - "haertung"
slug: "rustdesk-1-5-5-ipc-protection-for-portable-windows-services-and-uinput-during-session-changes"
translationId: article-ba8e0c85975108cf
translationOf: rustdesk-1-5-5
url: https://rafaelpfister.ch/en/blog/rustdesk-1-5-5-ipc-protection-for-portable-windows-services-and-uinput-during-session-changes
translationSourceHash: 7c2c8f91d6db3efa1f65730015b8f97fe0616972d5f2c092a2bca9c2bac4bb73
translationModel: gpt-5.6-terra
translatedAt: 2026-12-09T06:47:00.242Z
translationReview: required
---

# RustDesk 1.5.5: IPC protection for portable Windows services and uinput during session changes

RustDesk released version 1.5.5 on December 8, 2026. The client authenticates the IPC service of the portable Windows variant before transferring the token and disconnects uinput connections on Linux when the active logind session changes. It also adds controls for custom clients and fixes for the clipboard, rejected connections, and keyboard operation. The release is aimed at operators of managed RustDesk clients and users of the portable Windows variant. The previous state is described in the article [RustDesk 1.5.4: Unix IPC with peer verification, Telegram 2FA without TLS fallback, and installer without firewall rules](/blog/rustdesk-1-5-4).

## Version overview

| Version | Date | Type | Key points |
|---|---|---|---|
| 1.5.5 | 12/08/2026 | Client release | Authentication of the IPC service in the portable Windows variant, uinput revocation during logind session changes, custom client options, clipboard fixes, and connection fixes |

The open-source server `rustdesk-server` did not receive a new release for this client release. Its release list still shows 1.1.16 from July 20, 2026, as the current version.

## Portable Windows variant verifies IPC before token transfer

In the portable Windows variant, the RustDesk main process owns the IPC listener, while a LocalSystem helper connects back. According to PR #17455, the main process could start the helper after listener creation had failed. The helper transferred its one-time token before verifying the owner of the connected pipe.

Version 1.5.5 waits for listener creation before both elevation paths. The helper verifies the launched process by its creation time and the native path of the executable. It then verifies the PID and session of the pipe server and performs the token handshake over the same connection. Screen and cursor workers receive shared memory only after a successful handshake. RustDesk rejects connections from an unexpected launcher or executable.

For operators of portable clients, path verification is relevant: the PR describes path identity, but no separate attestation of the bytes mapped into processes. For logon, the account must have the `WRITE_DAC` permission for the executable's directory, otherwise the helper will not start. For the packaged Sciter build, this directory is located under `%LOCALAPPDATA%` of the launching user.

## Linux: revoke uinput when the active session changes

After losing the seat, the Linux service can retain a uinput connection to a desktop session. PR #17483 therefore subscribes to changes in logind's active `seat0` session and revokes keyboard, mouse, and control connections as soon as monitoring reports a change. The managed Wayland server can then restart for the active session and open fresh input channels.

This restart disconnects active viewers and terminal sessions. Restarting logind or the system D-Bus suspends uinput until monitoring is available again; the managed Wayland `--server` then restarts once. For root greeter servers without DRM or with `RUSTDESK_FORCED_DISPLAY_SERVER=x11`, the seat check still applies. If a session change occurs between the service update and startup, startup waits until the next service cycle.

## Connection control and custom client features

With the local option `allow-close-other-connections-on-remote-desktop-window-close` and the value `Y`, RustDesk can close additional connections to the same peer when the last remote desktop tab or window is closed. This affects file transfer, TCP tunnels, RDP, camera, and terminal connections. The option is disabled by default. Multiple desktop views of the same peer remain open as long as at least one is still open.

Assignment occurs within a controller process through the peer ID. A peer ID and an IP address for the same machine are treated as different targets. A connection being established can miss the close request if the Rust command channel and Flutter event stream have not yet been initialized.

Custom clients receive three new options for outgoing connection actions on the controlling device:

- `hide-view-camera-menu` hides “View camera.”
- `hide-terminal-menu` hides “Terminal” and “Terminal (Run as administrator).”
- `hide-tcp-tunneling-menu` hides “TCP tunneling and RDP.”

The options apply to peer cards, remote ID menus, request approval submenus, and the session toolbar, where the respective platform offers the action. A missing value or `N` leaves the usual menus unchanged. Command-line launches, `rustdesk://` links, session creation, and permissions on the controlled device are unaffected.

## Additional fixes

- **macOS clipboard:** RustDesk reverts the file URL owner check from 1.5.4 after users reported crashes when accessing the clipboard. The code therefore returns to the 1.5.3 state. A file copied from the peer must be pasted again on the Mac within 30 seconds.
- **Windows clipboard:** In file-only mode, RustDesk rejects requests for invalid or disallowed formats. Clipboard-based file transfers remain available.
- **Rejected connections:** After a manual rejection, the host waits up to one second for the remote side to close. This gives the remote side time to receive the close reason. Delivery is therefore not guaranteed when a relay is blocked.
- **Keyboard operation:** The Tab key can again move focus to the dialog buttons in the shortcut recorder. Modified Tab combinations remain available for recording.
- **Session names:** The drop-down list in the CM tab displays session names.

The release notes do not list CVE numbers or CVSS scores. The project's security advisories page showed no published advisories as of December 9, 2026.

## Known issues

- **Rollback protection for signed updates:** Open. The Sources for 1.5.5 do not mention any change.
- **Portable Windows variant:** Restarting can fail when a helper is blocked. According to PR #17455, the listener recovers within 15 seconds. For logon, `WRITE_DAC` is required in the executable's directory.
- **Trusted Devices V2:** The known limitations regarding asynchronous revocation and expiration based on the host's system clock are not addressed in the Sources for 1.5.5.
- **Relay fallback with `--mask`, preoccupied pipe name, and unauthenticated strategy responses:** The Sources for 1.5.5 do not mention any change.
- **Unix IPC listener takeover, Android gestures, and DRM capture:** The Sources for 1.5.5 do not mention any change.
- **macOS file clipboard:** Files from the peer must be pasted within 30 seconds. This limitation applies again because the 1.5.4 fix was reverted due to crashes.
- **Linux uinput:** When logind or the system D-Bus restarts, RustDesk suspends uinput until monitoring is restored and restarts the managed Wayland `--server`. Active viewers and open terminals are disconnected in the process.
- **Closing additional connections:** A connection being established can miss the close request if the required channels have not yet been initialized.

## Recommended approach

Update clients to 1.5.5. For portable Windows installations, verify the `WRITE_DAC` permission for the executable's directory if RustDesk is used at logon. On Linux devices with a managed Wayland server, plan for session interruptions during logind or system D-Bus restarts. Use the new option for closing additional connections only after testing if file transfers, terminal sessions, or tunnel sessions should also end when the last remote desktop window is closed. The release notes do not list update commands or support periods as of December 9, 2026.

## Sources

1.  [GitHub: RustDesk Release 1.5.5](https://github.com/rustdesk/rustdesk/releases/tag/1.5.5): Release notes with date, features, and fixes.

2.  [GitHub: RustDesk Releases](https://github.com/rustdesk/rustdesk/releases): Version list with 1.5.5 and 1.5.4.

3.  [GitHub: PR #17455, portable service IPC](https://github.com/rustdesk/rustdesk/pull/17455): IPC service authentication, token handshake, and known limitations.

4.  [GitHub: PR #17483, uinput during logind session changes](https://github.com/rustdesk/rustdesk/pull/17483): Revocation of uinput connections, Wayland restart, and limitations.

5.  [GitHub: PR #17447, close additional connections](https://github.com/rustdesk/rustdesk/pull/17447): Option, behavior, and known timing limitation.

6.  [GitHub: PR #17442, hide menus in custom clients](https://github.com/rustdesk/rustdesk/pull/17442): Options and scope for camera, terminal, and TCP tunneling.

7.  [GitHub: PR #17476, macOS file clipboard](https://github.com/rustdesk/rustdesk/pull/17476): Reversal of the owner check, crash reports, and 30-second limitation.

8.  [GitHub: PR #17463, file-only mode on Windows](https://github.com/rustdesk/rustdesk/pull/17463): Rejection of disallowed clipboard formats.

9.  [GitHub: PR #17445, rejected connections](https://github.com/rustdesk/rustdesk/pull/17445): Wait time for transmitting the close reason.

10.  [GitHub: PR #17421, Tab in the shortcut recorder](https://github.com/rustdesk/rustdesk/pull/17421): Keyboard focus and shortcut recording.

11.  [GitHub: RustDesk Security Advisories](https://github.com/rustdesk/rustdesk/security/advisories): No published advisories as of December 9, 2026.

12.  [GitHub: rustdesk-server Releases](https://github.com/rustdesk/rustdesk-server/releases): Still 1.1.16 from July 20, 2026.

13.  [RustDesk 1.5.4: Unix IPC with peer verification, Telegram 2FA without TLS fallback, and installer without firewall rules](/blog/rustdesk-1-5-4): Previous release state.
