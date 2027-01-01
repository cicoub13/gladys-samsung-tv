# Changelog

All notable changes to this integration are documented here. This project
follows [Semantic Versioning](https://semver.org/) and the
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) format.

## [Unreleased]

## [1.1.6] - 2027-01-01

### Changed

- Maintenance release: dependency and build updates, no functional change.

## [1.1.5] - 2026-12-18

### Security

- BusyBox is upgraded in the Docker image, which fixes a heap buffer overflow
  in `wget` (CVE-2026-124747).

## [1.1.4] - 2026-11-30

### Changed

- Maintenance release: dependency and build updates, no functional change.

## [1.1.3] - 2026-11-30

### Changed

- Maintenance release: dependency and build updates, no functional change.

## [1.1.2] - 2026-10-28

### Changed

- Maintenance release: dependency and build updates, no functional change.

## [1.1.1] - 2026-10-13

### Fixed

- **Power, volume and mute changed with the remote now show up in Gladys.**
  The TVs were never read back, so Gladys only knew what it had set itself.
  They are now refreshed at the "Refresh interval" of the integration settings
  (30 seconds by default), TVs already created included: no new scan needed. A
  TV woken up by Wake-on-LAN is now shown as on within that interval.
