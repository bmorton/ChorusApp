---
title: Using Chorus
description: "How to set up and use Chorus, the Mac app that runs each GitHub Actions job for Xcode in a fresh macOS VM."
linkTitle: Documentation
breadcrumbs: false
# The pages below are one level deep, so a breadcrumb would only repeat
# the heading under it.
cascade:
  params:
    breadcrumbs: false
---

Chorus is a Mac app that turns the Mac it runs on into a GitHub Actions
runner for Xcode builds. Each job gets a fresh macOS VM, built from a
file in your repository, and the Mac decides what that VM may reach.
Chorus is in beta.

{{< cards >}}
  {{< card link="getting-started" title="Getting Started" subtitle="From nothing to one job running." >}}
  {{< card link="image" title="The Image" subtitle="macOS, Xcode, simulators and tools." >}}
  {{< card link="shared-images" title="Shared Images" subtitle="One image for every repository." >}}
  {{< card link="network" title="Network" subtitle="What a job may reach." >}}
  {{< card link="caches" title="Caches" subtitle="Warm builds, kept safe." >}}
  {{< card link="devboxes" title="Devboxes" subtitle="A VM of your own, for an agent to work in." >}}
  {{< card link="more" title="More Repositories and Macs" subtitle="Several repositories; shared jobs." >}}
  {{< card link="troubleshooting" title="Troubleshooting" subtitle="Checks, updating and removing." >}}
  {{< card link="https://github.com/bmorton/ChorusApp/releases/latest" title="Download" subtitle="Chorus.app, signed and notarized." >}}
{{< /cards >}}

Something wrong, or missing from these pages?
[Open an issue](https://github.com/bmorton/ChorusApp/issues).
