# Changelog

All notable changes to the Pushover integration for Gladys Assistant.

## [Unreleased]

## [0.1.9] - 2027-01-01

### Security

- The `ws` WebSocket library is updated to 8.23.4, which fixes two denial of
  service vulnerabilities (GHSA-rx28-c24h-x234, GHSA-w7p6-25gg-jppr).

## [0.1.8] - 2026-12-18

### Security

- The Docker image is now based on Alpine 3.25, which fixes the BusyBox and
  OpenSSL vulnerabilities of the previous base image.
- The `ws` WebSocket library is updated to 8.23, which fixes a memory-exhaustion
  denial of service (GHSA-37g9-w4hg-h9qr).
- BusyBox is upgraded in the Docker image, which fixes a heap buffer overflow
  in `wget` (CVE-2026-124747).

## [0.1.7] - 2026-11-30

### Fixed

- The container image is rebuilt on a patched Alpine base (musl 1.2.6-r3,
  zlib 1.3.2-r1), replacing a base affected by published security
  advisories. No functional change.

## [0.1.6] - 2026-10-28

### Changed

- Maintenance release: dependency and build updates, no functional change.

## [0.1.5] - 2026-10-13

### Changed

- Maintenance release: dependency and build updates, no functional change.

## [0.1.4] - 2026-10-13

### Changed

- Maintenance release: dependency and build updates, no functional change.

## [0.1.3] - 2026-10-08

### Changed

- The integration now appears under the "Cloud" filter of the Gladys
  integration catalog.

## [0.1.2] - 2026-10-03

### Fixed

- A Pushover user key refused by Pushover is no longer tried again for 10
  minutes, and nothing is sent once the monthly quota is used up until it
  resets: repeated refusals could get the Gladys IP address temporarily blocked
  by Pushover.
- Camera images get 8 seconds to upload instead of 4, so a large image on a
  modest Internet connection is no longer lost.
- The connection status keeps showing the messages left this month once
  Pushover works again after an error.

## [0.1.1] - 2026-10-03

### Added

- First version: Gladys messages and camera images delivered to the Pushover
  apps. The administrator enters the Pushover application token, each user
  enters their own user key (and, optionally, the devices to target) in "My
  account".
