# Changelog

All notable changes to this integration are documented here. This project
follows [Semantic Versioning](https://semver.org/) and the
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) format.

## [Unreleased]

### Security

- The Docker image is now based on Alpine 3.25, which fixes the BusyBox and
  OpenSSL vulnerabilities of the previous base image.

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
