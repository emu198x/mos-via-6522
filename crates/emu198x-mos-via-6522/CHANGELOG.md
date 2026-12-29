# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.3](https://github.com/emu198x/mos-via-6522/compare/emu198x-mos-via-6522-v0.1.2...emu198x-mos-via-6522-v0.1.3) - 2026-12-29

### Performance

- run the 6522 through many ticks at once

## [0.1.2](https://github.com/emu198x/mos-via-6522/compare/emu198x-mos-via-6522-v0.1.1...emu198x-mos-via-6522-v0.1.2) - 2026-12-29

### Performance

- skip the interface chip's idle work

## [0.1.1] - 2026-12-02

### Changed

- Released from its own repository, [emu198x/mos-via-6522](https://github.com/emu198x/mos-via-6522), with its history. No change to the code since 0.1.0.

## 0.1.0

### Added

- First release under the `emu198x-mos-via-6522` name. Until now the crate was
  `mos-via-6522`, versioned with the Emu198x suite and unpublished; the entries below are from that name.

## [0.2.0](https://github.com/emu198x/emu198x/releases/tag/mos-via-6522-v0.2.0) - 2026-06-04

### Other

- *(release)* independent per-machine versioning, baseline 0.2.0
- Open Emu198x for public release
- fix workspace clippy and test hygiene
- Run rustfmt across the workspace
- VIA 6522 shift register all 7 modes + external CB1 driver
- VIA 6522 ORA-alt + IER bit 7; SID envelope gate-bug
- Tighten 1541 IEC behavior and trace helpers
- Fix VIA IFR reads and 1541 track-zero sense
- Add first C64 BASIC disk autoload path
- Wire first C64 and 1541 IEC bus state
- Format VIA and 1541 sources
- Add VIA and 1541 drive substrate
