# Changelog

## v0.1.2 - 2026-11-12

System updates work again: an installed hos no longer fails the whole
`xbps-install -Su` when Void updates its runit package. The image is
rebuilt on today's Void packages, with fixes in the editor, the
terminal, the window manager and mail.

### hos

- Updating an installed system failed with "failed to extract file
  `./var/service': Directory not empty" as soon as a runit update was
  among the packages, and took every other update down with it. xbps
  is now told to leave `/var/service` alone, and the build checks that
  it stays that way.
- From this release on, every version comes with this changelog, and
  the repository records exactly which tool commits and package
  versions an image holds (`MANIFEST`).

### Tools

- **hed** 2.0.2: fixed a crash when lines were deleted in one window
  while a second window on the same buffer had its cursor beyond the
  new end.
- **hterm**: the shell now starts at the size the window manager gave
  the window. In a narrow tile, zsh used to draw its first prompt for
  the wrong width and leave a stray `%` on screen.
- **hwm**: with mirrored or overlapping monitors, a key press no
  longer hands the workspace back to the first monitor and takes the
  focus off the window you were in.
- **hml**: a gateway between the local mailboxes and your real
  accounts, in both directions.

### Packages

This is the first release with a recorded package list, so there is no
comparison with v0.1.1; later releases list what changed. The image
holds 553 Void packages, among them:

- Linux 6.18.63, linux-firmware 20260810
- Mesa 26.2.6, xorg-server 21.1.25, PipeWire 1.6.10
- WebKitGTK 2.50.4 (hweb's engine)
- glibc 2.41, GCC 14.2.1, git 2.56.1
- OpenSSL 3.6.5, OpenSSH 10.6p2, curl 8.22.0, sudo 1.9.17p2

### Updating

A system installed from v0.1.1 or earlier needs the fix put in place
by hand once, because the broken update cannot deliver it:

    echo noextract=/var/service | sudo tee /etc/xbps.d/05-hos-noextract.conf
    sudo xbps-install -Su

Reboot afterwards to run the new kernel.
