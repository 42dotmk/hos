---
name: release
description: Cut a new hos version - a fresh rootfs with every Void package at its latest, every hackable tool pulled from github.com/42dotmk and rebuilt, the ISO built and boot-tested, a human-readable CHANGELOG.md entry written, and the push to main that makes CI publish the ISO and the package repository.
argument-hint: "[patch|minor|major] [--yes]"
disable-model-invocation: true
---

# Release a new version of hos

A release is published by CI, not from this machine: the push to `main`
makes `.github/workflows/iso.yml` rebuild everything from scratch, sign
the package repository with a key only CI holds, deploy it to Pages and
create the GitHub release with the ISO. Your job is everything before
that push: prove locally that today's packages and today's tools make an
ISO that boots, work out what changed since the last release, write it
up for people, and commit the two files that trigger and describe the
release:

- `MANIFEST` - what the image holds (`tool NAME VERSION COMMIT`,
  `pkg NAME VERSION`). The diff of this file between two releases is
  the raw change list. It is not Markdown, so committing it is what
  triggers CI (the workflow ignores `**.md`-only pushes).
- `CHANGELOG.md` - newest first, one `## vX.Y.Z - YYYY-MM-DD` section
  per release. CI takes the version from the top heading when it is
  newer than every tag, and uses that section as the release notes.

`.claude/skills/release/relnotes` gathers the facts; run it from the
hos tree. Arguments to the skill: the version part to bump (`patch` by
default) and `--yes` to push without asking.

## Steps

1. **Preflight.** The tree must be on `main`, clean, and not behind
   `origin/main` after `git fetch --tags origin`. Unpushed commits on
   main are fine: they are built and tested here and go out with the
   release push (pushed on their own they would trigger a release
   without a changelog). Anything else: stop and say what is in the
   way (an unmerged branch is the user's call).
   Then `relnotes check`: it names the host packages the build lacks;
   installing them needs sudo, so hand the user the command it prints.
   It also says whether vmtest can run here.

2. **Tools.** `relnotes sync` clones each project in `PROJECTS` beside
   hos, or fast-forwards it, to the commit github.com/42dotmk has -
   the commit CI will build. It refuses a tree that is dirty or has
   unpushed commits; do not work around that, the release would not
   contain what was tested. Report it and stop.

3. **Version.** `relnotes next [patch|minor|major]`.

4. **Build**, with the version, forcing a new rootfs so every Void
   package is today's (the stamp would otherwise keep the old one):

       make -W PACKAGES iso VERSION=vX.Y.Z

   Minutes and network; run it in the background and read the tail. A
   soname "in no package of the rootfs" from mkpkg means `PACKAGES`
   lacks a library a tool now links: add it, commit that as its own
   change, start over.

5. **Test.** `make vmtest`, and when hos-install, `init/` or
   `overlay/etc/hsm` changed since the last tag also
   `python3 vmtest.py install` and `python3 vmtest.py keep`. A failure
   stops the release: show the log from `build/vm/`. If `relnotes
   check` said vmtest cannot run here, say so plainly and ask whether
   to release untested - never pass over it silently.

6. **Manifest and changes.**

       .claude/skills/release/relnotes manifest > MANIFEST
       .claude/skills/release/relnotes diff

   The diff prints hos's commits since the last tag, each changed
   tool with its commits, and the Void packages updated, added and
   removed. If nothing at all changed there is nothing to release:
   restore `MANIFEST` and say so. With no earlier `MANIFEST` (the
   first release made this way) there is no package comparison; write
   the entry from the commits and say it is the baseline.

7. **Write the CHANGELOG.md entry**, inserted above the previous one
   (create the file with a `# Changelog` title if missing). This is
   for someone deciding whether to update, not a commit log:

   - Open with one or two sentences: what this release is about.
   - `### hos` - changes to the system itself (boot, installer,
     defaults), each as what the user gets or what was fixed, in plain
     words. Read the commit (`git show`) when its subject is not
     enough to say what it means for a user.
   - `### Tools` - one bullet per changed tool, `**hed** 0.3.1 →
     0.3.4:` followed by what is new or fixed. Merge related commits,
     drop refactors, formatting and CI noise; a tool with only such
     commits gets "internal cleanup".
   - `### Packages` - name the updates a person cares about with
     their versions (kernel, firmware, mesa, the browser engine,
     toolchain, anything security-relevant), then "and N other
     package updates". Added and removed packages are always listed,
     with why if a hos commit explains it.
   - `### Updating` - only when an installed system needs more than
     `sudo xbps-install -Su` (a manual step, a reboot for a new
     kernel).

   No commit hashes, no empty sections, nothing the diff does not
   support. Section headings must be `###`: CI cuts the notes at the
   next `## `.

8. **Publish.** Show the entry. Unless `--yes` was given, ask once
   before pushing - the push is the release. Then:

       git add MANIFEST CHANGELOG.md
       git commit -m "hos vX.Y.Z"
       git push origin main

   Do not tag: CI creates the tag with the release. If the push is
   rejected or wants credentials, report it; the commit is ready for
   the user to push.

9. **Follow CI** (public API, no token needed):

       curl -s "https://api.github.com/repos/42dotmk/hos/actions/runs?head_sha=$(git rev-parse HEAD)"

   Poll every few minutes until `conclusion` is set, then confirm
   `https://api.github.com/repos/42dotmk/hos/releases/tags/vX.Y.Z`
   exists and report the release URL. On failure, give the run's
   `html_url`; the tag was not created, so a fix pushed to main
   retries the same version.

## Things to know

- CI installs its own rootfs minutes after yours, so a package that
  Void updates in between ships newer than `MANIFEST` says. The next
  release's diff absorbs it; do not chase it.
- CI warns and carries on when a tool fails to clone, shipping without
  it. `relnotes sync` failing on a project is that case caught early.
- The local ISO is a test article; the published one is CI's. Neither
  the signing key nor a signed repository exists on this machine.
