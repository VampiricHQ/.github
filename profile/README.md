# [![Vampiric Tech](https://raw.githubusercontent.com/VampiricHQ/.github/main/profile/headers/vampiric-tech.svg)](https://github.com/VampiricHQ/vampiric.tech)

<p align="center">
  We build open-source tools for writing and running web apps in <a href="https://blood-lang.org/">Blood</a>.<br>
  Start with the framework and CLI, choose your database, and host your app wherever you like.
</p>

<p align="center">
  <a href="https://vampiric.tech/"><img width="22" height="22" align="absmiddle" src="https://raw.githubusercontent.com/VampiricHQ/.github/main/profile/logos/vampiric-tech-animated.svg" alt="">&nbsp;Vampiric&nbsp;Tech</a> ·
  <a href="https://vampiric.dev/"><img width="22" height="22" align="absmiddle" src="https://raw.githubusercontent.com/VampiricHQ/.github/main/profile/logos/vampiric-web-animated.svg" alt="">&nbsp;Vampiric&nbsp;Web</a> ·
  <a href="https://vampiric.dev/cli/"><img width="22" height="22" align="absmiddle" src="https://raw.githubusercontent.com/VampiricHQ/.github/main/profile/logos/vampiric-cli-animated.svg" alt="">&nbsp;Vamp&nbsp;CLI</a> ·
  <a href="https://vampiric.cloud/"><img width="22" height="22" align="absmiddle" src="https://raw.githubusercontent.com/VampiricHQ/.github/main/profile/logos/vampiric-cloud-animated.svg" alt="">&nbsp;Vampiric&nbsp;Cloud</a> ·
  <a href="https://hemocortex.com/"><img width="22" height="22" align="absmiddle" src="https://raw.githubusercontent.com/VampiricHQ/.github/main/profile/logos/hemocortex-animated.svg" alt="">&nbsp;Hemocortex</a>
</p>

## [![Vampiric Web](https://raw.githubusercontent.com/VampiricHQ/.github/main/profile/headers/vampiric-web.svg)](https://github.com/VampiricHQ/web)

**Vampiric Web is our open-source framework for Blood.** It gives routes, data access and application code a consistent home so developers and coding agents can find their way around an unfamiliar project.

[Try Night Journal](https://vampiric.dev/demo/) in your browser, then follow the [documentation](https://vampiric.dev/docs/) to build your own app. Add extensions for [authentication](https://github.com/VampiricHQ/vamp_auth), [file uploads](https://github.com/VampiricHQ/vamp_s3) or [SQLite](https://github.com/VampiricHQ/vamp_sqlite) as you need them.

[Framework](https://github.com/VampiricHQ/web) · [Roadmap](https://github.com/VampiricHQ/web/blob/main/ROADMAP.md)

## [![Vamp CLI](https://raw.githubusercontent.com/VampiricHQ/.github/main/profile/headers/vampiric-cli.svg)](https://github.com/VampiricHQ/cli)

**Vamp CLI is our standalone toolkit for Blood.** Use it to create a Web app, add extensions, run migrations, start the server, run tests and package a build.

Install the latest release on Linux x86-64. The installer checks the download and sets up your PATH if needed.

```sh
curl -fsSL https://vampiric.dev/cli/install.sh | bash
```

We're working toward a single toolchain for Blood projects, including those that don’t use Web. Preview the plans for version management and deployment with `vamp blood` and `vamp cloud`.

[Install Vamp CLI](https://vampiric.dev/cli/#install) · [Command reference](https://vampiric.dev/docs/cli/) · [Source](https://github.com/VampiricHQ/cli) · [Linux x64 release](https://github.com/VampiricHQ/cli/releases/latest) · [Roadmap](https://github.com/VampiricHQ/cli/blob/main/ROADMAP.md)

## [![Vampiric Cloud](https://raw.githubusercontent.com/VampiricHQ/.github/main/profile/headers/vampiric-cloud.svg)](https://github.com/VampiricHQ/vampiric.cloud)

**Vampiric Cloud is our optional hosting service, currently in development.** Try the deployment and table editor demos today. We're building toward a browser-based site builder, a managed Hemocortex backend and deployments from GitHub.

Our goal is for paid hosting to fund the open-source framework while keeping it easy to run and self-host your apps independently.

[Explore the Cloud demos](https://vampiric.cloud/)

## [![Hemocortex](https://raw.githubusercontent.com/VampiricHQ/.github/main/profile/headers/hemocortex.svg)](https://github.com/VampiricHQ/hemocortex)

**An experimental relational database written in Blood.** The same engine runs inside your app or as a separate server. We're testing how much work a complete web app can handle on 512 MB to 4 GB of memory, and whether committed data survives a crash.

You can run the database locally, try the recovery verifier, and inspect the evidence behind our results.

[Database](https://github.com/VampiricHQ/hemocortex) · [Quickstart](https://github.com/VampiricHQ/hemocortex/blob/main/releases/0.0.1/QUICKSTART.md) · [Crash recovery tests](https://github.com/VampiricHQ/hemocortex/blob/main/spec/crash-evidence.md) · [Roadmap](https://github.com/VampiricHQ/hemocortex/blob/main/ROADMAP.md)

## Get involved

Explore the [Vampiric Omarchy theme](https://github.com/VampiricHQ/omarchy) for still and animated versions of the artwork above.

Pick a small app and follow one feature from the browser to the database. [Coven](https://github.com/VampiricHQ/coven) explores who can see a post, [Fangmates](https://github.com/VampiricHQ/fangmates) handles a mutual match, and [Nightwire](https://github.com/VampiricHQ/nightwire) runs a community forum.

Found a bug? Open an issue in the relevant repository with the smallest example you can reproduce, your Blood version, and what you expected to happen. We also welcome documentation fixes and new test cases.

---

Vampiric is a division of [Voxel North Technologies Inc.](https://voxelnorth.com/). Read the development notes at [Maplepreneur](https://maplepreneur.ca/).
