# Upstream firmware baseline

This repository tracks the public Rust firmware project for the Radtel RT-880 / iRadio UV-98 Plus as a Git submodule:

- Upstream: https://github.com/YaziAranea/RT880-UV98-Rust-Firmware
- Integrated path: `upstream/RT880-UV98-Rust-Firmware`
- Pinned upstream commit: `104f77e89cddeaf88909af37405f9af98e0f4f15`
- Upstream release at the time of integration: R59.2
- Upstream project license: MIT for original project code and documentation.

## Why this is a submodule

The upstream repository is retained as a separate, pinned source tree so its authorship, history, notices and upstream changes remain traceable. This is an initial source integration, not yet a port, merge, hardware qualification or endorsement of a flashable build.

Clone this repository with the upstream source included:

```sh
git clone --branch development --recurse-submodules https://github.com/glucosedaten/iRadio-Community-FW.git
```

If the repository was cloned without submodules:

```sh
git submodule update --init --recursive
```

## Important hardware and safety status

The upstream project labels the firmware PRE-ALPHA / experimental. It targets an investigated AT32F423 board profile and explicitly requires checking the exact board revision and preserving the radio's original firmware, calibration and NOR backups before any flash operation.

Do not flash this baseline just because the model name matches. First identify and verify the exact UV-98 Plus hardware revision, RF front-end, pin mapping, display, key matrix, bootloader and calibration flow on the physical radio.

The upstream README and getting-started guide are the controlling references for the pinned revision. The firmware is not yet qualified by this community repository.

## Licensing

The upstream MIT license applies to the upstream project's original code and documentation and must be preserved with the copyright and permission notice. Third-party files, fonts, dependencies and reference material retain their own licenses and notices. Review the upstream `LICENSE`, `THIRD-PARTY-NOTICES.md`, dependency license inventory and the notices within the submodule before redistributing any build.

This repository's own changes must not be represented as upstream work. Keep attribution and record the exact upstream commit used for every release.
