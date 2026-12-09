# Changelog

## v0.1.4 - 2026-12-09

Every hackable tool now carries a real version number, and the
assistant, hai, takes its biggest step yet: it can log in to MCP
servers, remembers facts across conversations and no longer stops to
ask before each command. Rebuilt on today's Void packages, Linux
6.18.67 among them.

### Tools

- **hai** 0.0.0.14 → 0.1.0:
  - MCP servers that need a login work: `hai mcp add NAME URL` adds
    one and opens the sign-in in hweb, `hai mcp auth NAME` logs in
    again, `hai mcp remove NAME` drops it; tokens refresh on their own.
    An MCP server's tools load only when the agent needs them, so a
    big server no longer weighs on every request.
  - Auto is now the default mode: the agent runs tools without asking
    (the deny list still holds). `hai mode ask`, or `autonomous = 0`
    in hai.conf, brings the questions back.
  - Memory: facts the agent saves are kept across conversations.
  - Better at long work: the conversation is measured against the
    model's window, old tool output is pruned and long sessions are
    summarized instead of cut off; project instruction files are read
    the way Claude Code reads them.
  - Safer coding tools: `apply` asks before writing and refuses a
    patch that is already applied, and edits cannot clobber each
    other.
  - `haid` can sleep and wake: new work pauses, and a restart is
    survived.
  - A Go port of hai is in the tree; the image still runs the C one.
- **hwm** 0.1.0.22 → 0.1.1: Print takes a screenshot with flameshot,
  which is not part of the image - `sudo xbps-install flameshot` to use it.
- **hml** 0.2.0.14 → 0.2.1: ships a skill that teaches AI agents to
  read, search, tag, reply and send mail with hml.
- **hed** 2.0.3, **hmenu**, **hnd**, **hsm**, **hterm**, **htray**,
  **hws** 0.1.1, **hbg**, **hstt**, **hweb** 0.1.0: tagged releases of
  what v0.1.3 already shipped, no code changes.

### Packages

- Linux 6.18.67, libgcrypt 1.12.4, liblzma 5.8.5, libusb 1.0.30,
  libpaper 2.3.0, and CUPS and Ghostscript rebuilds.

### Updating

- `sudo xbps-install -Su`, then reboot for the new kernel.

## v0.1.3 - 2026-12-06

System updates work again: an installed hos no longer fails the whole
`xbps-install -Su` when Void updates its runit package. Switching
windows in hwm is smooth on machines where it used to lag, and the
image is rebuilt on today's Void packages, Linux 6.18.66 among them.
v0.1.2 went out without release notes; this entry covers both.

### hos

- Updating an installed system failed with "failed to extract file
  `./var/service': Directory not empty" as soon as a runit update was
  among the packages, and took every other update down with it. xbps
  is now told to leave `/var/service` alone, and the build checks that
  it stays that way.
- Laptops get low-battery warnings (batsignal) and a clean poweroff at
  3% instead of running flat (new in v0.1.2).
- The display key and the media keys now work out of the box:
  autorandr and playerctl, which hwm's bindings run, are part of the
  image.
- Every version now comes with this changelog, and the repository
  records exactly which tool commits and package versions an image
  holds (`MANIFEST`).

### Tools

- **hwm** 0.1.0.19 → 0.1.0.22: the scroll animation when switching
  windows used to lag and stutter on some machines (an uncomposited
  NVIDIA X server took up to 0.7 s to finish a 0.2 s glide); it now
  sends one frame per refresh and only what changed, and lands on
  time. The frame rate is `animhz` in `config.h`. New keys: Super+W
  opens the wifi menu, Super+Shift+D and the Display key re-detect
  monitors with autorandr. With mirrored or overlapping monitors, a
  key press no longer takes the focus off the window you were in.
- **hmenu** 0.1.0.16 → 0.1.0.18: a wifi mode over NetworkManager —
  connect, disconnect, forget, hidden networks.
- **hed** 2.0.2 → 2.0.2.6: mail shows every header with C and saves
  all attachments at once with A; hover popups can be navigated and
  toggled (`:modal_toggle`); the agents view can spawn and quit hai
  agents. Fixed a crash when lines were deleted in one window while
  another window on the same buffer had its cursor past the new end.
- **hterm** 0.1.0.4 → 0.1.0.5: Ctrl+G composes the command line in your
  editor, Ctrl+Shift+G browses the scrollback in it. The shell now
  starts at the size the window manager gave it, so zsh no longer
  leaves a stray `%` in a narrow tile.
- **hweb** 0.0.0.17 → 0.0.0.21: downloads are listed and scriptable
  (`downloads`, `--out`, `--wait`); links that open a new window keep
  their referrer; local XHTML files load as pages.
- **htray** 0.1.0.3 → 0.1.0.5: the microphone glyph blinks red while
  hstt records and amber while it transcribes.
- **hstt** 0.0.0.7 → 0.0.0.9: holding the hotkey no longer starts
  several recordings.
- **hnd** 0.1.0.1 → 0.1.0.4: keeps a capped history of notifications.
- **hml** 0.2.0.13 → 0.2.0.14: a gateway route sets the From address
  the outside world sees on its agent's mail.
- **hws**, **hsm**, **hbg**: internal cleanup.

### Packages

- Linux 6.18.63 → 6.18.66
- Mesa 26.2.6 → 26.2.8, xorg-server 21.1.25 → 21.1.26, PipeWire
  1.6.10 → 1.6.12
- OpenSSL is now the 3.5 long-term series (3.5.10), following Void;
  curl 8.22.0 → 8.23.0, GnuTLS 3.8.13 → 3.8.14, wpa_supplicant 2.12 →
  2.12.1
- zstd 1.5.7 → 1.6.0, SQLite 3.53.4 → 3.54.1, ripgrep 15.2 → 16.0
- and 79 other package updates
- Added: batsignal (battery warnings), autorandr and playerctl (hwm's
  keys), and python3 with python3-setuptools, gdbm and libyuv as their
  dependencies.

### Updating

A system installed from v0.1.1 or earlier needs the xbps fix put in
place by hand once, because the broken update cannot deliver it:

    echo noextract=/var/service | sudo tee /etc/xbps.d/05-hos-noextract.conf
    sudo xbps-install -Su

Reboot afterwards to run the new kernel.

