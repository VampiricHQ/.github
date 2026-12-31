# ![Vampiric Tech](https://raw.githubusercontent.com/VampiricHQ/.github/main/profile/headers/vampiric-tech.svg)

<p align="center">
  We build a web framework, a command-line toolkit, hosting and a database for people and coding agents working in <a href="https://blood-lang.org/">Blood</a>.
</p>
<p align="center">
  <a href="https://vampiric.tech/">Vampiric Tech</a> ·
  <a href="https://vampiric.dev/"><img width="18" height="18" src="https://raw.githubusercontent.com/VampiricHQ/.github/main/profile/logos/vampiric-site-animated.svg" alt=""> Vampiric Web</a> ·
  <a href="https://vampiric.dev/cli/">Vamp CLI</a> ·
  <a href="https://vampiric.cloud/"><img width="18" height="18" src="https://raw.githubusercontent.com/VampiricHQ/.github/main/profile/logos/vampiriccloud-site-animated.svg" alt=""> Vampiric Cloud</a> ·
  <a href="https://hemocortex.com/">Hemocortex</a>
</p>

## ![Vampiric Web](https://raw.githubusercontent.com/VampiricHQ/.github/main/profile/headers/vampiric-web.svg)

**An open-source web framework written in Blood.** We want a developer and a coding agent to be able to open the same unfamiliar app and know where to make a change. Web provides the routing, data layer and application conventions. The separate [Vamp CLI](https://vampiric.dev/cli/) can generate code, run migrations and start the server.

Try **Night Journal**, our interactive demo, or run the experimental framework locally to explore how the pieces fit together.

[Framework](https://github.com/VampiricHQ/web) · [Documentation](https://vampiric.dev/docs/) · [Try Night Journal](https://vampiric.dev/demo/) · [Roadmap](https://github.com/VampiricHQ/web/blob/main/ROADMAP.md)

## ![Vamp CLI](https://raw.githubusercontent.com/VampiricHQ/.github/main/profile/headers/vampiric-cli.svg)

**Vamp CLI is our standalone toolkit for Blood and the Vampiric ecosystem.** It has its own repository and releases. Today you can use `vamp` to create a Web app, add extensions, try Hemocortex, run tests and package a build.

Install the latest release on Linux x86-64. The installer checks the download and sets up your PATH if needed.

```sh
curl -fsSL https://vampiric.dev/cli/install.sh | bash
```

Our goal is to make Vamp CLI **the [Vite+](https://viteplus.dev/guide/) of the Blood ecosystem**. We want developers to manage Blood versions across projects, including ones that don’t use Web. Try `vamp blood` and `vamp cloud` to preview the planned toolchain and deployment commands.

[Install Vamp CLI](https://vampiric.dev/cli/#install) · [Command reference](https://vampiric.dev/docs/cli/) · [Source](https://github.com/VampiricHQ/cli) · [Linux x64 release](https://github.com/VampiricHQ/cli/releases/latest) · [Roadmap](https://github.com/VampiricHQ/cli/blob/main/ROADMAP.md)

## ![Vampiric Cloud](https://raw.githubusercontent.com/VampiricHQ/.github/main/profile/headers/vampiric-cloud.svg)

**An optional home for your apps.** We're designing three services you can use independently. Build a site in the browser, connect any frontend to a managed backend powered by Hemocortex, or deploy a Blood app from GitHub.

Cloud is **pre-pilot**. The deployment and table editor demos are live. Managed hosting is still in development. Our goal is for Cloud revenue to fund the open-source framework while keeping it possible to build, run, and self-host your apps independently.

[Explore the Cloud demos](https://vampiric.cloud/)

## ![Hemocortex](https://raw.githubusercontent.com/VampiricHQ/.github/main/profile/headers/hemocortex.svg)

**An experimental relational database written in Blood.** The same engine runs inside your app or as a separate server. We're testing how much work a complete web app can handle on 512 MB to 4 GB of memory, and whether committed data survives a crash.

You can run the database locally, try the recovery verifier, and inspect the evidence behind our results.

[Database](https://github.com/VampiricHQ/hemocortex) · [Quickstart](https://github.com/VampiricHQ/hemocortex/blob/main/releases/0.0.1/QUICKSTART.md) · [Crash recovery tests](https://github.com/VampiricHQ/hemocortex/blob/main/spec/crash-evidence.md) · [Roadmap](https://github.com/VampiricHQ/hemocortex/blob/main/ROADMAP.md)

Vampiric is a division of [Voxel North Technologies Inc.](https://voxelnorth.com/). Read the development notes at [Maplepreneur](https://maplepreneur.ca/).

## Get involved

Pick a small app and follow one feature from the browser to the database. [Coven](https://github.com/VampiricHQ/coven) explores who can see a post, [Fangmates](https://github.com/VampiricHQ/fangmates) handles a mutual match, and [Nightwire](https://github.com/VampiricHQ/nightwire) runs a community forum.

Found a bug? Open an issue in the relevant repository with the smallest example you can reproduce, your Blood version, and what you expected to happen. We also welcome documentation fixes and new test cases.
