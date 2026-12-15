# Matjar till: install checks

Before each release of the Matjar till, its Linux and Windows files are installed here on clean machines:

- **Linux x64**: install as a systemd service, activation, a sale, restart, update, rollback of a release that cannot
  start, then the Debian package; and the release in production updated to the new one with its signed update pack.
- **Windows x64**: the release in production updated to the new one, the till started from the zip, the PowerShell
  scripts, the install as a customer makes it (README.html's command and install.cmd, on files marked as downloaded,
  with Windows' default execution policy), the service install, repair and uninstall, then the MSI (install over a zip install, activation,
  a sale, repair, upgrade, rollback, removal).

**Windows drill** (`windows-drill` workflow, run by hand): a customer's first install of the release in production,
with nothing else: the Windows zip `latest.json` names, downloaded from the downloads site and checked against its
SHA-256, extracted as Explorer does under the Restricted policy, installed with install.cmd; the service starts at
boot, the till answers its version, serves its screens and HTTPS, shows a till code bound to this PC, survives a
restart, and is removed with its data kept.

**Linux drill** (`linux-drill` workflow, run by hand): the same on Ubuntu with the Linux zip, installed with
`sudo bash install.sh` as the help centre says, and removed with `uninstall.sh`.

Each release is uploaded as the pre-release `candidate-<version>`, then checked by the `install-checks` workflow. The
releases that ship are on the Matjar downloads site, not here.

This repository is generated: its source is `tools/install-checks/` in the Matjar repository (ADR-041).
