# Changelog

## rf-a-build-0.1.0 (2026-12-10)

### Summary

The first standalone release of `rf-a-build` provides build script helpers for RF-A platform ports.

- Use `Builder` and `configure_build` to set the firmware memory layout and link with the bundled
  linker script. Use `define_linker_symbol` to add platform-specific linker symbols.
- The bundled linker script is now named `rf-a.ld`. It places the page heap in a separate
  page-aligned `.page_heap` section to reduce padding from `.bss` alignment. The page heap remains
  in the range that startup code zeroes.

Patches:

<details>
<summary>Commit list (2)</summary>

- optimize padding by moving PAGE_HEAP ([df86fe2db1](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/df86fe2db1))
- prepare the rf-a-build crate for publishing ([cd32215380](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/cd32215380))

</details>

*This changelog starts with changes after `v0.3.0`. Earlier changes are recorded in the
[changelog archive](../CHANGELOG-ARCHIVE.md).*
