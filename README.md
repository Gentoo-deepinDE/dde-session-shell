# dde-session-shell packaging source snapshot

This repository is not the upstream `dde-session-shell` project.  It is the
build-ready source snapshot shared by the Gentoo DDE overlay and the Ubuntu
`ubuntu-deepinde` PPA.

- Upstream: https://github.com/linuxdeepin/dde-session-shell-snipe
- Snapshot: d287fec5187f0f795bbd25ef8f7ab322fc9b48ee (seven commits after
  the 6.2.2 tag)
- The overlay's LightDM Qt 6 visibility and greeter PAM fallback patches are
  already merged.
- Tests are disabled in the snapshot.

Patches are maintained in
https://github.com/Gentoo-deepinDE/dde-overlay
(`dde-base/dde-session-shell/files/`).  The overlay ebuild and the Ubuntu
package pull this repository's tag directly.

Ubuntu packaging: https://github.com/Gentoo-deepinDE/ubuntu-dde
