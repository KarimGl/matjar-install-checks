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

**Update drill** (`update-drill` workflow, run by hand): a shop's update. The release before the one in production is
installed as a customer does, then updated with the signed pack that `stable.pack` (the channel every till reads) names,
as the help centre says. The pack's SHA-256 and size are checked against the channel, a withdrawn version fails the
drill, and the till must run the new version with its screens and HTTPS served and keep the same till code. The same
pack offered again is refused. Linux and Windows run side by side; the release to update from is the highest earlier
one still on the downloads site, or the `previous` input. With `channel: pilot` it updates with `pilot.pack`, the release
only the pilot tills are offered, before `till-offer.sh` gives it to every till.

Each release is uploaded as the pre-release `candidate-<version>`, then checked by the `install-checks` workflow. The
releases that ship are on the Matjar downloads site, not here.

This repository is generated: its source is `tools/install-checks/` in the Matjar repository (ADR-041).
