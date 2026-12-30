<a href="https://gallowforge.dev"><picture><source media="(prefers-color-scheme: light)" srcset="screens/banner-cap-light.png"><img src="screens/banner-cap-dark.png" width="840" alt="Ali Husain, software engineer and product designer. I build complete systems, from the interface to the infrastructure. Four layers stacked in depth: interface, intelligence, infrastructure and proof."></picture></a>

**Software engineer and product designer.** I take software from a blank page to a release on my own: the specification, the interface, the code, the infrastructure it runs on, the tests and the documentation. Specified before it is built, tested before it ships, documented so it runs without me.

**In numbers**

- **8,000+** automated tests across 12 projects, run on every change; more than 5,700 of them are in the open-source tools below, where one command runs them
- **4** Apple platforms from one native codebase, live on the App Store: iPhone, iPad, Mac and Apple TV
- **18** self-hosted services in production on a platform I designed and operate

## Apple apps

<a href="https://gallowforge.dev/repertory/"><picture><source media="(prefers-color-scheme: light)" srcset="screens/repertory-light.jpg"><img src="screens/repertory-dark.jpg" width="840" alt="Repertory on Apple TV, Mac, iPad and iPhone. Every film. Every series. Every night you loved."></picture></a><br><sub>Film and series art from TMDB.</sub>

- **[Repertory](https://apps.apple.com/us/app/repertory-movie-tv-tracker/id6838458690)**: a diary and watchlist for every film and series, on iPhone, iPad, Mac and Apple TV. One tap logs a film, every series picks up where you left off, and it all syncs through your own iCloud. No account, no ads, no tracking. Free on the App Store. [See its site](https://gallowforge.dev/repertory/).
- **[Ethereal](https://gallowforge.dev/ethereal/)**: a daily coach for meals, movement and the day: 473 recipes, 162 animated home exercises, no account. Version 1.0, for iPhone and iPad, is on its way to the App Store; Mac and Apple TV come next.

## Open source

Tools I built for my own work and use every day, each with its tests, its documentation and its releases. The first five open as a live demo in the browser.

- **[Holdfast](https://github.com/gallowforge/holdfast)** · Go. A memory for coding agents in which every fact carries a check that proves it. MCP server and CLI. [Live demo](https://gallowforge.dev/holdfast/)
- **[Seaward](https://github.com/gallowforge/seaward)** · Go. Which ports on a Linux server can really be reached from outside, and the firewall rule that decides each one. [Live demo](https://gallowforge.dev/seaward/)
- **[Vesper](https://github.com/gallowforge/vesper)** · Go. A read-only dashboard for a Linux home server: services, backups and alerts on one page that says what needs attention. [Live demo](https://gallowforge.dev/vesper/)
- **[Ballast](https://github.com/gallowforge/ballast)** · TypeScript. Turns your savings into a monthly salary that lasts. Offline, no account, no server, exact in 40 currencies. [Open the app](https://gallowforge.dev/ballast/)
- **[Evalbench](https://github.com/gallowforge/evalbench)** · TypeScript and Python. Names the cheapest model that is good enough for your own job: automatic checks, sandboxed code, blind judging. [Live demo](https://gallowforge.dev/evalbench/)
- **[homelab](https://github.com/gallowforge/homelab)** · Bash, systemd and Docker Compose. A home server kept as code: backups verified as they are written and restored in a weekly drill, drift checks, and one alert per problem.
- **[filmforge](https://github.com/gallowforge/filmforge)** · Python. The technique for making painted films with AI image and video models: nine Claude Code skills, seven tested tools.
- **[Verbatim](https://github.com/gallowforge/verbatim)** · Python. Every conversation with claude.ai, ChatGPT and Claude Code, kept word for word in one SQLite database you can search.
- **[bwtidy](https://github.com/gallowforge/bwtidy)** · Python. Audit and tidy a Bitwarden or Vaultwarden vault locally: plan, dry run, confirm, undo.
- **[agent-guardrails](https://github.com/gallowforge/agent-guardrails)** · Python. A second look before Claude Code runs a risky shell command, plus reviewer and verifier subagents.

### Merged in other projects

- **[ArchiveBox](https://github.com/ArchiveBox/ArchiveBox/pull/2081)** · Shell. A self-hosted web archive. Its installer runs nothing when the download is cut short, instead of a part of the setup.
- **[Kubescape](https://github.com/kubescape/kubescape/pull/7326)** (CNCF) · Go. A security scanner for Kubernetes. A scan of a cloned repository now refuses a Helm chart that links to files outside it.
- **[Kubescape](https://github.com/kubescape/kubescape/pull/7489)** (CNCF) · Go. Its list of control inputs shows what a scan really uses when the configuration file is empty.
- **[Kubescape](https://github.com/kubescape/kubescape/pull/7534)** (CNCF) · Go. Its own tests no longer replace the policies cached in your home folder with mocks.
- **[Kubescape's agent](https://github.com/kubescape/node-agent/pull/1445)** (CNCF) · Go. Watches running containers. One it has finished with stays finished when its namespace is left out and brought back.
- **[Kubescape](https://github.com/kubescape/kubescape/pull/7510)** (CNCF) · Shell. Its installer runs nothing when the download is cut short.
- **[Kubescape](https://github.com/kubescape/kubescape/pull/7512)** (CNCF) · Go. Its server for AI agents lists the settings a scan really uses when the configuration is empty.
- **[Kubescape](https://github.com/kubescape/kubescape/pull/7626)** (CNCF) · Go. A scan started by an AI agent uses the settings stored in the cluster, the same ones the list shows.
- **[Kubescape](https://github.com/kubescape/kubescape/pull/7625)** (CNCF) · Shell. Its documented install command fails when nothing arrives, instead of ending in success.
- **[Kubescape](https://github.com/kubescape/kubescape/pull/7686)** (CNCF) · Go. A scan started by an AI agent reports the settings it used and where they came from.
- **[nginx-proxy](https://github.com/nginx-proxy/nginx-proxy/pull/2817)** · Shell. A reverse proxy for Docker. The certificate its tests trust was about to expire and take 118 of 478 tests with it; it is renewed, and the tests ran with the clock moved to prove it.
- **[Backrest](https://github.com/garethgeorge/backrest/pull/1558)** · Shell. A web interface for restic backups. An upgrade whose download is cut short no longer removes the old version without installing the new one.
- **[Easegress](https://github.com/easegress-io/easegress/pull/1540)** (CNCF) · Shell. Routes traffic between web services. Its installer, too, runs nothing when the download is cut short.
- **[Moon and Proto](https://github.com/moonrepo/moon/pull/2897)** · Shell. A build tool and a version manager for developers. Neither installer runs a half-finished download any more, in both repositories that hold them ([the other one](https://github.com/moonrepo/website/pull/53)).
- **[Porter](https://github.com/getporter/porter/pull/3758)** (CNCF) · Shell. Packs an application with everything needed to install it. Neither of its installers leaves a half-finished setup behind.

## What I build

- **Native Apple apps.** One SwiftUI codebase across iPhone, iPad, Mac and Apple TV: SwiftData with private iCloud sync, widgets, Live Activities and App Intents, in modular Swift packages, live on the App Store.
- **Web apps, services and tools.** Installable apps that work offline with no account or server, services and command-line tools in Go, Python and TypeScript, engines compiled to WebAssembly. Lighthouse 100 in all four categories on desktop; three static Go binaries with no third-party Go dependencies.
- **AI and LLM systems.** Model evaluation with rubrics, automatic checks, sandboxed code tests and blind pairwise rating scored with Bradley-Terry ratings; agent memory, tool servers, hooks and reviewer agents. Over 400 agent runs, in coordinated teams of up to 199 agents.
- **Infrastructure, security and reliability.** Linux, containers, systemd, CI/CD and infrastructure as code with drift checks; DNS over HTTPS with DNSSEC, TLS and a mesh VPN with zero port forwards; backups restored every week in a drill to prove them, and monitoring on every service, with an outside dead-man switch watching the server itself.
- **Product design and UX.** Interfaces designed for phone and desktop together, a design system for each product in light and dark, accessibility checked against WCAG 2.1 AA in the test suite.
- **Video, audio and creative production.** Films made with AI image and video models and finished in code: a beat tracker written from scratch, broadcast loudness and 4K mastering on the GPU.

## How I work

**Specify → design → build → test → ship.** A fix is not done until it is tested from the user's side, and a backup is not done until it has been restored. Every system ships with a runbook someone else could follow. Agents build to my specification, an independent reviewer checks the work, and I verify it before it ships. Private by design: no trackers, data on the device or the user's own cloud, secrets never in code.

**Toolkit:** Swift, Go, Python, TypeScript, Bash, SQL, C and C++ · SwiftUI, SwiftData, CloudKit, WidgetKit · Astro, Preact, React, WebAssembly · FastAPI, SQLite · Playwright, Vitest, XCTest, Lighthouse CI, Go fuzzing · Linux, Docker, systemd, Caddy, GitHub Actions · coding agents, MCP tool servers, model APIs · ffmpeg.

**Background:** Computer Science and Engineering.

**Open to remote work.** Remote, on UTC+3: the full European working day overlaps. The tools are open source; the two Apple apps, Repertory and Ethereal, are closed source, and I am glad to walk through them on a call.

[Portfolio](https://gallowforge.dev) · [CV](https://gallowforge.dev/assets/Ali-Husain-CV.pdf) · [LinkedIn](https://www.linkedin.com/in/gallowforge/) · [ali@gallowforge.dev](mailto:ali@gallowforge.dev)
