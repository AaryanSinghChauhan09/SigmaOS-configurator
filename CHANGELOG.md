# Changelog

## Unreleased

### Added

- Add CONTRIBUTING.md (2026-12-02, `a941ecb`)
- Add SECURITY.md (2026-12-02, `d6e818b`)
- Add docs directory (2026-12-02, `3e52879`)
- Add .gitignore (2026-12-02, `191550e`)
- Add CHANGELOG.md (2026-12-02, `abfab15`)
- Add shell CI workflow (2026-11-30, `5d3a5fb`)
- Add missing component files (2026-11-30, `f2f75b2`)
- Add Wiki documentation link to README (2026-11-24, `1820f76`)
- Add AGENTS.md and COMPONENT.tomL for SigmaOS standards (2026-11-23, `e27099b`)
- add jp106 (#24) (2025-09-12, `2a2fa90`)
- Add us dvorak layout (#19) (2025-08-31, `9e5a92b`)

### Fixed

- strict argument validation and usage guards (2026-12-14, `cf4e9bd`)
- Fix support /dev/xv* drives (#20) (2025-09-07, `a79b7d0`)
- Fix logo text (2025-09-02, `c38804d`)
- Fix hostname regexp and error properly (2025-08-31, `cd57733`)
- Fix separation (2025-08-28, `b2724b7`)
- Fix again (2025-08-27, `e4fc201`)
- Fix conditional (2025-08-25, `b720729`)

### Changed

- test+ci: add smoke tests and wire into CI (2026-12-14, `62fa95e`)
- Harden CI: least-privilege permissions, concurrency, job timeout (2026-12-07, `214253c`)
- tools-sigmaos v2.1: dual manifest dep parsing + check command (2026-11-24, `f2f8bda`)
- Upgrade tools-sigmaos.sh to v2 with interconnect commands (2026-11-24, `43e7e35`)
- SigmaOS fork branding (2026-11-23, `3741063`)
- Update README.md (2025-09-14, `4cf87ef`)
- Slim down (2025-09-13, `d6ffb18`)
- Update configurator styling to match new installer (#25) (2025-09-13, `ebb9fc3`)
- Exclude install media as an option to install on (2025-09-10, `f421b8b`)
- Need to use filter when we have the tz, choose when not (2025-09-10, `c1cc932`)
- Use a more reasonable iter time (2025-09-09, `5f840c0`)
- Change spinner to basic tty compatible option (2025-09-02, `ab34fdc`)
- Render logo in green (2025-09-02, `7f93e4f`)
- Prevent error when tzupdate API fails (2025-09-02, `ab89a0a`)
- Always require a password (2025-09-01, `55f118d`)
