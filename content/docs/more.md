---
title: More repositories and Macs
description: "Serve several repositories from one Mac, share a repository's jobs between Macs, and take a Mac out of service for a while."
weight: 7
---

## Several repositories on one Mac

Click **+** at the top of the app's sidebar. It lists the repositories
your GitHub App is installed on: tick the ones to add, and what their
jobs may reach. If the one you want is not listed, **Choose More on
GitHub…** opens GitHub so that you can install the App on it.

A repository's page has its name and state in the toolbar. The **…**
button there, and a right-click on the repository in the sidebar, hold
the rest: rebuild its image, clear its cache, or stop serving it.

- The repositories share the Mac's VMs, first come, first served. macOS
  allows two macOS VMs at once, so two jobs run at a time.
- Each repository has its own `.chorus/image.yaml` and lock, or runs
  on a [shared image](../shared-images) and needs neither.
- Each has its own network mode and its own caches.

{{< shot name="repository-changes" alt="A repository's page, with two of its settings changed and waiting to be applied." caption="A repository's page. Settings are changed freely and applied together, with one restart of the daemon. If jobs are running, the daemon takes no new ones, lets them finish, and restarts then." >}}

Chorus serves private repositories you administer. It does not serve
public ones, where anyone can open a pull request that would run on
your Mac.

## Sharing jobs between Macs

Set up a second Mac the same way as the first. Then open the
repository's page in its sidebar and, in **Shared label**, enter the
label your workflows ask for: the first Mac's `runs-on` label. GitHub
gives each job to one of the Macs.

Each Mac has its own GitHub App, builds its own image and keeps its own
caches. If a Mac's Library lacks the Xcode the lock pins, **Needs You**
on the overview says which one it needs. **Download Xcode from Apple**
opens Apple's download page, and **Add Xcode Archive…** takes the `.xip`
once it has downloaded.

## Taking a Mac out for a while

**Stop Taking Jobs** in This Mac's toolbar, or `chorus drain`, lets running jobs
finish and takes no new ones, so the other Macs carry the load.
`chorus resume` ends it.
