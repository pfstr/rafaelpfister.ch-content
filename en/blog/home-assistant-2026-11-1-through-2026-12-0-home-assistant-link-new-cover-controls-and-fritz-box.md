---
title: "Home Assistant 2026.11.1 through 2026.12.0: Home Assistant Link, new cover controls, and FRITZ!Box fixes"
navTitle: "Home Assistant 2026.12.0"
description: "Home Assistant 2026.12.0 renames Home Assistant Cloud to Home Assistant Link, introduces a new cover dialog, expanded button triggers, and numerous backward-incompatible changes. Patch releases 2026.11.1 through 2026.11.3 include fixes for FRITZ!Box Tools, Midea, and the Marketplace. Review the changes affecting covers, Z-Wave, Matter, and FRITZ!Box buttons before updating."
date: "2026-12-02"
kategorie: "Home Assistant and IoT"
timeToRead: "7 min read"
themen:
  - smart-home-iot
produkte:
  - "home-assistant"
protokolle:
  - "releases"
slug: "home-assistant-2026-11-1-through-2026-12-0-home-assistant-link-new-cover-controls-and-fritz-box"
translationId: article-8132b25b4b6da3f7
translationOf: home-assistant-2026-12-0
url: https://rafaelpfister.ch/en/blog/home-assistant-2026-11-1-through-2026-12-0-home-assistant-link-new-cover-controls-and-fritz-box
translationSourceHash: 575a14efe083d7d4bcf87c38145f13d5e6da5105d274d9b7bd959ef6082157a9
translationModel: gpt-5.6-terra
translatedAt: 2026-12-03T03:18:44.148Z
translationReview: required
---

# Home Assistant 2026.11.1 through 2026.12.0: Home Assistant Link, new cover controls, and FRITZ!Box fixes

Since Home Assistant 2026.11.0, the patch releases 2026.11.1 (November 9, 2026), 2026.11.2 (November 16, 2026), and 2026.11.3 (November 23, 2026), as well as the monthly release 2026.12.0 on December 2, 2026, have been released. The patch releases include fixes for integrations, including FRITZ!Box Tools, Midea, and the Marketplace introduced with 2026.11, as well as several changes that keep credentials out of logs and diagnostic data. 2026.12.0 renames Home Assistant Cloud to Home Assistant Link, introduces a new dialog for covers, additional button triggers, and 15 new integrations, and removes the Crownstone and Fitbit integrations. The release notes do not mention a security fix with a CVE. The update is relevant to all Home Assistant operators; anyone using covers, Z-Wave, Matter, ZHA, or FRITZ!Box Tools buttons in automations should read the backward-incompatible changes in advance. The previous status is described in the article on [Home Assistant 2026.11.0](/blog/home-assistant-2026-11-0).

## The versions at a glance

| Version | Date | Type | Key points |
|---|---|---|---|
| 2026.11.1 | 11/09/2026 | Patch release | Midea closes device connections when stopping, Marketplace fixes, random webhook ID for ONVIF events, MQTT payload encoding validation |
| 2026.11.2 | 11/16/2026 | Patch release | FRITZ!OS version detection and diagnostics for older FRITZ!Repeaters, midea-local 15.2.0, aioftp 0.28.3 (security), passwords and configuration values no longer in logs and diagnostic data |
| 2026.11.3 | 11/23/2026 | Patch release | Five FRITZ!Box Tools fixes, Midea removes unsupported AC entities, Marketplace fixes, no more RESTful Command header values in the log |
| 2026.12.0 | 12/02/2026 | Monthly release | Home Assistant Link, new cover dialog, button triggers for multiple presses and holding, Energy Dashboard with battery flows, 15 new integrations, Crownstone and Fitbit removed |

## Patch releases 2026.11.1 through 2026.11.3

The three patch releases contain no new features, but rather fixes and dependency updates for individual integrations. For operations, the changes affecting sensitive data are particularly relevant:

- **2026.11.1:** ONVIF uses a random webhook ID for events, and MQTT validates payload encoding and handles an unknown encoding when receiving.
- **2026.11.2:** The Solar-Log password and Alexa Devices account identifiers are redacted in diagnostic data, `empty_config_schema` no longer logs configuration values, and the aioftp dependency of the Yi integration is upgraded to 0.28.3 with the note “(security).” `input_text.set_value` rejects values that do not match the defined pattern.
- **2026.11.3:** RESTful Command no longer writes header values to the log, go2rtc does not re-add streams with credentials in the URL, and Switcher credentials are redacted in diagnostic data. For authentication, Home Assistant accepts large response headers when retrieving IndieAuth `client_id`.

The release notes do not mention a CVE or advisory number for any of these items. If you have shared diagnostic data or logs from older versions, check whether they contained passwords or API headers.

The Marketplace received fixes in 2026.11.1 and 2026.11.3: rate-limit connection errors are logged without a traceback, the README is reloaded after installation or uninstallation, resolved content is retained when installation from the catalog falls back to another path, and the gzip file of a dashboard card receives the same file permissions as the card itself.

## FRITZ!Box Tools

2026.11.2 fixes FRITZ!OS version detection and diagnostics for older FRITZ!Repeaters. 2026.11.3 includes five additional fixes: the availability of profile switches is displayed correctly, the integration calls the FRITZ!Box API less frequently, the missing SSL option is added for older configuration entries, switch migration no longer results in a duplicate unique ID, and the reauthentication dialog points to the documentation on credentials.

According to the changelog, 2026.12.0 removes the deprecated Cleanup and Firmware Update buttons from FRITZ!Box Tools. According to the integration documentation, firmware status is displayed by an update entity. Before updating, check whether automations, scripts, or dashboards use either of these buttons. The changelog also mentions link sensors for connected devices, release notes in the update entity, a fix for cleaning up stale devices, retention of registered sensors while the FRITZ!Box restarts, and a workaround for failed guest Wi-Fi queries. FRITZ!Box Call Monitor receives a reconfigure flow that allows the setup to be changed afterward.

For presence detection via the FRITZ!Box, as described in the [digitalSTROM article](/blog/digitalstrom-home-assistant), the release notes do not mention any further behavior change to device trackers. What was stated in the previous article about newly created trackers still applies: they are created disabled and must be enabled before use.

## Midea and digitalSTROM

The official `Midea` integration closes device connections when Home Assistant stops starting with 2026.11.1, and skips a duplicate device retrieval after checking the key. 2026.11.2 upgrades the midea-local library to 15.2.0 and adds translations for humidifier modes. 2026.11.3 updates midea-local to 15.2.1 and removes entities for functions not supported by the device on air conditioners. After updating, check whether dashboards or automations refer to such an entity, which has now been removed. 2026.12.0 adds entities for microwaves and an anion switch for A1-type dehumidifiers.

The custom `Midea AC LAN` integration, which is used in the articles about [Midea PortaSplit](/blog/midea-portasplit-home-assistant), is separate from these changes. The Marketplace fixes are relevant to it if it is installed through the Marketplace; among other things, 2026.12.0 reads older `hacs.json` values and treats a missing HACS version as unset.

Neither the patch releases nor the 2026.12.0 changelog contain an entry for digitalSTROM.

## Home Assistant Link and new features in 2026.12.0

Starting with 2026.12, Home Assistant Cloud is called Home Assistant Link. According to the release blog post, the service is the same and no action is required; the integration continues to use the `cloud` domain, and YAML configuration, automations, and scripts continue to work. Cloud Backups are now called Off-site Backups. The changelog also lists an option to require client certificates for remote connections through Link, and Home Assistant now records when a Long-lived Access Token was last used.

The new cover dialog displays a representation of the cover that can be used to set its position; covers with tilt receive a toggle between position and tilt as well as favorite positions. The “Button pressed” trigger now covers physical remotes and wall switches with double, triple, and quadruple presses; the new triggers are “Button held” and “Button hold ended,” along with the “Button is being held” condition. According to the release blog post, ZHA and ISY/IoX fully support these.

In the Energy Dashboard, batteries can report grid, solar, home, and feed-in flows separately, battery capacity can be taken from a sensor, and the electricity chart displays net costs. For troubleshooting, there is a dialog with startup details, a Health menu item for each integration, and a database card on the storage page for all installation types. Home Assistant’s MCP server provides a “Home Assistant” tool set that is available only to administrators and can be restricted to read access. The next generation of voice control is available as a preview under Labs.

## Backward-incompatible changes in 2026.12.0

The complete list with 38 entries is available in the release blog post. These points are particularly relevant for operations:

- **Covers with tilt:** For BleBox, Lutron Caséta, and Qbus, the tilt toggle opens slats that are closed at 100. To close at 0, use the Close tilt action. For Overkiz, opening the tilt of a Somfy bioclimatic pergola sets the value to 60; for the previous position, set the tilt position to 100. Somfy RTS blinds that support tilt only lose Open, Close, and Stop.
- **Z-Wave:** The device classes of shutters change, and window triggers no longer detect them. Use cover triggers. zwave-js-server 3.12.0 or later, Z-Wave JS App 1.11.0 or later, or Z-Wave JS UI v11.26.2 or later are required.
- **Matter, ZHA, and HomeKit Device:** Devices with multiple outputs receive a child device for each output, and displayed names change. For Matter, the device classes of covers also change. Check groups, templates, and automations.
- **UniFi Network:** Port and outlet entities are assigned to child devices, which affects `device_entities()` and `device_id()` in templates. Entity IDs remain unchanged.
- **Supervisor:** The `supervisor/api` WebSocket command requires administrator permissions. Ingress requests include the `X-Forwarded-Prefix` header; `X-Ingress-Path` is deprecated and will be removed in 2027.12. Apps should evaluate only one of the two headers, otherwise the path is applied twice.
- **Recorder and SQL:** Database names in URLs are URL-decoded. Write a literal `%` as `%25`.
- **SmartThings:** New setups can no longer use authentication through Home Assistant Cloud and require a Personal Access Token with an active API plan.
- **System Bridge:** The Power, Open, Keypress, and Text actions require administrator permissions; errors cause the action to fail.
- **AprilAire:** MAC addresses are migrated at first startup. The migration cannot be reversed; after a downgrade, setup fails with “Invalid MAC address.”
- **Fitbit and Crownstone:** Both integrations have been removed. Fitbit users set up Google Health and then remove the Fitbit entries; no automatic migration is available.
- **Custom Integrations:** Data Entry Flows with simple strings as the step type trigger an `TypeError`. Affected integrations must use `FlowResultType` or the flow helpers.

## Known issues

The previous article did not list any open known issues. The release notes for 2026.11.1 through 2026.12.0 also do not mention any known issues. As of December 2, 2026, the security advisories in the GitHub repository of Home Assistant Core contain no entry published in November or December 2026.

## Recommended approach

Update to 2026.12.0. Before updating, read the backward-incompatible changes in the release blog post for the integrations you use, especially those related to covers, Z-Wave, Matter, ZHA, and UniFi. Create a backup beforehand, since migrations such as the AprilAire migration cannot be reversed. For Z-Wave, first update zwave-js-server or the Z-Wave JS App. Replace the removed Cleanup and Firmware Update buttons from FRITZ!Box Tools in automations and dashboards, and after updating, check Midea air conditioners for removed entities and verify in the Marketplace that all custom integrations are loaded. Anyone wishing to remain on 2026.11.x should install at least 2026.11.3, which contains the fixes for FRITZ!Box Tools, Midea, and the Marketplace.

## Sources

1.  [Home Assistant: 2026.12: Under cover](https://www.home-assistant.io/blog/2026/12/02/release-202612/): Release blog post with Home Assistant Link, cover dialog, button triggers, Energy Dashboard, removed integrations, and backward-incompatible changes.

2.  [Home Assistant: Full changelog for Home Assistant 2026.12](https://www.home-assistant.io/changelogs/core-2026.12): Complete changelog, including entries for FRITZ!Box Tools, FRITZ!Box Call Monitor, Midea, Marketplace, and HTTP.

3.  [GitHub: home-assistant/core Releases](https://github.com/home-assistant/core/releases): Release 2026.12.0 from December 2, 2026, and 2026.11.3 from November 23, 2026, with the complete change list.

4.  [GitHub: home-assistant/core Release 2026.11.1](https://github.com/home-assistant/core/releases/tag/2026.11.1): Patch release from November 9, 2026, with Midea, Marketplace, ONVIF, and MQTT fixes.

5.  [GitHub: home-assistant/core Release 2026.11.2](https://github.com/home-assistant/core/releases/tag/2026.11.2): Patch release from November 16, 2026, with FRITZ!Box, Midea, and aioftp updates as well as redacted credentials in diagnostic data.

6.  [Home Assistant: AVM FRITZ!Box Tools](https://www.home-assistant.io/integrations/fritz/): Integration documentation with button and update entities.

7.  [GitHub: Security Advisories home-assistant/core](https://github.com/home-assistant/core/security): Published security advisories, as of December 2, 2026, with no entry from November or December 2026.

8.  [Home Assistant 2026.11.0: Marketplace instead of HACS and new entity names](/blog/home-assistant-2026-11-0): Previous status with Marketplace and changes to FRITZ!Box device trackers.

9.  [Midea PortaSplit in Home Assistant: Setup and dashboard](/blog/midea-portasplit-home-assistant): Installation of the Midea AC LAN custom integration.

10.  [Connect digitalSTROM to Home Assistant](/blog/digitalstrom-home-assistant): Local digitalSTROM integration and presence detection through the FRITZ!Box.
