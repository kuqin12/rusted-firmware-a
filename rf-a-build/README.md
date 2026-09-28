# RF-A Build Helpers

This crate provides build script helpers for Rusted Firmware-A (RF-A), a Rust implementation of Arm
EL3 runtime firmware.

Platform ports should use this crate to configure the firmware memory layout and link against the
linker script provided by this crate.

## License

The project is provided under the BSD-3-Clause license, see [LICENSE][1]. Contributions to this
project are accepted under the same license and must also be made under the terms of the
[Developer Certificate of Origin][2], confirming that the code submitted can (legally) become part
of the project.

## Contributing

See the [contribution guidelines][3] of RF-A.

## Providing feedback

We welcome your feedback on this project! You can contact us through:

- the [RF-A mailing list][4];
- the `trustedfirmware` Discord server, on the [#rusted-firmware-a][5] channel.

If you want to report an issue, request a feature or simply take a look at the on-going and future
work items, please head to our [Github issues][6].

## Arm trademark notice

Arm is a registered trademark of Arm Limited (or its subsidiaries or affiliates).

This project uses some of the Arm product, service or technology trademarks, as listed in the
[Trademark List][7], in accordance with the [Arm Trademark Use Guidelines][8].

Subsequent uses of these trademarks throughout this repository do not need to be prefixed with the
Arm word trademark.

[1]: ./LICENSE
[2]: https://developercertificate.org
[3]: https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a.git/+/refs/heads/main/docs/CONTRIBUTING.md
[4]: https://lists.trustedfirmware.org/mailman3/lists/rusted-firmware-a.lists.trustedfirmware.org/
[5]: https://discord.com/channels/1106321706588577904/1399339854948601856
[6]: https://github.com/RustedFirmware-A/rusted-firmware-a/issues
[7]: https://www.arm.com/company/policies/trademarks/arm-trademark-list
[8]: https://www.arm.com/company/policies/trademarks/guidelines-trademarks

---

_Copyright The Rusted Firmware-A Contributors_
