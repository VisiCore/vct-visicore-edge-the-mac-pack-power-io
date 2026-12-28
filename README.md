# VisiCore - The Mac Pack Extension (Power)

[![Latest release][badge-latest]][latest] [![License][badge-license]][license]

## About this Pack

This extension adds battery health and thermal readings from Macs to
[VisiCore - The Mac Pack][core]. You can also use it alone, or with the
[GPU extension][gpu]. Each Source runs one standard macOS command, and is off by
default.

## Deployment

1. Turn on the Sources you need.
2. Route the events to your Destination by `__packsource`.

Every Source sets `__packsource` to the Pack ID and the Source name without
`vct_in_`, for example `vct-visicore-edge-the-mac-pack-power-io.macos_battery`.

Don't select this Pack as a Pipeline in one of your Routes. Its events would be
processed twice.

## Sources

| Source | Command | Default interval |
| --- | --- | --- |
| `vct_in_macos_battery` | `system_profiler -json SPPowerDataType` | Every 300 seconds |
| `vct_in_macos_thermal` | `pmset -g therm` | Every 60 seconds |

Battery events include the serial numbers of the battery and charger in `_raw`.

## Fields

Battery events get `battery_charge_percent`, `battery_charging`,
`battery_cycle_count`, `battery_health_percent`, and `battery_condition`. Macs
without a battery have none of these.

Thermal events show conditions that slow the CPU, as text in `_raw`. A Mac that
hasn't recorded any says so. macOS doesn't report them on every model.

All events also get standard [OCSF][ocsf] fields for the product and operating
system.

### If you use Splunk

Set `vct_enable_splunk_fields` to `true` to add an `index`. It is `os` by
default; change it with `vct_index_health`.

This also sets the `sourcetype`, which is always the `datatype`. These events
have no `datatype` by default. To set one, add a `datatype` field to
the Source.

## Upgrades

See [Upgrade an Existing Pack][upgrade] in the Cribl docs.

## Release Notes

### Version 0.8.4 - 2026-12-28

- Initial release
- Two Sources: battery and thermal conditions
- Named battery fields, OCSF fields, and optional Splunk fields
- Sample events for every Pipeline. Personal details are replaced with example
  values.

## Authors

- Jacob Evans - <jevans@visicoretech.com>
- VisiCore Tech - <CriblPacks@VisiCoreTech.com>

## Contributing to the Pack

Open an issue or a pull request in the [GitHub repository][repo], or email
<CriblPacks@VisiCoreTech.com>. VisiCore Tech supports this Pack on a
best-effort basis.

## License

This Pack uses the following license: [Apache 2.0][license].

[badge-latest]: https://img.shields.io/github/v/release/VisiCore/vct-visicore-edge-the-mac-pack-power-io
[latest]: https://github.com/VisiCore/vct-visicore-edge-the-mac-pack-power-io/releases/latest
[badge-license]: https://img.shields.io/github/license/VisiCore/vct-visicore-edge-the-mac-pack-power-io
[license]: https://github.com/VisiCore/vct-visicore-edge-the-mac-pack-power-io/blob/main/LICENSE
[core]: https://github.com/VisiCore/vct-visicore-edge-the-mac-pack-io
[gpu]: https://github.com/VisiCore/vct-visicore-edge-the-mac-pack-gpu-io
[ocsf]: https://schema.ocsf.io/
[repo]: https://github.com/VisiCore/vct-visicore-edge-the-mac-pack-power-io
[upgrade]: https://docs.cribl.io/edge/packs/#upgrading
