# SIA Alarm Systems for Home Assistant, with Lupusec support

Temporary copy of the [SIA integration](https://www.home-assistant.io/integrations/sia)
of Home Assistant 2026.12.3. It is only needed until Home Assistant supports
Lupusec alarm panels.

This is not an official Home Assistant or Lupusec project.

## Why

Lupusec panels send the CRC of a message as 2 binary bytes instead of 4 hex
characters. pysiaalarm 3.2.2 rejects these messages. The fix is proposed in
[eavanvalkenburg/pysiaalarm#97](https://github.com/eavanvalkenburg/pysiaalarm/pull/97).

## Changes compared to Home Assistant

- `manifest.json`: loads pysiaalarm from a fixed commit of
  [schmupu/pysiaalarm](https://github.com/schmupu/pysiaalarm), and has the
  fields that a custom integration needs
- `translations/en.json`: generated from `strings.json`

- `binary_sensor.py`: the code `WR` (water restoral) also resets the moisture
  sensor. Lupusec panels send `WR`, Home Assistant only handles `WH`.

Everything else is unchanged.

## Installation

1. HACS > three dots menu > Custom repositories
2. Add `https://github.com/schmupu/ha-sia` with the type "Integration"
3. Download "SIA Alarm Systems (Lupusec)" and restart Home Assistant
4. Settings > Devices & services > Add integration > SIA Alarm Systems

This integration replaces the built-in SIA integration. An existing SIA entry
is kept. Home Assistant needs access to github.com when it starts, to install
pysiaalarm.

## Lupusec settings

| Format | Address in the panel |
|---|---|
| SIA-DCS | `ip://<account>@<Home Assistant IP>:<port>/SIA` |
| SIA-DCS, encrypted | `ip://<account>@<Home Assistant IP>:<port>/SIA/KEY/<key as hex>` |
| Contact ID | `ip://<account>@<Home Assistant IP>:<port>/CID_SIA` |
| Contact ID, encrypted | `ip://<account>@<Home Assistant IP>:<port>/CID_SIA/KEY/<key as hex>` |

SIA-DCS is recommended. Home Assistant expects a key of 16, 24 or 32 characters
(0-9, A-F). The panel needs the hex code of each of these characters, so its key
is twice as long:

```bash
KEY=$(openssl rand -hex 8 | tr a-f A-F)
echo "Home Assistant: $KEY"
echo "Lupusec:        $(printf %s "$KEY" | od -An -tx1 | tr -d ' \n' | tr a-f A-F)"
```

Set "Number of zones" at least to the highest zone or area number that the panel
sends. Messages for other zones are not shown.

## Removal

When Home Assistant includes both fixes (binary CRC and `WR`), remove this repository in HACS and restart
Home Assistant. The SIA entry is kept and uses the built-in integration again.

## License

Apache License 2.0, see [LICENSE](LICENSE). The code is from
[home-assistant/core](https://github.com/home-assistant/core).
