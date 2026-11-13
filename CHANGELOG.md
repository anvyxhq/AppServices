# Changelog

All notable changes to this package are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the package follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Privacy manifest (`PrivacyInfo.xcprivacy`) declaring the required-reason APIs the package uses
- App Tracking Transparency consent flow (closes line 214)
- Deterministic A/B experiments with flag override
- BatchingAnalytics with offline retry queue

### Changed

- Anvyx* module (split from Application)
