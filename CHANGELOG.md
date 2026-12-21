# Changelog

## Unreleased

### Added

- Add CONTRIBUTING.md (2026-12-02, `6356050`)
- Add SECURITY.md (2026-12-02, `3099cac`)
- Add docs directory (2026-12-02, `9598256`)
- Add CHANGELOG.md (2026-12-02, `758f8ed`)
- Add Wiki documentation link to README (2026-11-24, `e1e6b9e`)
- Add AGENTS.md and COMPONENT.tomL (2026-11-23, `b7bd28d`)

### Fixed

- Fix error checking in XcbKeyboardBackend::initLayouts() (2026-08-01, `f62b7ba`)
- show dark fallback background when image fails to load (2026-06-04, `d7f8b02`)
- Fix index check for UserModel (2025-03-26, `9e51fa0`)
- Fix for issue  Suspicious code in PamHandle::end #1990 (2024-10-15, `942e173`)

### Changed

- tools-sigmaos v2.1: dual manifest dep parsing + check command (2026-11-24, `e6dbb15`)
- Upgrade tools-sigmaos.sh to v2 with interconnect commands (2026-11-24, `7a3d12f`)
- SigmaOS fork branding (2026-11-23, `1ef46a0`)
- Don't quit when the last window closes (2026-08-12, `da0b64d`)
- Applied recommended changes after review (2026-08-15, `52efe99`)
- Always try to load last user (2026-08-13, `a7c324c`)
- Update Romanian translation (2026-03-05, `bc9eee8`)
- Update Kazakh translation (2026-01-16, `ddae4d9`)
- sddm.service: conflicts with kmsconvt@ttyX (2026-03-26, `6f082f4`)
- also reuse session created by sddm-autologin (2025-11-01, `dfa5315`)
- fixed wrong string literal assignment (2025-08-18, `662a409`)
- Update Arabic Translation (#2067) (2025-05-25, `08a4a77`)
- Do not manage setCursor with startProcess as latter adds X-specific logic (2025-04-30, `4fe234b`)
- Delete QProcess objects only after waiting for process termination (2025-04-30, `03e2264`)
- xorg-user: Allow overriding -verbose Xorg option (2025-04-29, `1249825`)
