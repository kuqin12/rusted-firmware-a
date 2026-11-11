# Proposal: RF-A components and processes

# Overview

> **Document status**
>
> This document describes existing components and practices alongside proposed processes and longer
> term plans. The proposed approach is expected to evolve as we prepare the first RF-A release and
> vendors begin to adopt RF-A on different platforms. We will revisit this document based on the
> experience gained from putting these principles into practice.

![Proposed RF-A component organization and dependencies][1]

**Legend**

- Green: library crates controlled by the core maintainers.
- Orange: binary crates controlled by the core maintainers.

| Component | Crate type | Versioning | Component release | Testing | Review | Dependency audit |
| --- | --- | --- | --- | --- | --- | --- |
| Arm Firmware Crates | Library | Semantic versioning | As needed | Unit tests | Crate maintainers | — |
| `rf-a-core` | Library | Semantic versioning | As needed | Unit and development platform tests | Core maintainers | Core maintainers |
| `rf-a-build` | Library | Semantic versioning | As needed | Unit and development platform tests | Core maintainers | Core maintainers |
| `rf-a-arm-common` | Library | Semantic versioning | As needed | Unit and development platform tests | Core maintainers | Core maintainers |
| `rf-a-fvp` | Binary | Release cycle driven | Part of platform release | Build tests, STF, TFTF | Core maintainers | Core maintainers |
| `rf-a-fvp-basev2` | Binary | Release cycle driven | Part of platform release | Build tests, STF, TFTF | Core maintainers | Core maintainers |
| `rf-a-qemu` | Binary | Release cycle driven | Part of platform release | Build tests, STF, TFTF | Core maintainers outside Arm | Core maintainers outside Arm |
| `rf-a-platform-*` | Binary | Release cycle driven | Part of platform release | Build tests, STF, TFTF | Platform owner | Platform owner |
| `rf-a-secure-test-framework` | Binary | Release cycle driven | Part of platform release | N/A | Core maintainers | Core maintainers |

# RF-A components

## Arm Firmware Crates

These library crates are hosted on trustedfirmware.org (tf.org) under the
[arm-firmware-crates namespace][2] and provide support for various Arm IPs and protocols. They are
published to [crates.io][3], making them available for use in any Rust project.

## Rusted Firmware-A repository

This [repository][4] is hosted on trustedfirmware.org and contains multiple crates. Its main
component is the `rf-a-core` crate, which contains the platform-agnostic core logic of RF-A and
provides interfaces for implementing platform support.

The repository contains the Base AEM FVP, Base V2 AEM FVP and QEMU development platforms, which are
used for validation during RF-A development. It also contains `rf-a-arm-common`, a crate with
reusable building blocks for Arm platforms.

It also contains the Secure Testing Framework (STF), which supports the development platforms. There
are plans to make this project platform agnostic.

## Rusted Firmware-A platform repositories (planned)

These repositories would contain platform ports that are not considered development platforms but
are still part of the trustedfirmware.org ecosystem. In TF-A, such ports currently live in the main
repository. Moving them into separate repositories would help maintain a clean platform interface,
simplify reviews, and improve versioning and tagging.

Each vendor would have a repository on trustedfirmware.org or another public hosting service
containing as many crates as needed to support its platform variants. Repositories hosted outside
trustedfirmware.org can participate in tf.org Firmware-A bundle releases if they meet the
[platform maintenance criteria](#platform-maintenance).

## Private platform repository

Vendors can maintain their own private platform implementations.

# Crate types

- **Library crate:** Rust crate that provides shared functionality to other crates but does not
  produce a binary executable.
- **Binary crate:** Rust crate that produces a binary executable.

See [Packages and Crates][5] in The Rust Programming Language.

## Versioning

### Rust crate versioning

Rust crates use [semantic versioning][6], with versions in `major.minor.patch` format.

For crates at `0.y.z` where `y > 0`, Cargo treats a minor-version change as potentially breaking and
a patch-version change as compatible. At `0.0.z`, each patch-version change is potentially breaking.
After `1.0.0`, breaking API changes require a major-version bump, compatible API additions use the
minor version, and compatible bug fixes use the patch version.

Following these rules is particularly important for library crates used as dependencies by other
projects. Cargo can then update dependencies to a compatible version automatically. For example,
`cargo update` may update a dependency from `0.2.1` to `0.2.4` without changes to the dependent
project. It will not automatically update that dependency to `0.3.0`, which may contain breaking
changes.

See the Cargo documentation on [specifying dependencies][7] and [SemVer compatibility][8].

### RF-A versioning policy

- Library crates use semantic versioning, where external API changes determine the required
  version bump.
  - Library crates are published to crates.io, and a corresponding tag is created in the RF-A
    repository following the `rf-a-core-1.2.3` pattern.
  - Correct semantic versioning can be checked in CI or locally using [cargo-semver-checks][9].
  - Reserve patch-version increments for LTS fixes (see below). Use versions of the form `x.y.0` for
    regular releases. This policy still needs to define how to version a bug-fix-only release
    outside LTS.
- Binary crates represent platform deployments and do not expose a public API in the same sense as
  library crates, so they do not need to follow semantic versioning.
  - Binary crates are not published to crates.io.
  - The `Cargo.toml` [metadata table][10] can be used for custom version names like `2026.10` if
    needed.
  - The repository is tagged on release, and that marks the version of these crates.
  - RF-A platform releases provide a working snapshot of tf.org components, including RF-A, Hafnium,
    and TFTF.

## Component release

- Arm Firmware Crates are released as usual, typically when an RF-A feature requires new
  functionality in a crate since RF-A is their primary consumer.
- Library crates are released as needed, when enough features have accumulated or a dependent
  project (such as a platform) needs a release.
- `rf-a-core`, `rf-a-arm-common` and `rf-a-build` may be released along with a tf.org Firmware-A
  bundle release if there are unreleased changes on the main branch.
  - These crates are likely to be released periodically (about monthly) between tf.org Firmware-A
    bundle releases, so platform owners can update to a reasonably up-to-date version.
  - `rf-a-core` should include a changelog listing breaking changes to help platform maintainers
    update their dependency version.
  - Breaking changes can be flagged in commit messages through Conventional Commits' `!` notation to
    help automate the changelog.
- Binary crates are released as part of the [tf.org Firmware-A bundle release][11].

## Testing

- The Arm Firmware Crates, the core library, and the development platforms have an established
  testing pipeline, and each commit is tested in the CI.
- Each change in `rf-a-core` is tested using the development platforms included in the
  `rusted-firmware-a` repository.
- External platforms (platforms outside the `rusted-firmware-a` repository) are tested independently
  through their own CI jobs. Each platform's Cargo.lock pins its RF-A dependency, so changes to
  `rf-a-core` do not affect external platforms until their dependencies are explicitly updated.
  Consequently, changes to rf-a-core do not require automatic testing of external platforms.
- Daily jobs for both development and external platforms are recommended to catch compatibility issues
  with components such as TFTF and Hafnium.

## Review

Review responsibilities are listed in the [table above](#overview). Core maintainers are developers with +2
rights in the `rusted-firmware-a` repository. New core maintainers will be elected following the
[tf.org-wide rules][12] and [Contributing to RF-A](CONTRIBUTING.md).

## Dependency audit

`cargo vet` is used to audit the dependencies of the RF-A crates. Dependency audit responsibilities
are listed in the table above. Platform repositories can import audits from the RF-A repository, and
platform maintainers can extend them with platform-specific crate audits.

If a new version of a dependency is needed by one of the components of the `rusted-firmware-a`
repository as well as by an external platform, it should be audited in the main `rusted-firmware-a`
repository to avoid duplicate work.

# Processes

## Daily `rf-a-core` development

- The core maintainers and external contributors make changes in the core library and keep the
  development platforms in a working state.
  - Changes breaking the platform API should have a narrow scope: only the required `rf-a-core`
    changes and development platform adjustments. The goal is to provide clear reference patches
    that external platform maintainers can apply in their repositories.
- The core maintainers **do not** make changes in the external platform repositories.
- Release `rf-a-core` when a dependent project needs an unreleased feature or enough features have
  accumulated. Also release it before a tf.org Firmware-A bundle release if it has unreleased
  changes.

## Managing contributions and feature requests

Platform maintainers may contribute to `rf-a-core` or request features. How these changes are
handled depends on how broadly applicable or controversial they are and whether they affect the
public API. Ideally, core maintainers are involved early. Commit messages should clearly explain
the motivation for a change and include any justification required below. Discuss controversial
changes with core maintainers on the [RF-A mailing list][13]. For major architectural changes
requiring a complete design review, prepare a design document and/or organize a presentation at the
[TF-A public tech forum][14].

| Change type | Description | Example | Contains public API change | Coordination required |
| --- | --- | --- | --- | --- |
| Bug fix | Changes only the internals of a component to match its intended behavior. | Fix a service that returns an incorrect status code. | No | No, but contributors are encouraged to include a unit test that reproduces the bug. |
| Adding a trait implementation | Implements an existing public trait from `rf-a-core`. | Implement `Cpu`, `CpuExtension`, or `Erratum`. | Yes, usually compatible | No |
| Adding a function to the public API | Adds a public function to an existing `impl` block of a public type. | Add `route_interrupt` to `Gic`. | Yes, potentially breaking | The contributor must justify the function and check for name collisions. |
| Adding an item to a public trait with a default implementation | Adds a function or constant to a public platform trait or another trait. | Add a hook to `PsciPlatformInterface`. | Yes, potentially breaking | The contributor must justify the item and check for name collisions. |
| Changing an existing public trait signature | Changes or removes an existing trait item's signature. | Add a parameter to `Cpu::reset_handler()`. | Yes, breaking | The contributor must explain why this is necessary and align the development platforms with the new trait signature.<br>This rule is flexible until the 1.0 release. |
| Major architectural change | Affects significant parts of `rf-a-core`. | Add support for GIC v5. | Probably yes | Requires a complete design review. |
| Change for a single platform | Changes core behavior for one platform. | The platform only wants to use secure and realm worlds. | Yes | Keep the change in platform code where possible. Otherwise, propose a general extension to the core platform interface upstream; use a platform-specific `rf-a-core` fork only as a last resort. |

## Platform maintenance

Platform maintainers work in separate repositories, which they manage independently. They rely on
the released `rf-a-core` version and update as they want.

Criteria for including a platform in a tf.org Firmware-A bundle release:

- The platform must use the latest `rf-a-core` version.
- The platform must be tested, preferably using tf.org infrastructure. Alternatively, the vendor
  can have its own testing infrastructure.
- The platform repository must be public, preferably hosted on trustedfirmware.org or elsewhere.
- The platform hosted outside of trustedfirmware.org must follow the same tag naming and versioning
  schemes as other repositories in the tf.org Firmware-A bundle release.

## tf.org Firmware-A bundle release

1. Release `rf-a-core x.y.z-rc0`.
2. Publish it to crates.io.
3. Platform maintainers update to the new `rf-a-core` release and adapt to any API changes.
4. Test platform crates.
5. If there is an issue in the core, make a fix in `rf-a-core`, release `x.y.z-rc[n+1]`, then return
   to step 2.
6. Update the release testing document to list all supported platforms, the `rf-a-core` version each
   uses, the testing conducted, and the results. Include links to all participating platform
   repositories in the RF-A release documentation, including those hosted outside
   trustedfirmware.org.
7. Tag repositories following the tf.org Firmware-A bundle release versioning scheme.

## LTS release

- Mark an `rf-a-core` release as LTS. Apply future security fixes on a branch created from its
  release tag. LTS releases increment only the patch version and contain no new features.
- If needed, follow the same process for the Arm Firmware Crates.
- Platforms create an LTS branch where they only pull `rf-a-core` LTS releases or make security
  fixes in the platform-specific code.


## Security incident handling

Security incidents in library crates should be reported on [RustSec][15]. This ensures downstream
projects get a notification in case of a security issue.

[1]: images/repos_and_crates.svg
[2]: https://review.trustedfirmware.org/admin/repos/q/filter:arm-firmware-crates
[3]: https://crates.io/teams/github:trustedfirmware:trustedfirmware-rust
[4]: https://review.trustedfirmware.org/plugins/gitiles/RF-A/rusted-firmware-a
[5]: https://doc.rust-lang.org/book/ch07-01-packages-and-crates.html
[6]: https://semver.org/
[7]: https://doc.rust-lang.org/cargo/reference/specifying-dependencies.html
[8]: https://doc.rust-lang.org/cargo/reference/semver.html
[9]: https://crates.io/crates/cargo-semver-checks
[10]: https://doc.rust-lang.org/cargo/reference/manifest.html#the-metadata-table
[11]: https://trustedfirmware-a.readthedocs.io/en/latest/about/release-information.html
[12]: https://general.docs.trustedfirmware.org/en/latest/generic_processes/project_maintenance_process.html
[13]: https://lists.trustedfirmware.org/mailman3/lists/rusted-firmware-a.lists.trustedfirmware.org/
[14]: https://www.trustedfirmware.org/meetings/tf-a-technical-forum/
[15]: https://rustsec.org/

---

_Copyright The Rusted Firmware-A Contributors._
