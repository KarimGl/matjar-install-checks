# Matjar till: install checks

Before each release of the Matjar till, its Linux and Windows files are installed here on clean machines:

- **Linux x64**: install as a systemd service, activation, a sale, restart, update, rollback of a release that cannot
  start, then the Debian package; and the release in production updated to the new one with its signed update pack.
- **Windows x64**: the release in production updated to the new one, the till started from the zip, the PowerShell
  scripts, the service install, repair and uninstall, then the MSI (install over a zip install, repair, upgrade,
  rollback, removal).

Each release is uploaded as the pre-release `candidate-<version>`, then checked by the `install-checks` workflow. The
releases that ship are on the Matjar downloads site, not here.

This repository is generated: its source is `tools/install-checks/` in the Matjar repository (ADR-041).
