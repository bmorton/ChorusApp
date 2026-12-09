---
title: Shared images
weight: 3
---

One image can serve every repository on a Mac. You keep its manifest and
lock in one repository, under a name, and each repository's workflows
ask for it by that name:

```yaml
jobs:
  build:
    runs-on: chorus-xcode27
```

A repository that runs on a shared image needs no `.chorus/image.yaml`
and no lock. That matters for a repository whose owner has no Xcode
archive to lock against, such as a family member's: they add one line
to a workflow and nothing else.

This is in Chorus 0.38.0 and later.

## The image repository

Pick a repository of your own to keep images in. It can be private, and
it can be one that also builds on the Mac. Each image is two files on
its default branch:

```
.chorus/images/chorus-xcode27.yaml
.chorus/images/chorus-xcode27.lock
```

The `.yaml` is a manifest like any other; see [The image](../image).
The name is yours: lower-case letters, digits and hyphens, up to 40
characters. A Mac serves at most 8 images.

Write the lock on a Mac whose Library holds the Xcode:

```
chorus image lock -C /path/to/checkout -image chorus-xcode27
```

Commit both files and merge them.

## Telling the Mac

The Mac's GitHub App has to be installed on the image repository, as on
any repository the Mac serves. Then name it in **Settings**, under
**Images**, or run

```
chorus image repository you/your-images
```

{{< shot name="named-settings-images" width="460" height="673" class="narrow" alt="Settings, with an Images section: the image repository's name, and a line saying it lists one image, chorus-xcode27." >}}

Nothing restarts. Within a moment every repository on the Mac answers
to `runs-on` with each image's name, and the images are listed at the
top of the **Library**.

## An image in the Library

{{< shot name="named-image" height="772" alt="The Library with the image chorus-xcode27 opened at the top: it is ready, 53 GB, and under it what its lock pins, that it was built two days ago, and a pill for each of three repositories, one of which is still building." >}}

Each image is a row at the top of the **Library**: its name, which is
the `runs-on` label, whether this Mac has built it, what it holds and
how big it is. Until it is built, jobs that ask for it wait. Click the
row to open it. A row that needs you opens by itself, with what to do.

- **Holds** is what its lock pins.
- **Built** is when this Mac built it.
- **Used by** has a pill for each repository on this Mac, since each
  answers to the image's name. Click one to go to that repository. A
  pill says more only while that repository's copy is not ready.

The **…** on the row copies the `runs-on` line, opens the manifest on
GitHub, builds the image now, and shows what the builder printed the
last time.

**Remove from This Mac…** in the same menu deletes the image from this
Mac's disk, for every repository. Jobs that ask for it then wait. It is
built again when its files change, or when you choose **Build Now**;
until then it stays away, even if its manifest says `build: auto`. In
Terminal: `chorus image remove chorus-xcode27`.

A repository's own page lists the images under **Images**, and shows
their names first among its `runs-on` labels. A repository that still
has a manifest and lock of its own keeps its own label too, until both
files are gone.

## Building by itself

Add one line to an image's `.yaml`:

```yaml
build: auto
```

Each Mac then builds the image whenever its files change, within about
five minutes, without anyone asking. The line is not part of the lock,
so adding it needs no `chorus image lock`.

- Builds started this way run one at a time.
- A build that fails is not tried again until the files change or you
  click **Build Now**.
- A Mac whose Library lacks the Xcode does not try; the image's row
  says which archive it wants.
- Anyone who can push to the image repository's default branch can make
  the Mac build. Keep that repository yours.

Without the line, a changed image waits for **Build Now**.

## Tools for one repository

A repository can add tools of its own on top of a shared image, in a
small `.chorus/image.yaml` on its default branch:

```yaml
version: 2

brew:
  - go

caches:
  - swiftpm
```

It takes `brew`, `tools`, `defaults`, `run` and `caches`, and nothing
about macOS or Xcode. It has no lock: the Mac installs each formula at
Homebrew's current version when it builds, and `chorus image` shows
what it got. The tools are built as a layer of that repository's own,
so one repository's steps never reach another's jobs.

With `build: auto` on the image, a change to this file is built by
itself too.

A repository that writes this file lists the caches it wants; the
image's own `caches` are for repositories with no file.

## Adding and removing images

Add another `.yaml` and `.lock` to the image repository and merge. Each
Mac serves it within about five minutes, with no restart, and it then
needs building once. Remove the files and the Mac stops answering to
that name once no job is running on it.

## Moving a repository that has its own image

1. Change `runs-on` in its workflows to the shared image's name.
2. Move what only this repository needs into a `version: 2` file, as
   above.
3. Delete `.chorus/image.lock`.

Until then both labels work: the repository's own runs its own image,
and the shared name runs the shared one.

## What to know

- A repository still has to be added to the Mac. GitHub has no runner
  that serves repositories nobody named.
- Every Mac that should take a shared image's jobs needs the same Xcode
  archive in its Library and the same image repository named.
- A new Xcode is one change in the image repository. It rebuilds every
  repository's layer on that image, and their caches start empty.
- Two Macs can hold different versions of a formula from a `version: 2`
  file until both have rebuilt.
