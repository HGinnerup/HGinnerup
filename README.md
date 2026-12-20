# Henrik Ginnerup

Software developer in Aalborg, Denmark, with about 16 years of programming and an MSc in Computer Science from Aalborg University, specialised in Modelling and Verification.
Before university I trained as a web-integrator with a focus on ASP.NET MVC, and before that I taught myself to program by writing Lua scripts for Garry's Mod, which I sold on commission.
Today I build WordPress sites and plugins for clients through Podi, among them a PHP plugin with PHPUnit tests that sends event emails and invitations and handles replies over IMAP.

My primary strength is object-oriented programming, especially C#, Java and TypeScript, and I also work in C, C++, Python, Lua, SQL, HTML and CSS.
I enjoy a mental puzzle and have a drive to understand how things work, from a compiler plugged into a closed-source tool to the interrupts on a fan's signal pin.

## What the work below shows

- **I can work inside a large codebase I did not write.**
  My MSc thesis added a translation from Coloured Petri Nets to PDDL planning problems to TAPAAL, an existing Java model checker; I defined the formalism, the translation and wrote all of the implementation.
- **I can reverse-engineer and extend closed software.**
  In UCEL, a group project, I built and injected a plugin that edits our new language directly inside the closed-source model checker UPPAAL, and got breakpoints in our compiler working inside it through Gradle.
- **I build hardware that does a real job.**
  ESP32 and Arduino projects with interrupts, PWM and network protocols, from a calendar-driven aquarium controller to a 15×15 LED display.
- **I automate testing and releases.**
  My public WordPress plugins test themselves on each new WordPress release, across PHP versions and the plugins they work with, record the result, and reach WordPress.org only through a release I approve.
- **I use AI coding agents with control kept where it belongs.**
  I built my own board for running Claude Code and Codex on many projects, where agents do the routine and I keep the decisions and the review.
- **I explain things to others.**
  Teaching assistant at Aalborg University five times, in Imperative Programming (C), Internet and Web Programming, and Object-Oriented Programming.

## Selected work

### Formal methods and languages

- [**MSc thesis: Coloured Petri Nets to PDDL planning, built into TAPAAL**](https://github.com/HGinnerup/tapaal-gui) (2024, team of two).
  A general translation from Coloured Petri Nets to lifted, numerical planning problems in PDDL, implemented inside TAPAAL, an existing Java model checker with a large codebase, and callable from the command line.
  I defined the formalism and the translation and wrote all of the implementation; the repository keeps TAPAAL's name, `tapaal-gui`.
  Java, Gradle.
- [**UCEL**](https://github.com/HGinnerup/UCEL): an object-oriented language built into the model checker UPPAAL (2022, group project of six).
  I was the main contributor to the plugin that edits the language inside UPPAAL without access to its source, and took part in the language design and the compiler.
  Java, Gradle, ANTLR4.
- **Translating lifted planning to Petri nets** (2023, team of two): a formal translation from planning problems to Coloured Petri Nets with set-based semantics.
  I wrote most of the implementation in Python, and a Python tool that generates the Bash scripts to run the benchmarks on the university's SLURM cluster and analyse their logs.
- **JanC** (2021, group project): a superset of C++ for Arduino whose task scopes make concurrent code easier for beginners, compiled to ordinary C++ with FreeRTOS.
  C#, ANTLR4, C++.

### Embedded and hardware

- [**AquariumIcal**](https://github.com/HGinnerup/AquariumIcal): an ESP32 that downloads a Google calendar and switches relays, LED colours and a feeding motor when timed events begin or end.
  C++, ESP32, WS2812B.
  [**IcalPythonExecution**](https://github.com/HGinnerup/IcalPythonExecution) is the earlier Python prototype of the same idea.
- [**LedMatrix**](https://github.com/HGinnerup/LedMatrix): a 15×15 LED display on an ESP32 fed over TCP by a C# server that mirrors a screen or plays GIFs.
  To keep GIFs at a natural frame rate, each update sends only the pixels that changed.
- [**LaptopCoolingBox**](https://github.com/HGinnerup/LaptopCoolingBox): an Arduino Nano laptop stand that drives fans by PWM, measures their RPM with interrupts, shows the speed on an LED strip, and reads six debounced buttons that set brightness, light mode, fan speed and the height of a sit-stand desk.
- [**RpiCec**](https://github.com/HGinnerup/RpiCec): a Python script that lets a Raspberry Pi react to the TV remote over HDMI-CEC.

### WordPress for clients, through Podi

I am the only developer on this work: I design each site and plugin, Claude Code writes much of the code under my direction, and I review and test what it writes.
That way one developer delivers the sites, their plugins and their integrations, with the design, the review and the tests kept in my hands.

- **Event email plugin** for three business networks in North Jutland: an administrator picks recipients by group and by event response, and the plugin sends emails and calendar invitations and reads the replies back over IMAP.
  One plugin source runs on all three sites, with an adapter for each, since each site stores events and members differently.
  PHP 8.1, PSR-4, PHPUnit.
- **Sites kept as code**: each site's post types, fields and page-builder layouts live in a custom plugin, with the field schema in PHP as the single source, started from a shared starter.
  Editors build pages from flexible sections in wp-admin without touching the page builder.
- **Club-system integration**: a plugin syncs a sports club's teams from the Conventus API by WP-Cron, a button or WP-CLI, aborts on bad data and keeps the last good copy.
- **Coding agents under my rules**: Claude Code and Codex build and maintain the sites through each site's WordPress MCP, with a developer agent, an SEO agent, a build method and a check that each site plugin matches the starter, all of my own design.

### Open-source WordPress plugins and their CI/CD

Free, GPL-licensed plugins for sites built with Oxygen Builder and Advanced Custom Fields, in my organisation [hginnerup-wordpress](https://github.com/hginnerup-wordpress).

- [**Dynamic Elements for Oxygen**](https://github.com/hginnerup-wordpress/dynamic-elements-for-oxygen): Oxygen Builder elements for ACF Flexible Content, ACF Link fields and WordPress menus, for Oxygen 6 and 4; [on WordPress.org](https://wordpress.org/plugins/dynamic-elements-for-oxygen/).
- [**Page Link References for ACF**](https://github.com/hginnerup-wordpress/page-link-references-for-acf): ACF Link fields and menu items stored as references to the page, so links follow it when its address changes.
- [**Viewport Fit Cover**](https://github.com/hginnerup-wordpress/viewport-fit-cover): adds `viewport-fit=cover` to a theme's hardcoded viewport tag, for iPhones in landscape.
- [**A shared compatibility workflow**](https://github.com/hginnerup-wordpress/.github) in GitHub Actions that every plugin calls, pinned to a commit.
  Each week it checks WordPress.org for a newer WordPress; if there is one, it runs WordPress's Plugin Check and tests the plugin on a fresh WordPress for each PHP version and each combination of plugins it supports, failing on any PHP warning from the plugin.
  On a pass it commits the raised "Tested up to" itself, and on a failure it opens an issue.
  Licensed plugins for the tests come from a private repository and are deleted after each job.
- **Release deploy**: publishing a GitHub release checks that the tag and the plugin's version numbers match, then deploys to WordPress.org after my approval.

PHP, GitHub Actions, Bash, WP-CLI.

### Docker and self-hosting

- [**home-server-stack**](https://github.com/HGinnerup/home-server-stack): a modular home server for a Raspberry Pi, running my own passwords, git with CI, photos, file sync, VPN egress and backups.
  Each service is its own Docker Compose module with no shared Docker network; modules reach each other over a private Tailscale network, and the only public entry is one proxy behind its own VPN tunnel.
  A Bash CLI installs, starts, updates and publishes the modules and sets up the Tailscale policy through its API; private modules plug in from their own repositories as extensions, with automated checks for the module loading.
  Docker Compose, Bash, Tailscale, WireGuard, restic.

### Web and tools

- [**VideoLink**](https://github.com/HGinnerup/VideoLink): a Node.js and TypeScript server and client that keep several viewers' video playback in sync over WebSockets.
- [**P2**](https://github.com/HGinnerup/P2): multi-agent pathfinding for autonomous pallet lifters in transit warehouses (2020, group project of seven), in TypeScript.
- [**OverleafHistory**](https://github.com/HGinnerup/OverleafHistory): a TypeScript userscript that adds back and forward navigation between the files you open in Overleaf.
- [**TotpAutofill**](https://github.com/HGinnerup/TotpAutofill): a userscript that generates and fills in TOTP codes, with a README that is honest about how it weakens two-factor authentication.
- [**geogebra-svg**](https://github.com/HGinnerup/geogebra-svg): turns an SVG's lines and Bézier curves into a GeoGebra script, with the curves computed by nested linear interpolation.

### AI coding agents

- [**How I work with AI coding agents**](https://github.com/HGinnerup/HGinnerup/blob/main/working-with-ai-agents.md): agent-board, my own project board where Claude Code and Codex agents and I work the same cards, with per-project rules for what an agent may do alone.
  Node.js service and CLI, React and TypeScript web UI; its code is private, so the page shows it at work.

## Education

- **MSc, Computer Science**, Aalborg University, 2022–2024, specialised in Modelling and Verification.
- **BSc, Computer Science**, Aalborg University, 2019–2022.
- **Web-Integrator** with a focus on ASP.NET MVC, Tech College Aalborg, 2015–2016.

Every semester at Aalborg University is a project in a team of about six, so I am used to splitting a problem, agreeing on requirements and sharing a codebase through Git and a kanban board.
My last two projects, the thesis among them, were in teams of two.

## Contact

[LinkedIn](https://www.linkedin.com/in/hginnerup/)
