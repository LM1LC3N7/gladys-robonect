# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.4] - 2026-12-09

### Changed

- Cover: the official logo of Robonect (with its trademark notice)

## [0.1.3] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.2] - 2026-10-22

### Fixed

- One connection per request: the HTTP client no longer opens a second
  connection after the one whose deadline was checked (`createConnection` was
  ignored); a start can no longer leave on a connection opened after its
  deadline, and a refused connection is reported "unreachable", not
  "timeout".

## [0.1.1] - 2026-10-21

### Added

- Robotic mowers fitted with a Robonect module, read over the local JSON API
  of the module (no cloud), with its user name and password (HTTP Basic, plain
  HTTP on the LAN): one device keyed by the id of the module. Distinct from
  gladys-automower (Husqvarna cloud).
- Mower state (vacuum-cleaner category, with its "Return to dock" button),
  status, status code, mode, stopped, battery, charging, error in progress,
  error code and text, time in the status, mowing hours, distance from the
  base, blade quality, Wi-Fi signal, temperature and humidity, next timer
  start, module reachable.
- Pause and back to the base buttons, never held back (option, start in
  flight, 429/5xx pause, refused credentials, before the first read after a
  restart); a start button off by default ("Allow the start from Gladys"),
  decided on a fresh read, checked again right before sending, refused after
  3.5 s; "sent, without confirmation" when a command may have reached the
  module; a pause reaffirmed if a late start lands after it.
- Reads every 60 s (configurable), never sooner than the interval after the
  last one, even after a restart; failures retried after 1 to 15 minutes; 429
  and 5xx pause, refused credentials block (15 min, 1 h, 6 h), all kept in
  `/data` without any secret.
- The start only on known statuses (parked, mowing stopped, searching,
  charging, sleeping, garage door): any other code refuses; "Start" with
  nothing to lift answers a failure, not a success.
- A module whose status id is a MAC (":" and "-" removed) or missing (the
  serial of `cmd=version`, read once) can be added; the docs say what to
  send when it still does not show up.
- Pause never refused by a configuration saved during its read, no identity
  read when the module was read in the last 10 s; `https://` refused with a
  message; a block without credentials lifted once credentials are typed;
  "connected" right after a restart from the last good read; the error code
  only from the error of the module.
- A module without id whose serial number could not be read is tried again
  after 15 min, 1 h, then every 6 h (a 429/5xx pauses the reads), with a
  status saying so; another serial seen before a start is forgotten so the
  next read identifies the module again; one write to `/data` per read.
- "Test the connection" button; documentation in English and French;
  `LICENSE` and `THIRD_PARTY_NOTICES.md` shipped in the image.

[Unreleased]: https://github.com/LM1LC3N7/gladys-robonect/compare/v0.1.4...HEAD
[0.1.4]: https://github.com/LM1LC3N7/gladys-robonect/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/LM1LC3N7/gladys-robonect/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-robonect/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-robonect/releases/tag/v0.1.1
