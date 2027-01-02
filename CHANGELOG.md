# <img src="https://matterbridge.io/assets/matterbridge.svg" alt="Matterbridge Logo" width="32px" height="32px"> &nbsp;&nbsp;&nbsp; Matterbridge Application (Legacy) Changelog

All notable changes to this project will be documented in this file.

If you like this project and find it useful, please consider giving it a star on [GitHub](https://github.com/Luligu/matterbridge-home-assistant-addon-legacy) and sponsoring it.

<a href="https://www.buymeacoffee.com/luligugithub"><img src="https://matterbridge.io/assets/bmc-button.svg" alt="Buy me a coffee" width="120"></a>

# Changelog

> [!WARNING]
> This release requires Supervisor **2026.07.1** or later. Update the Supervisor before updating the app: on an older Supervisor the app disappears from the store (the installed version keeps running with its data).

## 2027.1.1 - 2027-01-01

- Updated matterbridge to [3.11.10](https://matterbridge.io/CHANGELOG.html#31110-2027-01-01).
- Updated matterbridge-camera to [1.0.3](https://github.com/Luligu/matterbridge-camera/blob/main/CHANGELOG.md#103---2027-01-01). Removed ineffective rotation and flip controls and fixed RTSP URLs containing `test` triggering the test pattern. ⚠️ Requires Matterbridge 3.11.10 or later.
- Updated matterbridge-webcam to [1.0.3](https://github.com/Luligu/matterbridge-webcam/blob/main/CHANGELOG.md#103---2027-01-01). Removed ineffective rotation and flip controls and fixed webcam names containing `test` triggering the test pattern. ⚠️ Requires Matterbridge 3.11.10 or later.

## 2026.12.4 - 2026-12-25

- Updated matterbridge to [3.11.9](https://matterbridge.io/CHANGELOG.html#3119-2026-12-25).
- Updated matterbridge-hass to [1.7.2](https://github.com/Luligu/matterbridge-hass/blob/main/CHANGELOG.md#172---2026-12-25): forwards `Step` and `StepWithOnOff` to Home Assistant lights for relative dimming, doubles the default response timeout to 10 seconds, and defaults `controllerStrategy` to `Matter` for new installations. ⚠️ Requires matterbridge v.3.11.8.
- Updated matterbridge-mqtt to [1.0.3](https://github.com/Luligu/matterbridge-mqtt/blob/main/CHANGELOG.md#103---2026-12-22): prevents duplicate `write/root` messages after repeated subscriptions and bumps `mqtt` to v.5.18.1.
- Updated matterbridge-somfy-tahoma to [1.7.5](https://github.com/Luligu/matterbridge-somfy-tahoma/blob/main/CHANGELOG.md#175---2026-12-22): dependency and tooling updates.
- Updated matterbridge-shelly to [2.9.0](https://github.com/Luligu/matterbridge-shelly/blob/main/CHANGELOG.md#290---2026-12-23): standalone `shelly-lnm`, `shelly-udp`, `shelly-coiot` and `shelly-mdns` monitor commands, a standalone LNM multicast listener, and Move/Step commands forwarded with the final level. ⚠️ Requires matterbridge v.3.11.8.
- Updated matterbridge-zigbee2mqtt to [3.4.0](https://github.com/Luligu/matterbridge-zigbee2mqtt/blob/main/CHANGELOG.md#340---2026-12-23): forwards Matter Move, Step, Stop and Color Control commands to Zigbee2MQTT for devices and groups, and adds the `filterByFeature` option. ⚠️ Requires matterbridge v.3.11.8.
- Updated matterbridge-host-health to [1.0.4](https://github.com/Luligu/matterbridge-host-health/blob/main/CHANGELOG.md#104---2026-12-24): dependency and tooling updates.
- Updated matterbridge-security to [1.3.3](https://github.com/Luligu/matterbridge-security/blob/main/CHANGELOG.md#133---2026-12-24): fixes the door lock mode synchronization after overlapping lock commands.

## 2026.12.3 - 2026-12-18

- Updated matterbridge to [3.11.8](https://matterbridge.io/CHANGELOG.html#3118-2026-12-18).

## 2026.12.2 - 2026-12-11

- Updated matterbridge to [3.11.7](https://matterbridge.io/CHANGELOG.html#3117-2026-12-11).

## 2026.12.1 - 2026-12-04

- Updated matterbridge to [3.11.6](https://matterbridge.io/CHANGELOG.html#3116-2026-12-04).
- Updated matterbridge-hass to [1.7.1](https://github.com/Luligu/matterbridge-hass/blob/main/CHANGELOG.md#171---2026-11-28): added `autoRoomPrefix` and entity category filters, improved vacuum Run/Clean mode handling and UTF-8 byte-length checks for Basic Information strings and node names.
- Updated matterbridge-zigbee2mqtt to [3.3.3](https://github.com/Luligu/matterbridge-zigbee2mqtt/blob/main/CHANGELOG.md#333---2026-11-29): supports `/` in friendly names and fixes light brightness/color handling during state-off and no-update windows.
- Updated matterbridge-shelly to [2.8.3](https://github.com/Luligu/matterbridge-shelly/blob/main/CHANGELOG.md#283---2026-11-29): fixes TAGLIST tags for temperature/humidity peripherals, WebSocket error logging and sleepy-device cache and RPC-over-UDP logging.

## 2026.11.4 - 2026-11-27

- Updated matterbridge to [3.11.5](https://matterbridge.io/CHANGELOG.html#3115-2026-11-27).

## 2026.11.3 - 2026-11-20

- Updated matterbridge to [3.11.4](https://matterbridge.io/CHANGELOG.html#3114-2026-11-20).
- Updated matterbridge-hass to [1.7.0](https://github.com/Luligu/matterbridge-hass/blob/main/CHANGELOG.md#170---2026-11-14): cover tilt support, speed feature and closed state on covers, fixed position on covers without `current_position`, stale `off` on thermostats switching to `auto`, and duplicate name detection. ⚠️ The deprecated `splitEntities` is removed, use `splitByLabel` instead.
- Updated matterbridge-zigbee2mqtt to [3.3.2](https://github.com/Luligu/matterbridge-zigbee2mqtt/blob/main/CHANGELOG.md#332---2026-11-14): new `valveList` and `pumpList` to expose binary switches as Matter valves and pumps; duplicate modifiers are removed at startup.
- Updated matterbridge-shelly to [2.8.2](https://github.com/Luligu/matterbridge-shelly/blob/main/CHANGELOG.md#282---2026-11-14): friendly Total / Phase A/B/C labels on triphase energy meters, firmware build as hardware version string, Grid/Battery tags on power supplies.
- Updated matterbridge-somfy-tahoma to [1.7.3](https://github.com/Luligu/matterbridge-somfy-tahoma/blob/main/CHANGELOG.md#173---2026-11-14): logger level changes apply to all devices; security fix for the transitive `axios`.
- Updated matterbridge-security to [1.3.1](https://github.com/Luligu/matterbridge-security/blob/main/CHANGELOG.md#131---2026-11-13): selectable timeline and daily total graphs, event history retention up to 1000 events, fixed the event history fetch behind Home Assistant Ingress.
- Updated s6-overlay from 3.2.2.0 to 3.2.3.2 and moved the `user` bundle to `user-bundles.d`.
- Added a migration check at startup that logs the `/config`, `/addons` and `/data` mounts and the `/config` contents, to prepare for migrating Matterbridge data to `/config`.

## 2026.11.2 - 2026-11-13

- Updated matterbridge to [3.11.3](https://matterbridge.io/CHANGELOG.html#3113-2026-11-13).
- Added `app_config` map in `config.yaml` to prepare for migrating Matterbridge data to `/config`.

## 2026.11.1 - 2026-11-06

- Updated matterbridge to [3.11.2](https://matterbridge.io/CHANGELOG.html#3112-2026-11-06).
- Replaced the deprecated `addons` map type with `local_apps` mounted at the same path (`/addons`). This removes the Supervisor warning "uses legacy map type 'addons'". The Matterbridge data stays in `/addons/matterbridge`.

## 2026.10.5 - 2026-10-30

- Updated matterbridge to [3.11.1](https://matterbridge.io/CHANGELOG.html#3111-2026-10-30).

## 2026.10.4 - 2026-10-23

- Updated matterbridge to [3.11.0](https://matterbridge.io/CHANGELOG.html#3110-2026-10-23).
- Updated matterbridge-hass to [1.6.0](https://github.com/Luligu/matterbridge-hass/blob/main/CHANGELOG.md#160---2026-10-23).
- Updated matterbridge-zigbee2mqtt to [3.3.0](https://github.com/Luligu/matterbridge-zigbee2mqtt/blob/main/CHANGELOG.md#330---2026-10-23).
- Updated matterbridge-shelly to [2.8.0](https://github.com/Luligu/matterbridge-shelly/blob/main/CHANGELOG.md#280---2026-10-23).
- Updated matterbridge-somfy-tahoma to [1.7.0](https://github.com/Luligu/matterbridge-somfy-tahoma/blob/main/CHANGELOG.md#170---2026-10-23).
- Updated matterbridge-irobot to [0.4.0](https://github.com/Luligu/matterbridge-irobot/blob/main/CHANGELOG.md#040---2026-10-23).
- Updated matterbridge-bthome to [1.3.0](https://github.com/Luligu/matterbridge-bthome/blob/main/CHANGELOG.md#130---2026-10-23).
- Updated matterbridge-mqtt to [0.1.0](https://github.com/Luligu/matterbridge-mqtt/blob/main/CHANGELOG.md#010---2026-10-23).
- Updated matterbridge-security to [1.3.0](https://github.com/Luligu/matterbridge-security/blob/main/CHANGELOG.md#130---2026-10-23).
- Updated matterbridge-webhooks to [1.4.0](https://github.com/Luligu/matterbridge-webhooks/blob/main/CHANGELOG.md#140---2026-10-23).
- Updated matterbridge-camera to [1.0.1](https://github.com/Luligu/matterbridge-camera/blob/main/CHANGELOG.md#101---2026-10-23).
- Updated matterbridge-webcam to [1.0.1](https://github.com/Luligu/matterbridge-webcam/blob/main/CHANGELOG.md#101---2026-10-23).
- Updated matterbridge-eve-door to [3.1.0](https://github.com/Luligu/matterbridge-eve-door/blob/main/CHANGELOG.md#310---2026-10-23).
- Updated matterbridge-eve-energy to [3.1.0](https://github.com/Luligu/matterbridge-eve-energy/blob/main/CHANGELOG.md#310---2026-10-23).
- Updated matterbridge-eve-motion to [3.1.0](https://github.com/Luligu/matterbridge-eve-motion/blob/main/CHANGELOG.md#310---2026-10-23).
- Updated matterbridge-eve-room to [3.1.0](https://github.com/Luligu/matterbridge-eve-room/blob/main/CHANGELOG.md#310---2026-10-23).
- Updated matterbridge-eve-weather to [3.1.0](https://github.com/Luligu/matterbridge-eve-weather/blob/main/CHANGELOG.md#310---2026-10-23).
- Updated matterbridge-example-accessory-platform to [3.1.0](https://github.com/Luligu/matterbridge-example-accessory-platform/blob/main/CHANGELOG.md#310---2026-10-23).
- Updated matterbridge-example-camera to [1.0.0](https://github.com/Luligu/matterbridge-example-camera/blob/main/CHANGELOG.md#100---2026-10-23).
- Updated matterbridge-example-dynamic-platform to [3.1.0](https://github.com/Luligu/matterbridge-example-dynamic-platform/blob/main/CHANGELOG.md#310---2026-10-23).
- Updated matterbridge-test to [3.1.0](https://github.com/Luligu/matterbridge-test/blob/main/CHANGELOG.md#310---2026-10-23).

## 2026.10.3 - 2026-10-16

- Updated matterbridge to [3.10.14](https://matterbridge.io/CHANGELOG.html#31014-2026-10-16).

## 2026.10.2 - 2026-10-09

- Updated matterbridge to [3.10.13](https://matterbridge.io/CHANGELOG.html#31013-2026-10-09).

## 2026.10.1 - 2026-10-02

- Updated matterbridge to [3.10.12](https://matterbridge.io/CHANGELOG.html#31012-2026-10-02).

## 2026.9.4 - 2026-09-25

- Updated matterbridge to [3.10.11](https://matterbridge.io/CHANGELOG.html#31011-2026-09-25).

## 2026.9.3 - 2026-09-18

- Updated matterbridge to [3.10.10](https://matterbridge.io/CHANGELOG.html#31010-2026-09-18).

## 2026.9.2 - 2026-09-11

- Updated matterbridge to [3.10.9](https://matterbridge.io/CHANGELOG.html#3109-2026-09-11).

## 2026.9.1 - 2026-09-04

- Updated matterbridge to [3.10.8](https://matterbridge.io/CHANGELOG.html#3108-2026-09-04).

## 2026.8.4 - 2026-08-28

- Updated matterbridge to [3.10.7](https://matterbridge.io/CHANGELOG.html#3107-2026-08-28).
- Updated matterbridge-hass to [1.5.0](https://github.com/Luligu/matterbridge-hass/blob/main/CHANGELOG.md#150---2026-08-28).

## 2026.8.3 - 2026-08-21

- Updated matterbridge to [3.10.6](https://matterbridge.io/CHANGELOG.html#3106-2026-08-21).

## 2026.8.2 - 2026-08-14

- Updated matterbridge to [3.10.5](https://matterbridge.io/CHANGELOG.html#3105-2026-08-14).

## 2026.8.1 - 2026-08-07

- Updated matterbridge to [3.10.4](https://matterbridge.io/CHANGELOG.html#3104-2026-08-07).

## 2026.7.5 - 2026-07-31

- Updated matterbridge to [3.10.3](https://matterbridge.io/CHANGELOG.html#3103-2026-07-31).

## 2026.7.4 - 2026-07-24

- Updated matterbridge to [3.10.2](https://matterbridge.io/CHANGELOG.html#3102-2026-07-24).

## 2026.7.3 - 2026-07-17

- Updated matterbridge to [3.10.0](https://matterbridge.io/CHANGELOG.html#3100-2026-07-17).
- Updated matterbridge-hass to [1.4.0](https://github.com/Luligu/matterbridge-hass/blob/main/CHANGELOG.md#140-2026-07-17).

## 2026.7.2 - 2026-07-10

- Updated matterbridge to [3.9.4](https://matterbridge.io/CHANGELOG.html#394-2026-07-10).

## 2026.7.1 - 2026-07-03

- Added a timeout of 60 seconds to allow a clean shutdown of the Matterbridge application.
- Updated matterbridge to [3.9.3](https://matterbridge.io/CHANGELOG.html#393-2026-07-03).

## 2026.6.4 - 2026-06-26

- Updated matterbridge to [3.9.2](https://matterbridge.io/CHANGELOG.html#392-2026-06-26).

## 2026.6.3 - 2026-06-19

- Updated matterbridge to [3.9.1](https://matterbridge.io/CHANGELOG.html#391-2026-06-19).

## 2026.6.2 - 2026-06-12

- Updated matterbridge to [3.9.0](https://matterbridge.io/CHANGELOG.html#390-2026-06-12).

## 2026.6.1 - 2026-06-06

- Updated matterbridge to [3.8.0](https://matterbridge.io/CHANGELOG.html#380-2026-06-05).
- Updated matterbridge-hass to [1.3.0](https://github.com/Luligu/matterbridge-hass/blob/main/CHANGELOG.md#130---2026-06-06).

## 2026.5.4 - 2026-05-22

- Updated matterbridge to [3.7.10](https://matterbridge.io/CHANGELOG.html#3710-2026-05-22).

## 2026.5.3 - 2026-05-15

- Updated matterbridge to [3.7.9](https://matterbridge.io/CHANGELOG.html#379-2026-05-15).

## 2026.5.2 - 2026-05-09

- Updated matterbridge to [3.7.8](https://matterbridge.io/CHANGELOG.html#378-2026-05-09).

## 2026.5.1 - 2026-05-01

- Updated matterbridge to [3.7.7](https://matterbridge.io/CHANGELOG.html#377-2026-05-01).
- Updated matterbridge to [3.7.6](https://matterbridge.io/CHANGELOG.html#376-2026-05-01).
- Updated matterbridge-hass to [1.2.1](https://github.com/Luligu/matterbridge-hass/blob/main/CHANGELOG.md#121---2026-05-01).

## 2026.4.4 - 2026-04-24

- Updated matterbridge to [3.7.5](https://matterbridge.io/CHANGELOG.html#375-2026-04-24).
- Updated matterbridge-hass to [1.2.0](https://github.com/Luligu/matterbridge-hass/blob/main/CHANGELOG.md#120---2026-04-24).

## 2026.4.3 - 2026-04-17

- Updated matterbridge to [3.7.4](https://matterbridge.io/CHANGELOG.html#374-2026-04-17).
- Updated matterbridge-hass to [1.1.1](https://github.com/Luligu/matterbridge-hass/blob/main/CHANGELOG.md#111---2026-04-17).

## 2026.4.2 - 2026-04-10

- Updated matterbridge to [3.7.3](https://matterbridge.io/CHANGELOG.html#373-2026-04-10).
- Updated matterbridge-hass to [1.1.0](https://github.com/Luligu/matterbridge-hass/blob/main/CHANGELOG.md#110---2026-04-10).

## 2026.4.1 - 2026-04-02

- Updated matterbridge to [3.7.2](https://matterbridge.io/CHANGELOG.html#372-2026-04-02).
- Updated matterbridge-hass to [1.0.12](https://github.com/Luligu/matterbridge-hass/blob/main/CHANGELOG.md#1012---2026-04-02).

## 2026.3.4 - 2026-03-27

- Updated matterbridge to [3.7.1](https://matterbridge.io/CHANGELOG.html#371-2026-03-27).

## 2026.3.3 - 2026-03-20

- Updated matterbridge to [3.7.0](https://matterbridge.io/CHANGELOG.html#370-2026-03-19).
- Updated matterbridge-hass to [1.0.11](https://github.com/Luligu/matterbridge-hass/blob/main/CHANGELOG.md#1011---2026-03-21).

## 2026.3.2 - 2026-03-13

- Updated matterbridge to [3.6.1](https://matterbridge.io/CHANGELOG.html#361-2026-03-13).
- Updated matterbridge-hass to [1.0.10](https://github.com/Luligu/matterbridge-hass/blob/main/CHANGELOG.md#1010---2026-03-09).

## 2026.3.1 - 2026-03-06

- Initial release of the Matterbridge Official Home Assistant Application (Legacy).
- Updated matterbridge to [3.6.0](https://matterbridge.io/CHANGELOG.html#360-2026-03-06).
- Updated matterbridge-hass to [1.0.9](https://github.com/Luligu/matterbridge-hass/blob/main/CHANGELOG.md#109---2026-03-06).
