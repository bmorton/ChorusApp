---
title: Getting started
description: "Set up Chorus on one Mac: install Tart and Softnet, create the GitHub App, build an image and run a first GitHub Actions job."
weight: 1
---

This takes a Mac from nothing to running one GitHub Actions job in a
Chorus VM. Most of the time is waiting: the first image build takes about
an hour.

Chorus is in beta. If a step here does not match what you see, the app is
right and this page is out of date; please say so in
[an issue](https://github.com/bmorton/ChorusApp/issues).

## What you need

- An Apple silicon Mac that stays on and logged in. Chorus runs in your
  login session, so jobs wait while the Mac is asleep or logged out.
- macOS 26 or later, which Softnet requires. `chorus doctor` and the
  app's setup page check it.
- Memory for the VMs: 16 GB runs one job at a time, 32 GB runs two.
  macOS allows two macOS VMs at once, so two is the most.
- Free disk space. An image with one Xcode and two simulator runtimes
  takes tens of gigabytes; leave well over 100 GB free.
- [Homebrew](https://brew.sh), to install Tart and Softnet.
- A private GitHub repository you administer. Chorus does not serve
  public repositories, where anyone can open a pull request that runs
  on your Mac.
- An Xcode archive (`.xip`) downloaded from
  [Apple's developer site](https://developer.apple.com/download/all/).
  Apple requires your account for this, so Chorus cannot fetch it for you.

## 1. Install Tart and Softnet

```sh
brew trust openai/tools
brew install openai/tools/tart openai/tools/softnet
```

Tart runs the VMs. Softnet filters their network, and needs permission to
do that; the app shows the exact command in the next step.

Both are published in OpenAI's Homebrew tap, `openai/tools`; the
`cirruslabs/cli` tap they used to be in is no longer updated. Homebrew 6
and later installs from a tap like this only after `brew trust`. An
older Homebrew has no such command: leave that line out.

## 2. Install Chorus

Download the zip from the
[latest release](https://github.com/bmorton/ChorusApp/releases/latest), unzip it, move `Chorus.app` to
Applications and open it. Its window opens, and it appears in the Dock
and the menu bar.

The command-line tool is inside the app. To use it as `chorus` in
Terminal, open Chorus's Settings and click **Install Command-Line Tool**.
It links the tool into Homebrew's directory and needs no password.

## 3. Set up

Follow the setup page in the Chorus window.

1. **This Mac.** Anything missing is listed with what to do about it. For
   Softnet it gives a command to run in Terminal that asks for your Mac
   password once. Click **Check Again** when done.
2. **What jobs may reach.** GitHub alone is enough for most test jobs.
   Tick **Signing and notarizing** if the repository releases a signed
   app. You can change this later on the repository's page.
3. **Create a GitHub App.** Chorus opens GitHub in your browser to create
   an App that belongs to you, then asks you to install it on the
   repositories this Mac should serve. It may register runners there and
   read their code and workflow runs. Its key stays on this Mac. Setup
   starts with one repository; add the others afterwards from the **+**
   at the top of the sidebar.
4. **Start the daemon.** Click **Start Daemon at Login**. macOS may tell
   you a background item was added; that is the daemon.

The overview now shows the label your jobs will ask for, such as
`chorus-myrepo`.

## 4. Say what a VM should contain

In a checkout of your repository, create `.chorus/image.yaml`:

```yaml
version: 1

base:
  macos: "27"

xcode:
  - version: "27"
    platforms:
      - ios: "27"
    simulators:
      - iPhone 17 Pro

brew:
  - xcbeautify

caches:
  - xcode
  - swiftpm
```

Use the macOS, Xcode, simulator and device names your project builds
with.

Add your Xcode archive to this Mac's library, then pin the manifest to
exact versions:

```sh
chorus xcode add ~/Downloads/Xcode_27.xip
chorus image lock -C <checkout>
```

`<checkout>` is the folder your repository is checked out in.

`chorus image lock` writes `.chorus/image.lock` beside the manifest.
Commit both files and get them onto the repository's default branch.
Chorus reads them from there and nowhere else.

## 5. Build the image

Within a few minutes the app's overview says the repository's lock pins an
image that is not built.

Click **Build Image**, or run:

```sh
chorus image build
```

The first build downloads macOS from Apple, installs it in a VM with
nobody typing, then adds Xcode, the simulators, your tools and the Actions
runner. Expect about an hour. Later builds reuse whatever has not changed,
so adding a tool takes minutes.

`chorus status` and the app show which layer a build is on. When it is
done, the overview says **Ready for jobs**.

To serve more repositories from this Mac, or to have a second Mac share
its jobs, see [More repositories and Macs](../more).

## 6. Run a job

Point a job at the label from step 3:

```yaml
jobs:
  test:
    runs-on: chorus-myrepo
    steps:
      - uses: actions/checkout@v7
      - run: xcodebuild test -scheme MyApp -destination 'platform=iOS Simulator,name=iPhone 17 Pro'
```

When the job is queued, Chorus starts a VM for it. The app shows the VM,
its log, the network names it asked for and where its time went.

{{< shot name="overview" alt="The Chorus window with two job VMs: one running a job, one starting up." >}}

## Things to know

- **Network.** By default a job can reach GitHub and nothing else. A step
  that downloads from anywhere else fails; put what the job needs in the
  image instead. The app's Traffic tab shows what a job asked for and what
  was refused.
- **Caches.** With `caches:` in the manifest, every job starts from the
  cache your default branch last produced. Only a successful push to the
  default branch updates it. Remove any other cache step from the job.
- **Changing the image.** Edit `image.yaml`, run `chorus image lock`
  again, merge both files, then build. Jobs keep using the old image until
  the new one is ready.
- **Time limit.** A VM is force-stopped after its time limit, which the
  overview shows.

## When something is wrong, and updating or removing Chorus

[Troubleshooting](../troubleshooting) has what to check when a job does
not run, how Chorus updates itself, and how to remove it.
