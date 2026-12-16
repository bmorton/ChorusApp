---
title: Troubleshooting
description: "What to check when a job does not run, how Chorus updates itself, and how to remove Chorus and everything it put on the Mac."
weight: 8
---

## What to check

```sh
chorus doctor       # what this Mac lacks
chorus status       # the daemon, its image and its VMs
chorus image list   # image layers and the last build
chorus cache list   # cache volumes, and why the last one was kept or not
```

The daemon's log is `~/Library/Logs/Chorus/chorusd.log`.

## Common causes

- **A job waits and never starts.** Chorus runs in your login session:
  jobs wait while the Mac is asleep or logged out. The overview also
  says when an image is still building.
- **A step fails downloading something, or signing stops.** A job
  reaches GitHub and what you ticked for its repository, and nothing
  else. The failed job's page lists what it was refused and which box
  would admit it. See [Network](../network).
- **A repository "is not being served: GitHub is not answering, and is
  being asked again".** GitHub's job queue failed for that repository.
  Chorus asks again by itself, after a wait that grows to two minutes,
  and takes its jobs again when GitHub answers; jobs queued meanwhile
  wait. `chorus retry` asks now instead of at the end of the wait.
- **A job stops partway.** A VM is force-stopped after its time limit,
  which the overview shows.
- **The image will not build.** The overview's **Needs You** list says
  what is missing, such as an Xcode archive the lock pins.

## Updating

Chorus looks for a new version once a day and offers it when there is
one; Settings has the switch, and **Check for Updates…** looks now. After
an update Chorus restarts its daemon by itself, once no job is running
and no image is being built.

To update by hand, quit Chorus, replace `Chorus.app` with the new one and
open it. The daemon is still the old one at that point, and the overview
says so: click **Restart Daemon**. If jobs are running it waits for them
to finish first, taking no new ones meanwhile.

`chorus version` shows the tool's build and the running daemon's.

## Removing

1. In Chorus's Settings, click **Stop Daemon**. This also takes the
   daemon out of your login items. `chorus status` then says the daemon
   is not running.
2. Delete Chorus's VMs and images, whose names start with `chorus-`:

   ```sh
   tart list
   tart delete <name>
   ```

   `tart list` then shows none that start with `chorus-`.
3. If you installed the command-line tool, remove its link:

   ```sh
   rm /opt/homebrew/bin/chorus
   ```

4. Delete `Chorus.app`.
5. Delete what Chorus kept: its settings, the GitHub App's key, the
   cache volumes, the Xcode archives in its Library, and its logs.

   ```sh
   rm -rf ~/Library/Application\ Support/Chorus ~/Library/Logs/Chorus
   ```

6. On GitHub, uninstall the GitHub App from your repositories, then
   delete the App itself: **Settings**, **Developer settings**,
   **GitHub Apps**, the App, **Advanced**, **Delete GitHub App**.
   Uninstalling alone leaves the App registered to your account.
7. If nothing else on the Mac uses Tart and Softnet, uninstall them.
   This also removes the permission Softnet was given in setup.

   ```sh
   brew uninstall openai/tools/tart openai/tools/softnet
   ```

## Still stuck

[Open an issue](https://github.com/bmorton/ChorusApp/issues) with what
`chorus doctor` and `chorus status` print.
