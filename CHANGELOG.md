# Changelog

This changelog covers releases of the `rf-a-core` crate only. Other components in this repository
have dedicated changelogs in their own directories.

## rf-a-core-0.1.0 (2026-12-10)

### Summary

This release adds runtime EL3 mapping windows, expands CPU extension support, and updates the Realm
Management Monitor interfaces. New APIs for core indexing, page tables, and SoC identification are
provided for platform crates.

#### EL3 memory layout and translation

- Ports now use `El3PageTable` and `Platform::PageTable` in place of `IdMap` and
  `Platform::IdMap`. Set `Platform::NON_IDENTITY_VA_RANGE` to map physical addresses outside the
  39-bit EL3 virtual address space through `El3PageTable::map_region_to_pa`. Use
  `OncePageTable::lock` to update the active page table.
- Mapping APIs require the valid, accessed, and EL3 RES1 attribute bits. Unmapping runs without
  allocating and panics if the requested range covers only part of a block mapping. Ports can
  retain empty subtables for reuse or reclaim them with `compact_subtables`.
- Clear recycled page tables before reuse. Use the default linker placement for the page heap in
  host tests so they compile on macOS.
- Set EL3 table walks to Inner Shareable and derive their cacheability from the platform's Normal
  memory attributes. Add barriers and broadcast the EL3 TLB invalidation when switching to the
  runtime table. Use `aarch64-paging` 0.12.3 for live-update TLB fixes.

Patches:

<details>
<summary>Commit list (7)</summary>

- zero page table in IdTranslation::allocate_table ([4beab2c95d](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/4beab2c95d))
- add barriers around switch to runtime page table ([0d020f6ac6](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/0d020f6ac6))
- update aarch64-paging to 0.12.3 ([cfd2e3d972](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/cfd2e3d972))
- set walk cacheability and RES1 in TCR ([87eb0a9140](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/87eb0a9140))
- rename IdMap to El3PageTable ([9b131d4865](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/9b131d4865))
- don't specify page heap link section in tests ([daaf6e227b](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/daaf6e227b))
- add non-identity mapping windows ([e331c4669e](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/e331c4669e))

</details>

#### Platform interfaces and PSCI

- Ports supply `Platform::CoreIndexImpl` for the core count, MPIDR validation, and conversion to a
  linear core index. `PsciPlatformInterface::topology(&self)` lets instances of a shared PSCI
  implementation describe different power-domain topologies.
- `ArchPlatform` supplies the SoC version and revision for `SMCCC_ARCH_SOC_ID` and can also supply
  a name for the 64-bit call.

Patches:

<details>
<summary>Commit list (4)</summary>

- implement platform provided SoC ID ([d7011c61e1](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/d7011c61e1))
- make PsciPlatformInterface::topology() a method ([78a3f49f38](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/78a3f49f38))
- introduce type aliases for commonly used types ([e22b823b21](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/e22b823b21))
- create CoreIndex trait ([f2b9f7e3a0](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/f2b9f7e3a0))

</details>

#### CPU extensions, context switching, and errata

- Add FEAT_UINJ for hardware injection of lower-EL Undefined Instruction exceptions on supported
  CPUs, with software injection as a fallback. Add FEAT_S1PIE, FEAT_S2PIE, FEAT_S1POE, and
  FEAT_S2POE, including lower-EL register access and context handling for world switches. STF checks
  that Secure world writes preserve Normal world permission-register state on FVP.
- Document EL3 Pointer Authentication and make `all_asm!` use the core crate's `pauth` setting when
  expanded in a port crate.
- Errata entries distinguish CPU erratum IDs from CVEs. The architecture service derives SMCCC
  workaround support from the platform errata list. Ports pass the errata platform type to `Arch`
  in place of implementing the former `ArchPlatform` workaround hooks.
  `RevisionVariant::new` takes the major variant first, and range checks now order variants before
  minor revisions.
- On affected cores, save `ICH_VMCR_EL2` from the correct security state and restore `SCR_EL3`
  after applying the workaround on either context path. Synchronize register updates at the end of
  EL3 entry preparation.

Patches:

<details>
<summary>Commit list (13)</summary>

- restore original SCR_EL3 after ICH_VMCR_EL2 workaround ([980da06910](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/980da06910))
- introduce CpuStates::save_world() method ([a46ac908ae](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/a46ac908ae))
- errata management: separate ErratumId and CVE numbers ([517dc1f8e9](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/517dc1f8e9))
- save the right ICH_VMCR_EL2 value ([e6bfa68422](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/e6bfa68422))
- order RevisionVariant by variant first ([b9892951e2](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/b9892951e2))
- move isb to end of prepare_el3_entry ([9cc052e02c](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/9cc052e02c))
- implement arch workarounds using the errata framework ([fd2ec48c57](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/fd2ec48c57))
- simplify non-sel2 config guards ([0689b48d36](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/0689b48d36))
- document Pointer Authentication design ([d266a6d819](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/d266a6d819))
- add support for FEAT_UINJ ([bfc2252f4b](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/bfc2252f4b))
- support permission indirection extensions ([93331c2d40](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/93331c2d40))
- support permission overlay extensions ([8dbab4b00f](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/8dbab4b00f))
- expose whether the pauth feature is enabled through a const ([05ac276c0e](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/05ac276c0e))

</details>

#### Realm Management Extension

- Update Realm Management Interface function IDs and status codes to RMM 2.0-bet3. The RMM
  dispatcher and STF use the same definitions from an internal `rf-a-core` module, removing the
  separate `arm-rmi` dependency.
- Update the RMM-EL3 interface to 2.0 and forward registes `x0`-`x7` to Normal World at
  `RMI_REQ_COMPLETE`.
- Keep the EL2 GIC control registers live across Normal and Realm world switches. Save and restore
  them on switches involving Secure world.
- Implement `RMM_RESERVE_MEMORY` for RMM boot. `RmmdPlatform` now requires `Default` and a
  `reserve_memory` method that allocates from Realm memory. `RMM_EL3_FEATURES` validates the
  feature register index, and unimplemented RMM–EL3 calls return `NOT_SUPPORTED`.

Patches:

<details>
<summary>Commit list (7)</summary>

- update RMI to RMM spec version 2.0-bet3 ([3b2d46a10a](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/3b2d46a10a))
- update RMM-EL3 interface to version 2.0 ([18aeed97d0](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/18aeed97d0))
- don't context switch GICv3 registers on NS<->RL transitions ([9297fc17a7](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/9297fc17a7))
- implement the RMM_RESERVE_MEMORY ABI ([eb4075cb50](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/eb4075cb50))
- return NOT_SUPPORTED on unimplemented ABIs ([f8129a798f](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/f8129a798f))
- fix RMM_EL3_FEATURES implementation ([b2892bd7a2](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/b2892bd7a2))
- move arm-rmi into rf-a-core module ([13a0df84cf](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/13a0df84cf))

</details>

#### Firmware size, stack usage, and performance

- Put the page heap in its own page-aligned linker section to reduce padding from `.bss` alignment.
- With `sel2` disabled, ports allocate a single per-core Normal world context for either SIMD or
  SVE, reducing resident memory use. Secure world keeps a separate SIMD context.
- Pass large PSCI request and power-state values by reference to avoid stack copies. When SPMD
  forwards a PSCI request, let the compiler reuse stack space for the request and FF-A message.

Patches:

<details>
<summary>Commit list (6)</summary>

- optimize padding by moving PAGE_HEAP ([df86fe2db1](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/df86fe2db1))
- split per-world SIMD context ([305d4a6f8e](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/305d4a6f8e))
- move NWd context to platform ([685e2b1136](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/685e2b1136))
- move EL1 context management code ([795ba98b7f](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/795ba98b7f))
- psci: pass large objects by reference where possible ([722b19e2d1](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/722b19e2d1))
- decrease stack usage of Spmd::forward_psci_request ([d951692801](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/d951692801))

</details>

#### Build and developer workflow

- Add publishing metadata for `rf-a-core`, remove its direct build dependency on `rf-a-build`, and
  update the porting guide to use the crate versions. Prepare `rf-a-build` for publication and
  rename its bundled linker script to `rf-a.ld`.
- Fix STF build and Clippy targets with custom output directories, and make the BL31 ELF symlink
  portable across `ln` implementations. Pre-push runs Clippy for each supported unit-test feature
  combination and again checks FVP debug builds without `sel2`.
- Document RF-A's crate organization and proposed release and maintenance processes.

Patches:

<details>
<summary>Commit list (10)</summary>

- remove out-dated info about arm-sysregs ([17b3290ee4](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/17b3290ee4))
- fix clippy errors with RME ([21d090ab34](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/21d090ab34))
- fix output path substitution in Makefile ([0f94a7c464](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/0f94a7c464))
- increase STF memory size ([8d18c40119](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/8d18c40119))
- replace non-POSIX ln -r option ([958c1f73d3](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/958c1f73d3))
- Revert "test(fvp): skip non-S-EL2 FVP debug builds from pre-push script" ([50f4abc22d](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/50f4abc22d))
- document RF-A components and processes ([17e848f918](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/17e848f918))
- run "clippy-test" in tools/pre-push for all test features ([333e1e9d44](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/333e1e9d44))
- prepare the rf-a-build crate for publishing ([cd32215380](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/cd32215380))
- prepare the rf-a-core crate for publishing ([35af77d729](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/35af77d729))

</details>

#### Dependency updates and audits

- Migrate SPMD to `arm-ffa` 0.6.0 while retaining FF-A 1.3.
- Update `arm-sysregs` to 0.5.2 and `arm-gic` to 0.11.0. The Arm crate updates bring in
  `safe-mmio` 0.4.0 with soundness fixes. Update `zerocopy` to 0.8.66 to fix a compiler warning
  that could fail builds on newer Rust toolchains, and refresh dependency audits across the
  workspace.

Patches:

<details>
<summary>Commit list (16)</summary>

- audit arm-firme 0.1.0 ([6652293622](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/6652293622))
- audit aarch64-paging 0.12.3 ([92e035f0ef](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/92e035f0ef))
- audit arm-sysregs and related crates ([2d75da49c6](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/2d75da49c6))
- audit bitflags, thiserror, and thiserror-impl ([c6110e677c](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/c6110e677c))
- update arm-sysregs to 0.5.2 ([53fcd7917c](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/53fcd7917c))
- audit tf-firmware-handoff 0.2.0 ([4d3b4eca1b](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/4d3b4eca1b))
- audit zerocopy and zerocopy-derive 0.8.63 ([62e3d6e0e7](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/62e3d6e0e7))
- audit the latest version of dependencies ([fa74926048](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/fa74926048))
- update dependencies ([a26f0ba86f](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/a26f0ba86f))
- audit new crate versions ([4073f90ecd](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/4073f90ecd))
- audit arm-cci, arm-sp805, arm-tzc, arm-fvp-base-pac, and arm-mhu ([6edd6fccb9](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/6edd6fccb9))
- audit arm-ffa 0.5.0 -> 0.6.0 ([0b5bc22970](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/0b5bc22970))
- update arm-* dependencies ([d56479143c](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/d56479143c))
- update to latest arm-ffa ([da6457f67d](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/da6457f67d))
- audit zerocopy and zerocopy-derive 0.8.66 ([3910379712](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/3910379712))
- update zerocopy to fix compiler warning ([cc22710ce2](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/cc22710ce2))

</details>

#### Other changes

- `LockedWriter` accepts `Send` writers without requiring `Sync`, allowing more drivers to serve as
  log sinks.

Patches:

<details>
<summary>Commit list (2)</summary>

- remove unapplicable license files ([b4dd1b8157](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/b4dd1b8157))
- Remove unnecessary Sync bound from LockedWriter ([93fcfc4f55](https://git.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a/+/93fcfc4f55))

</details>

*For the previous, repository-wide Rusted Firmware-A releases (from `v0.1.0` up to `v0.3.0`), please
refer to [changelog archive](CHANGELOG-ARCHIVE.md).*
