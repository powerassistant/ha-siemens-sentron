# Technical reference

[Back to the overview](../README.md)

Connection requirements, compatibility, installation, guarded controls and troubleshooting. These details were retained from the existing repository README when the visual use-case overview was introduced. For gas/water pulse-counter setup and appliance notifications, see [Energy dashboard and reporting](ENERGY_DASHBOARD.md) and [Everyday automations](AUTOMATIONS.md).

Requires Home Assistant `2026.8.0` or newer. The release workflow validates
runtime imports against Home Assistant `2026.8.3`, Python `3.14.2` and
`pymodbus 3.13.1`.

> [!WARNING]
> This integration can expose commands that operate connected electrical
> devices. It is not a protective device, safety function, billing meter or
> substitute for commissioning by qualified personnel. Keep Modbus TCP on a
> trusted local network and verify every command on the physical installation.

## Detailed capabilities

- Monitor current, voltage, active/reactive/apparent power, energy, frequency
  and power factor where the detected device provides them.
- View breaker state, alarm state, connection state, temperature, operating
  hours, radio diagnostics and device identification where supported.
- Discover supported Powercenter child devices automatically on Modbus unit
  IDs 1–24 and represent each one as a separate Home Assistant device.
- Monitor a standalone VersiCharge AC Gen3, including charging energy, live
  active power, electrical measurements, charging state and diagnostics.
- Add suitable active-energy sensors to the Home Assistant Energy Dashboard.
- Control a VersiCharge from Home Assistant through a disabled-by-default
  `0.1 kW` active-power target, pause/resume switch and fallback entities. The
  target is converted once at nominal `230 V` and the reported charger phase
  type, then rounded to a whole-ampere charger command.
- Use switching, testing and configuration entities on supported devices.
  Write-capable entities are disabled by default and require deliberate
  enabling in Home Assistant.
- Operate locally without a cloud account, with English and German UI text.

Available measurements and controls depend on the device type and firmware.
The integration creates only the capabilities defined for the detected profile.

## Compatibility

### Root devices

| Device | Connection | Child discovery | Main capabilities |
| --- | --- | --- | --- |
| SENTRON Powercenter 1000 | Modbus TCP | Yes, units 1–24 | Gateway diagnostics and supported connected-device profiles |
| SENTRON Powercenter 1100 | Modbus TCP | Yes, units 1–24 | Gateway diagnostics and supported connected-device profiles |
| SENTRON Powercenter 2000 | Modbus TCP | Yes, units 1–24 | Gateway diagnostics and supported connected-device profiles |
| SENTRON PAC2200 | Modbus TCP, standalone | No | Current, voltage, power, energy, frequency, power factor and diagnostics |
| VersiCharge AC Gen3 | Modbus TCP, standalone | No | Charging energy and power, current/voltage/power-factor measurements, state, diagnostics and guarded charging control |

### Supported Powercenter child devices

- 5ST3 COM AS+FC
- 5SL6 COM MCB
- 5SL6 COM MCB RCM
- 5SV6 COM AFDD
- 5SV8 COM RCM
- 5ST3 COM RCA Standard
- 5ST3 COM RCA with RCD/IR Test
- 3RV2 COM MSP
- 5TY1 COM ECPD
- 5TT4 COM DIDO

"Supported" here means that a software profile is present. Hardware and
firmware combinations should still be validated before use on a production
installation. See [known limitations](KNOWN_LIMITATIONS.md).

## How it connects

```mermaid
flowchart TD
    HA["Home Assistant"]
    PC["SENTRON Powercenter"]
    DEV["Supported child devices (units 1–24)"]
    PAC["SENTRON PAC2200"]
    VC["VersiCharge AC Gen3"]
    HA <-->|"Modbus TCP · default port 502"| PC
    PC --> DEV
    HA <-->|"Modbus TCP · default port 502"| PAC
    HA <-->|"Modbus TCP · default unit 2"| VC
```

## Preparation

Before installing the integration:

1. Enable Modbus TCP according to the applicable device documentation. On a
   VersiCharge, Modbus is disabled by default on current firmware; the charger
   must be commissioned and Modbus enabled through Sifinity Go or Siemens
   Support before Home Assistant can connect.
2. Give the device a stable IP address or DHCP reservation.
3. Keep the default port `502`, or note the configured alternative.
4. Confirm that Home Assistant can reach the device on that TCP port.
5. Restrict Modbus TCP to a trusted, segmented local network. Never forward
   port 502 from the internet.
6. Avoid multiple clients polling the device faster than its supported
   connection and request limits.

No register addresses need to be entered manually. A Powercenter entry
discovers supported child devices; PAC2200 and VersiCharge entries are
standalone. VersiCharge detection starts at unit ID `2` and automatically tries
unit ID `1` as a fallback. A different unit ID can be entered during setup.

<a id="installation-with-hacs"></a>

## Installation via the Marketplace or HACS

**Siemens SENTRON** is in the default HACS catalog. The Home Assistant
Marketplace uses the same catalog. You can open the listing directly with
the button below or search for it in Home Assistant.

[![Open Siemens SENTRON in the Home Assistant Marketplace or HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=powerassistant&repository=ha-siemens-sentron)

### Home Assistant 2026.11 or newer

1. As an administrator, open **Settings → Marketplace**. On first use, review
   and accept the Marketplace warning to continue.
2. Search for **Siemens SENTRON** and open the integration.
3. Select **Install**, review the version and confirm with **Install**.
4. Restart Home Assistant if prompted. Continue with [setup](#add-the-integration).

### Home Assistant 2026.8–2026.10

1. If you haven’t already done so, [set up HACS](https://hacs.dev/docs/use/).
   Open **HACS** in the Home Assistant sidebar.
2. Search for **Siemens SENTRON** and open the integration.
3. Select **Download** and confirm the latest stable release.
4. Restart Home Assistant, then [add the integration](#add-the-integration).

## Add the integration

If the setup dialog is already open, start at step 3.

1. Open **Settings → Devices & services**.
2. Select **Add integration** and choose **Siemens SENTRON**.
3. Enter the device’s IP address or hostname and the Modbus TCP port (normally
   `502`). Do not include `http://` or `https://`.
4. After the connection succeeds, assign the root and discovered devices to
   Home Assistant areas as required.

Only one config entry can use the same host-and-port combination.

## Manual installation

Copy `custom_components/siemens_sentron` into the `custom_components` directory
of the Home Assistant configuration directory, restart Home Assistant, and
[add the integration](#add-the-integration). For automatic update notifications,
install through the Marketplace or HACS instead.

## Add energy to the Energy Dashboard

1. Open **Settings → Dashboards → Energy**.
2. Under the appropriate energy source, select **Add consumption**,
   **Add grid consumption** or **Add solar production**.
3. Select an active-energy entity with unit `kWh` and a total-increasing state,
   such as an active import or export total supported by the device.
4. Save and allow Home Assistant time to collect statistics.

Reactive energy (`kvarh`) and apparent energy (`kVAh`) are intentionally not
declared as Home Assistant active-energy entities.

For VersiCharge, select **Total charged energy** (`kWh`, total increasing) as
the consumption energy entity. **Charging power** (`W`) supplies live charging
power for dashboards and automations. The integration filters isolated counter
drops and restores its guard state across integration reloads before publishing
values to Home Assistant statistics.

## VersiCharge PV-surplus control

VersiCharge accepts a current command, not a native watt command. The
integration therefore provides one virtual active-power target in `kW` with a
`0.1 kW` step. Each service call converts the target once at nominal `230 V`
and the reported charger phase type, rounds to a whole ampere and writes that
value exactly once. Live voltage and power factor remain monitoring values and
never feed back into the target. The physical minimum is `6 A`, approximately
`1.38 kW` for a charger reported as one-phase or `4.14 kW` for one reported as
three-phase at nominal voltage.

To prevent a Home Assistant service-task backlog, a concurrent charging
command is rejected instead of queued. Power-target writes and resume starts
are rate-limited to one per five seconds; pause and fallback may bypass that
interval but never the concurrent-command guard. Local-only target changes are
throttled separately and do not delay an immediate resume. No delayed immediate
readback or automatic retry is used, and the normal ten-second polling path is
read-only. The separate charging switch pauses with `0 A` and resumes the
remembered kW target. The former direct current target is no longer exposed as
a writable entity.

The phase-mode register is read-only on firmware `2.135` and newer. This
integration uses its stable charger-type value for conversion. Current samples
cannot change a command between one and three phases, and the integration does
not promise or emulate automatic 1/3-phase switching. See the
[VersiCharge guide](VERSICHARGE.md) for the calculation, a Home Assistant
automation example, firmware differences and operational limits.

## Updates and entity IDs

- Create a Home Assistant backup before updating the integration.
- The Marketplace and HACS install published GitHub releases. Restart Home
  Assistant after updating the integration.
- Fresh installations use collision-free English entity IDs scoped to the
  config entry and device, including the Modbus `unit_id`.
- Existing entity IDs, including user-customized IDs, are never renamed
  automatically. Review automations, scripts and dashboards before changing an
  ID manually.

## Write controls and operational safety

- All write-capable switches, buttons, numbers and selects are disabled by
  default. Enable only the individual entity you need and have tested.
- VersiCharge power-target, pause/resume and fallback controls are disabled by
  default. A write is accepted only after a positive Modbus acknowledgement;
  independent register feedback arrives with the next normal read-only poll.
- For PV-only operation, `0 A` fallback current with a `60 s` fallback time is
  the recommended fail-safe starting point. These values are not persistent in
  the charger and must be checked again after a restart or power cycle.
- An OCPP backend or cloud-side charging limit can override or compete with a
  Modbus command. Always base automation feedback on measured charger power,
  not the requested setpoint alone.
- The ECPD permanent-disconnect button is disabled by default. Enabling and
  pressing it can irreversibly disconnect the device.
- A Home Assistant state is never sufficient proof that an electrical circuit
  is safe to work on.
- Validate firmware compatibility, command effects, negative paths and readback
  on an isolated, non-critical installation.
- Read the full [safety and legal notice](../DISCLAIMER.md) before use.

## Troubleshooting

1. Confirm that the device is reachable from Home Assistant on the configured
   TCP port.
2. Ensure no other Modbus client is exhausting the device connection limit.
3. Check the device model, firmware and, for Powercenter child devices, the
   expected unit ID.
4. Restart Home Assistant after an update or if the integration does not appear
   after installation.
5. Enable temporary debug logging and reproduce the issue:

```yaml
logger:
  default: info
  logs:
    custom_components.siemens_sentron: debug
    pymodbus: warning
```

Remove IP addresses, serial numbers and site-specific information before
sharing logs. Use the [bug report form](https://github.com/powerassistant/ha-siemens-sentron/issues/new?template=bug_report.yml)
for reproducible problems or the [device-support form](https://github.com/powerassistant/ha-siemens-sentron/issues/new?template=device_support.yml)
for an additional device or firmware variant.

### Missing icon in the HACS list

The integration includes `brand/icon.png` and `brand/logo.png`, which Home
Assistant supports locally from version 2026.3. Both files are included in the
release ZIP. HACS 2.0.5 still loads its list icons from the older central brand
service. Integrations with existing entries there can display an icon while
newer integrations with local images show a placeholder.

Support for these local images in the HACS list is tracked in
[HACS #5388](https://github.com/hacs/integration/pull/5388). Updating this
integration alone cannot change that HACS behavior. See the
[Home Assistant brand image documentation](https://developers.home-assistant.io/blog/2026/02/24/brands-proxy-api/)
for how the bundled images are used in Home Assistant itself after installation.

## Documentation and support

The download badge totals downloads of `siemens_sentron.zip` across published
releases, starting with `V26.09.10`. It includes updates and repeated downloads;
it does not measure unique users or active installations. Earlier source-based
downloads are not included. Maintainers can follow the
[release workflow instructions](GITHUB_SETUP.md) to prepare the ZIP and
view download counts for individual releases.

- [Known limitations](KNOWN_LIMITATIONS.md)
- [VersiCharge monitoring and PV control](VERSICHARGE.md)
- [Architecture](ARCHITECTURE.md)
- [Entity model](ENTITY_MODEL.md)
- [Security policy](../SECURITY.md)
- [Changelog](../CHANGELOG.md)

The maintainer publishes this as an individual, non-commercial community
project. There is no paid service, support contract, response-time promise or
availability commitment.

## License, liability and trademarks

Copyright (c) 2026 powerassistant. The integration is released under the
[MIT License](../LICENSE) and provided **AS IS**, without warranty or support
commitment. Mandatory law remains unaffected; no license text can guarantee a
complete exclusion of liability in every jurisdiction. See the
[English legal notice](../DISCLAIMER.md), [German summary](../DISCLAIMER_DE.md) and
[third-party notice](../NOTICE.md).

This is a custom community integration and is not part of Home Assistant Core.
Siemens, SENTRON and Powercenter are trademarks of Siemens AG. Product names identify compatibility and do not by themselves imply
official support or endorsement. Home Assistant is a project of the Open Home
Foundation.
