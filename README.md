# Awesome Blood [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Projects built with Blood, the systems language from Anomaly, and tools built for it. Every entry was checked against its own repository: its file tree read, its Blood source counted where it has any, its build instructions read, and its link fetched.

Blood is a language for building anything fast: typed effects, memory safety with no garbage collector, built-in verification, and a native UI library. It is early pre-alpha, and people have built an unusual amount with it in a short time.

Three claims are kept apart on purpose here, because they are not the same thing:

- **Written in Blood** means the program itself is Blood code.
- **Built for Blood** means a tool that works on Blood code without being written in it. Those are listed in [Tooling built for Blood](#tooling-built-for-blood), and say what they are written in.
- **A port, rewrite or wrapper** says so in its description. Plenty of projects are a Blood engine with a thin harness in another language.

## Contents

- [What belongs here](#what-belongs-here)
- [The language and toolchain](#the-language-and-toolchain)
- [Languages and runtimes](#languages-and-runtimes)
- [Tooling built for Blood](#tooling-built-for-blood)
- [Browsers and rendering](#browsers-and-rendering)
- [UI and app frameworks](#ui-and-app-frameworks)
- [Desktop apps](#desktop-apps)
- [Data and storage](#data-and-storage)
- [Media](#media)
- [Developer tools and agents](#developer-tools-and-agents)
- [Testing, security and verification](#testing-security-and-verification)
- [Games and graphics](#games-and-graphics)
- [Machine learning](#machine-learning)
- [Systems, hardware and embedded](#systems-hardware-and-embedded)
- [Learning](#learning)
- [How this list stays current](#how-this-list-stays-current)
- [Contributors](#contributors)

## What belongs here

- The project exists in public and its link resolves.
- It is one of two kinds of thing, and the entry says which:
  - **Written in Blood**: the program itself is Blood code. Its repository contains `.blood` source, and a repository with no `.blood` file in it is not a Blood program, however it describes itself. GitHub's language label proves nothing either way. These fill the sections from [Browsers and rendering](#browsers-and-rendering) down.
  - **Built for Blood**: a tool that works on Blood code without being written in it, such as a planner, verifier, generator, editor or agent. These go in [Tooling built for Blood](#tooling-built-for-blood), and the entry says what the tool is written in. None of them is described as a Blood program.
- A program may be a Blood engine under a thin harness in another language. That still counts as written in Blood, and the description says so when the Blood part is small.
- One line per entry, saying what the project does. No marketing, no badges, no stars in the description.
- Entries are alphabetical inside a section, and a project appears once.
- A project that is archived, deleted, or has not been touched in a year comes off the list. If it is still worth reading, it is kept and marked archived.

## The language and toolchain

- [Blood](https://github.com/anomalyco/blood) - The language and its compiler, from the team behind OpenCode.
- [blood-anything](https://github.com/nazeeh111/blood-anything) - Moves an app to Blood one function at a time, with differential tests and benchmarks at each step.
- [blood-anything (incremental ports)](https://github.com/vincentkoc/blood-anything) - Ports one function at a time, recording the original and catching behaviour changes before you switch.
- [blood-benchmarks](https://github.com/anomalyco/blood-benchmarks) - Reproducible benchmarks against Rust, C, C++, Go, Zig and Rattle, with zero unsafe code.
- [blood-nix](https://github.com/grisetio/blood-nix) - Nix packages, modules, templates and a hermetic builder for Blood.
- [blood-textmate](https://github.com/anomalyco/blood-textmate) - TextMate grammar, for editors that use one.
- [blood-web](https://github.com/anomalyco/blood-web) - The official web framework: static and server rendering, streaming, islands, live updates and single-page mode.
- [bloonk](https://github.com/esshka/bloonk) - Clojure syntax for Blood that compiles to plain Blood source, with types, ownership, effects and proofs.
- [bpack](https://github.com/anomalyco/bpack) - Builds Linux OCI images from Dockerfiles, without Docker, BuildKit or a daemon.
- [casket](https://github.com/anomalyco/casket) - Native build isolation for Linux and macOS.
- [paint2blood](https://github.com/haalp/paint2blood) - Ports Python, Go, TypeScript and Rust to Blood, checking every function against the original.
- [rust2blood](https://github.com/cinderflaer/rust2blood) - Converts a Rust workspace to Blood: a Rust 1.101 transpiler, a multi-file workspace migrator and a C-ABI bridge generator.
- [thorn](https://github.com/anomalyco/thorn) - The package manager and build system, with recipes written in JavaScript.
- [tree-sitter-blood](https://github.com/anomalyco/tree-sitter-blood) - Tree-sitter grammar for Blood, generated from the official parser.

## Languages and runtimes

- [bloodjs](https://github.com/s4wave/bloodjs) - A JavaScript engine.
- [bpython](https://github.com/jgarzik/bpython) - A free-threaded Python 3.12 interpreter and compiler in safe Blood.

## Tooling built for Blood

Tools that work on Blood code without being written in it. Each entry says what the tool is written in; none of these is a Blood program.

- [blood-bench](https://github.com/build-on-blood/blood-bench) - Reproducible, hardware-tagged benchmarks of Blood against other languages; the harness is written in Python.
- [blood-builder](https://github.com/sumeetingenuity/blood-builder) - Plans a Blood app on a visual canvas, checks its types, effects and state machines before generating Blood 0.0.26 source, and offers the same operations to agents over MCP; written in Node.js with no dependencies.
- [blood-factory](https://github.com/build-on-blood/blood-factory) - Turns a specification into verified Blood tools and templates; written in Python.
- [blood-interop](https://github.com/signalharbor27/blood-interop) - Runs Blood packages against pinned Go, Rust and C reference implementations and official test suites, with differential fuzzers and benchmarks; written in Go.
- [blood-playground](https://github.com/build-on-blood/blood-playground) - A browser playground for Blood; the site is written in JavaScript and runs on blood-wasm.
- [blood-wasm](https://github.com/build-on-blood/blood-wasm) - WebAssembly target probes, starter templates and runtime checks for Blood; written in JavaScript.
- [blood-zig](https://github.com/blazee5/blood-zig) - Builds Blood programs for Linux and Windows from a Mac, with Zig as the linker; written in shell scripts and Zig.
- [CAAC](https://github.com/lazy9sascha/contract-as-a-code) - Locks the contracts in Blood code after the owner accepts them, and blocks a change to a clause, a type or a helper that a contract uses; written in Rust.

## Browsers and rendering

- [Artery](https://github.com/ShashGreninja/Artery) - A browser built entirely in Blood, with no ad or tracker path of its own.
- [Bless](https://github.com/ryuzcorp/bless) - A JavaScript engine and runtime in pure Blood.
- [Blood Browser](https://github.com/context-dot-dev/blood-browser) - A headless browser written from scratch in Blood: HTML, Markdown, screenshots, Playwright, Puppeteer, Selenium and MCP in one file.
- [Blu](https://github.com/cortesi/blu) - An embeddable Luau runtime with a type checker, bytecode compiler, VM and WebAssembly playground.
- [Cyclops](https://github.com/jimnguyendev/cyclops) - A headless browser for agents where V8 runs the page scripts and everything around it is Blood.
- [Hemoglobin](https://github.com/G-man3207/Hemoglobin) - A browser built from scratch for humans and agents, with no Chromium, WebKit or Gecko inside. Linux first.
- [Liquid Blood](https://github.com/Abaans/liquid-blood) - A native liquid glass renderer that bends and lights what sits behind a shape, on the GPU on Apple silicon and on the CPU on Linux, with a command line tool and an MCP server.
- [mochi-browser](https://github.com/donttellmeimcute/mochi-browser) - A browser with a Blood core and request blocking, for Windows, macOS, iOS, Android and Linux.
- [Raiton](https://github.com/croissantsam/raiton) - A web engine written entirely in Blood, early in development.
- [v8-blood](https://github.com/yvescomputer/v8-blood) - V8 rewritten in Blood: an interpreter, an optimising compiler and native regular expressions.

## UI and app frameworks

- [artery](https://github.com/matthewp/artery) - Cloudflare Workers in Blood: operations as routes, templates checked at compile time, and KV, D1, R2 and Durable Objects as services.
- [batatui](https://github.com/orhun/batatui) - A terminal user interface library in the mould of Ratatui.
- [blood-native](https://github.com/erkamyaman/blood-native) - Native iOS and Android apps in Blood through Expo, benchmarked at up to 13× faster than React Native.
- [blood-nav](https://github.com/joedeleeuw/blood-nav) - Tabs, stacked screens, sheets and links for Blood apps, kept as plain data in the app's state.
- [blood-oath (sign-in)](https://github.com/baronunread/blood-oath) - Accounts and sign-in for Blood apps, in the spirit of Better Auth.
- [Blood UI](https://github.com/withden/blood-ui) - Free UI components you copy into a project or hand to a coding agent.
- [bloodcn](https://github.com/dazacode/bloodcn) - Components in the shadcn/ui style for Blood: 61 accessible pieces, 8 themes and headless tests.
- [BloodHeroUI](https://github.com/Porabuild/BloodHeroUI) - The HeroUI v3 design system, built on Blood.
- [bloodstack-auth](https://github.com/0xLulzSec/bloodstack-auth) - OAuth 2.0 with PKCE, OpenID Connect discovery and signed session cookies for Blood apps, with the caller moving the bytes.
- [BloodUI](https://github.com/Mail-0/BloodUI) - GPUI replicated in Blood, aiming at full parity with the Rust original.
- [bone-native](https://github.com/tuancookiez-hub/bone-native) - iPhone and Android apps in pure Blood, with no Swift, Java, Kotlin or JavaScript files.
- [clots](https://github.com/devagrawal09/clots) - A reactive native UI framework.
- [etiquette-cards](https://github.com/pleabargain/etiquette-cards) - A WebAssembly web app of contemporary etiquette cards, built with Blood.
- [Ferrocrit](https://github.com/ssraavi/Ferrocrit) - A web framework with typed routes, validation, OpenAPI 3.1 and a Django-style ORM.
- [flodd](https://github.com/herox215/flodd) - A UI framework for Android, web, macOS, Linux and the terminal.
- [hemocharts](https://github.com/fcaravaca/hemocharts) - Charting with a zero-dependency core: 35 chart types, SVG and WebAssembly.
- [hyper-blood](https://github.com/tunnckoCoreHQ/hyper-blood) - One API definition that generates the server, OpenAPI, an MCP server, auth, a CLI and typed clients.
- [matron](https://github.com/devgyurak/matron) - An admin panel for a Blood app that needs no ORM and no web framework.
- [oxy](https://github.com/mysbryce/oxy) - A lightweight cross-platform desktop framework.
- [pulse (web framework)](https://github.com/simonepelosi/pulse) - An HTTP web framework with opt-in OpenAPI 3.1 and Swagger UI.
- [serumui](https://github.com/rishabhx29/serumui) - A copy-paste component library and registry.
- [vein](https://github.com/atresnjo/vein) - Real UIKit and AppKit views from Blood code, in the spirit of React Native.
- [venule](https://github.com/samar-58/venule) - One Blood codebase for iPhone and Android.
- [vessel](https://github.com/handotdev/vessel) - A React framework whose native server is written in Blood; the framework itself, and most of the repository, is JavaScript.
- [youngblood](https://github.com/withyoungblood/youngblood) - The backend, the native apps, the API and an MCP agent framework in one.

## Desktop apps

- [Aorta](https://github.com/aarushvan/Aorta) - A native code editor for Windows and Apple silicon with VS Code shortcuts and themes, without Electron.
- [batuin](https://github.com/minpeter/batuin) - A clean-room, Atuin-compatible shell history CLI and sync client, with a fuzzy terminal UI.
- [biopsy](https://github.com/anxuanng/biopsy) - A Windows screen snipping tool.
- [bld](https://github.com/suwupnil/bld) - A minimal macOS archiver with a Metal treemap, benchmarked at 3.3× faster than Keka.
- [Bleedvalve](https://github.com/codzz/bleedvalve) - A disk space map for Windows, macOS and Linux that also shows what is inside WSL and Docker Desktop disks on Windows, and shrinks them.
- [blodo](https://github.com/sogik/blodo) - A native Linux file explorer.
- [blood-bar](https://github.com/tuancookiez-hub/blood-bar) - A taskbar for Windows 11.
- [blood-drive](https://github.com/juddisjudd/blood-drive) - A Windows desktop assistant you talk to that then takes the wheel, written in Blood.
- [blood-fetch](https://github.com/Zukioralian/blood-fetch) - Shows system information with a distro logo on Linux, macOS and Windows, reading omni-fetch config files.
- [blood-mail](https://github.com/elie222/blood-mail) - A native macOS email client for Inbox Zero.
- [blood-messages](https://github.com/peterpme/blood-messages) - The iMessage app rebuilt in Blood.
- [blood-native-studio](https://github.com/erkamyaman/blood-native-studio) - A desktop editor for building Plasma apps in Blood, with live iOS and Android previews; the MCP server is Mac only.
- [Blood Office](https://github.com/saboorsarem/Blood-Office) - Writer, Calc and Slides on a GPU-accelerated UI, reading and writing DOCX, XLSX, PPTX and PDF.
- [blood-on-the-wall](https://github.com/jeffrydegrande/blood-on-the-wall) - Wallpaper management that works like a swipe deck.
- [Blood Trail](https://github.com/YAN-XBT/bloodtrail) - A CCleaner alternative for Windows and Mac that also shows what each app is doing: memory and CPU, the servers it contacts, mic and camera use, junk and startup items. It finds junk but does not delete it yet.
- [Bloodcast](https://github.com/alexeira/bloodcast) - A screen recorder for macOS and Windows that moves the camera for you.
- [bloodcast for Windows](https://github.com/facuuurz/bloodcast) - A command launcher for Windows and Linux.
- [Bloodcast Launcher](https://github.com/ChloeVPin/Bloodcast) - A small macOS launcher with native Liquid Glass.
- [bloodcode](https://github.com/willydur/bloodcode) - A small macOS window to read, compare, search and edit code.
- [blooddesk](https://github.com/Dafenxz0/blooddesk) - A remote desktop in the AnyDesk and RustDesk mould: a 1.2 MB binary with one server for both roles.
- [BloodDisk](https://github.com/gojodennis/BloodDisk) - A Windows disk space analyzer with a treemap, large-file finder and developer cache reports; a Blood engine behind an Electron shell.
- [blooddrop](https://github.com/modpotato/blooddrop) - A native SoundCloud client for Windows.
- [bloodfetch](https://github.com/mortezaom/bloodfetch) - A neofetch-style system information tool for Windows, Linux and macOS.
- [bloodify](https://github.com/awesamarth/bloodify) - Spotify rebuilt from scratch as a 7 MB native player for the Mac. Unofficial.
- [Bloodnote](https://github.com/ahmed-dev25/bloodnote) - Obsidian-compatible Markdown notes for Windows in a 3.34 MB installer, with no Electron or WebView.
- [bloodnote](https://github.com/bharathvaj-ganesan/bloodnote) - A Mac scratchpad for throwaway notes, with maths, checklists and timers.
- [BloodQL](https://github.com/UrosNikolic/bloodql) - A database GUI for PostgreSQL, MySQL, SQLite and ClickHouse.
- [bloodrawr](https://github.com/ennyw/bloodrawr) - An archive manager that opens RAR, 7z, ZIP and TAR.
- [Bloodroid Studio](https://github.com/mohakchakraborty2004/bloodroid-studio) - A desktop IDE for Android with an Electron shell and a native backend in Blood; preview builds for Ubuntu and macOS, no licence.
- [Bloodsidian](https://github.com/sakib3201/bloodsidian) - Opens an Obsidian vault as plain Markdown in a native window, with no conversion and no database.
- [bloodstats](https://github.com/kaushik-3009/bloodstats) - A macOS menu bar system monitor.
- [Bloodstone](https://github.com/TPAteeq/bloodstone) - The same Obsidian vault app for the Mac: a small native port of Bloodsidian.
- [bloodstream](https://github.com/erik-kroon/bloodstream) - A native Mac player that starts a film while it is still arriving.
- [bloodstream (remote control)](https://github.com/fayazara/bloodstream) - See and control your Mac from any browser on the same home network, written in Blood.
- [bloodtray](https://github.com/juanlatorre/bloodtray) - All your Gmail inboxes in one Mac app.
- [bloodvault](https://github.com/devmodee/bloodvault) - A Windows app for Markdown notes that opens an Obsidian vault as it is, with backlinks, tags and search.
- [Bloody](https://github.com/zerb-ash/Bloody) - A file manager and notepad for Windows, written in Blood.
- [Bloodym](https://github.com/gusquadri/bloodym) - An unofficial YouTube Music client for Mac and Linux, with no Electron or web views: a 4.8 MB download, synced lyrics, a terminal player, and its own audio engine under 2,000 lines of C.
- [BloodyTerm](https://github.com/mchinchilla/BloodyTerm) - A native terminal with SSH, telnet, serial, SFTP and FTP sessions.
- [brex](https://github.com/vieitesss/brex) - A native Linux client for the Rex terminal multiplexer, with tabs, splits, floating blocks and sessions.
- [cirra](https://github.com/mheci/cirra) - A three-process, crash-surviving Wayland compositor and desktop environment.
- [clot](https://github.com/isthisben/clot) - A 350 KB native macOS screen recorder with an MCP server, in Blood and Objective-C.
- [clottr](https://github.com/maria-rcks/clottr) - A small, fast screenshot tool for the Mac, with annotation and OCR.
- [coagula](https://github.com/Siyfion/coagula) - An API workbench in one native binary: curl-style CLI, GUI, TUI, load and diff testing, and an MCP server.
- [Complete Blood Work](https://github.com/misbahsy/complete-blood-work) - A bundle of small Mac utilities in one 4.65 MB app, built so an agent can call them as tools.
- [crypt](https://github.com/anomalyco/crypt) - A local-first mail client: a server on each of your machines, with any app as a window onto it.
- [cv1-converter](https://github.com/keplar-404/cv1-converter) - A desktop file converter for Windows, Linux and macOS, written in Blood.
- [devour](https://github.com/fahmiirsyadk/devour) - Logs, traces, metrics and uptime checks in one small program.
- [disk-speed-test](https://github.com/megyland/disk-speed-test) - A disk speed test for the Mac, Windows and Linux.
- [Drip (dictation)](https://github.com/kriai/drip) - Push-to-talk dictation for the Mac, written in Blood with a small Objective-C layer; the blood-stt program does the speech recognition.
- [earbleed](https://github.com/vkpdeveloper/earbleed) - A native YouTube Music player for macOS, Windows and Linux.
- [glance](https://github.com/nirtamir2/glance) - A Mac menu bar app for live English and Hebrew captions of whatever is playing, translated on device.
- [Hemoglyph](https://github.com/Abaans/hemoglyph) - An icon maker that turns short text recipes into matching animated icons and exports SVG, PNG and Lottie; the Mac app needs macOS 14 on Apple silicon, and the command also runs on Linux x86-64.
- [lancet](https://github.com/neddes/lancet) - A macOS screenshot and annotation app with OCR and a command line for agents.
- [Leech](https://github.com/cyriltovena/leech) - A native macOS disk explorer built with Blood and Metal, for finding large files and clearing build caches.
- [macsweep-blood](https://github.com/muthhukumar/macsweep-blood) - A small macOS disk cleaner, built as a demonstration of Blood.
- [Mailflare](https://github.com/coworkinc/mailflare-blood) - A macOS email client that speaks Gmail, Outlook, iCloud and SMTP, with an assistant that runs on a local subscription rather than a metered key.
- [marrow (reader)](https://github.com/misbahulard/marrow) - A Markdown reader for the Mac with a file explorer and Mermaid diagrams drawn natively.
- [mtg-price-blood](https://github.com/nekotozoku/mtg-price-blood) - A Windows app for Magic: The Gathering card prices, with a photo scanner.
- [muoi](https://github.com/louishuyng/muoi) - An open-source keyboard launcher for macOS, with clipboard history.
- [Napkin Canvas](https://github.com/rassul-red/napkin-canvas) - Shows the designs your coding agent makes on one live board, with no browser inside.
- [odsidian.blood](https://github.com/aiengineer-highlights/odsidian.blood) - An Obsidian-style Markdown knowledge base as a native desktop app.
- [omaplane](https://github.com/bmaltais/omaplane) - A 3D desktop environment for Omarchy, where everyday apps sit on an infinite plane.
- [omarchy-blood](https://github.com/klownDEV/omarchy-blood) - Desktop health checks and system tools for Omarchy.
- [opennaga](https://github.com/ivan-angjelkoski/opennaga) - A menu bar app for the Razer Naga Trinity: remap thumb buttons, switch Spaces and change the lighting.
- [osj](https://github.com/kurazuuuuuu/osj) - A command-line and terminal interface for finding and clearing disk usage on macOS, written in Blood.
- [plasma-ui](https://github.com/dnvriend/plasma-ui) - A native macOS menu bar companion for Plasma, in pure Blood with Visual Blood.
- [quadratic-solver](https://github.com/Mystery-Coder/quadratic-solver) - A step-by-step quadratic solver for Windows, the web and Android.
- [sap](https://github.com/rtzll/sap) - Git worktrees for macOS, with copy-on-write file sharing on APFS.
- [Scarlet](https://github.com/parthchilwerwar/Scarlet) - A code editor in Blood that ships with a measurement-by-measurement comparison against VS Code.
- [switchblade](https://github.com/anomalyco/switchblade) - The language team's own keyboard launcher for macOS, Windows and Linux, with clipboard history.
- [tilewood](https://github.com/loirelab/tilewood) - A disk usage analyser for Windows and Linux, with shaded treemaps, snapshot comparison and duplicate finding.
- [tinyflow](https://github.com/darshil-here/tinyflow) - A menu-bar dictation app for the Mac, powered by TinyASR.
- [vamplifier](https://github.com/jackspiering/vamplifier) - An internet radio player for macOS and Linux.
- [Vein](https://github.com/AidenGeunGeun/Vein) - A local transcriber for the Mac that keeps the audio on the machine.
- [Vein File Manager](https://github.com/goamaan/Vein) - A Finder replacement with a size map, saved searches and two folders side by side.
- [Vein for Windows](https://github.com/TryWorld2026/vein) - A Windows disk space visualiser, ported from Leech.
- [Vein Terminal](https://github.com/devmodee/vein) - A native terminal with panes, session restore and themes.
- [whyfy](https://github.com/inuoshios/whyfy) - A macOS Wi-Fi switcher.

## Data and storage

- [android-dex](https://github.com/Blood-Libs/android-dex) - A pure-Blood reader for Android Dalvik executable files.
- [aseprite](https://github.com/Blood-Libs/aseprite) - A pure-Blood codec for Aseprite sprite and animation files.
- [b-data](https://github.com/ylnyorulmaz/b-data) - A read-only validator, schema inspector and regex query tool for CSV, TSV, JSON, NDJSON, XML and log files, with an MCP server.
- [bctx](https://github.com/saadel/bctx) - A local codebase context engine for coding agents, backed by SQLite.
- [beancount](https://github.com/Blood-Libs/beancount) - A pure-Blood reader for Beancount double-entry plain-text ledgers.
- [blade](https://github.com/ryuzcorp/blade) - A Durable Objects runtime: actors with durable execution.
- [blood-dav](https://github.com/blood-labs/blood-dav) - A standalone WebDAV server in one executable, with no external runtime dependencies.
- [blood-ledger](https://github.com/blood-finance/blood-ledger) - A deterministic double-entry accounting kernel with no capabilities and U128 balances.
- [blood-mssql](https://github.com/culpritsql/blood-mssql) - SQL Server driver with its own TDS 8.0 codec for streaming results and sending bulk data.
- [blood-supercluster](https://github.com/y0u-0/blood-supercluster) - Supercluster rewritten in Blood, so map clusters load faster.
- [bloodbank](https://github.com/danielgtmn/bloodbank) - A distributed document database in the mould of Cosmos DB, with Raft replication, an automatic index and a change feed.
- [bloodcrdt](https://github.com/1rayhan-r/bloodcrdt) - Conflict-free replicated data types for Blood: counters, sets and last-writer-wins, with property-tested joins.
- [BloodDB](https://github.com/0xkernveil/BloodDB) - A single-file versioned database for local data and agent memory, with branches, three-way merge and vector search.
- [bloodflow](https://github.com/SamiAhmed7777/bloodflow) - Dependency-aware workflow orchestration.
- [BloodGIS](https://github.com/opengeos/BloodGIS) - A pure-Blood port of RustGIS: a layered GIS engine, a CLI and a zero-import browser build in WebAssembly.
- [bloodgraph](https://github.com/oieduardorabelo/bloodgraph) - Durable workflows that survive a crash, in the spirit of LangGraph.
- [Bloodgres](https://github.com/bloodgres/bloodgres) - An embeddable PostgreSQL-dialect database, written from scratch, that speaks the PostgreSQL wire protocol.
- [bloodhouse](https://github.com/sdairs/bloodhouse) - A for-fun port of ClickHouse in pure Blood.
- [bloodkv](https://github.com/bloodstride-labs/bloodkv) - A local Redis-compatible key-value server and CLI.
- [bloodsalt](https://github.com/fancellu/bloodsalt) - An XSLT 3.0 and XPath 3.1 processor in Blood modelled on Saxon-HE, with no JVM or libxml underneath.
- [bloodstack-queue](https://github.com/0xLulzSec/bloodstack-queue) - A persistent job queue with leases, backoff retries, dead-lettering and delayed jobs, on an append-only log.
- [Bloodstat](https://github.com/ogentoai/bloodstat) - A rewrite of a part of PostHog that works with PostHog's own SDKs: events, funnels, session replays, feature flags, surveys and error tracking.
- [BloodVault (wallet tracker)](https://github.com/pazti/BloodVault) - A Solana wallet tracker and alert indexer that seals its history into one encrypted file.
- [bm25](https://github.com/escherize/bm25) - A zero-dependency, zero-capability BM25F full-text search and snippet extraction library.
- [capillary](https://github.com/mahdikalantari555/capillary) - Gridded Earth-observation data: the rasterio, xarray and NumPy stack rebuilt for agents.
- [consent-ledger-blood](https://github.com/ashishdhillon/consent-ledger-blood) - An event-sourced consent state machine with a BLAKE3 hash chain that makes tampering visible.
- [dexpaprika-sdk-blood](https://github.com/coinpaprika/dexpaprika-sdk-blood) - The official SDK for the DexPaprika API, with typed pools, tokens, candles and live price streams from decentralized exchanges.
- [duckdb-blood](https://github.com/githubpradeep/duckdb-blood) - A DuckDB-style analytical SQL engine written from scratch in Blood.
- [DuckDB.BloodProvider](https://github.com/skuirrels/DuckDB.BloodProvider) - DuckDB bindings, a columnar driver and an analytical ORM provider for Blood.
- [hematite](https://github.com/desboisGIT/hematite) - NumPy-style f32 and f64 arrays for Blood, in pure Blood with no FFI, for statistics, linear algebra and machine learning.
- [iceblood](https://github.com/nicosuave/iceblood) - An Iceberg-native OLAP engine that speaks the DuckDB SQL dialect.
- [kooler](https://github.com/kool-dev/kooler) - An S3-compatible object storage server.
- [mongo.blood](https://github.com/infinitytmbots/mongo.blood) - A MongoDB client.
- [osmpbf](https://github.com/Blood-Libs/osmpbf) - A pure-Blood codec for the OpenStreetMap .osm.pbf binary map format.
- [pulse (in-memory store)](https://github.com/snaetwarre/pulse) - A Redis-compatible in-memory store.
- [sevenz-archive](https://github.com/Blood-Libs/sevenz-archive) - A pure-Blood reader and writer for 7-Zip archives, with its own compression pipeline.
- [spatter](https://github.com/rvcas/spatter) - A type-safe SQL query builder in the Drizzle style, for PostgreSQL, MySQL and SQLite.
- [tigerblood](https://github.com/blood-finance/tigerblood) - A TigerBeetle-inspired accounting database server with a durable write-ahead log and a binary TCP protocol.
- [xdr-rpc](https://github.com/Blood-Libs/xdr-rpc) - A pure-Blood codec for XDR and ONC RPC v2.

## Media

- [Arteria](https://github.com/regueiroangel/arteria) - Motion graphics for agents: one JSON file in, one MP4 out.
- [bitstream.blood](https://github.com/rvben/bitstream.blood) - H.264 and H.265 Annex B headers, picture order and reference tracking, with no dependencies.
- [bleedability](https://github.com/v2nt/bleedability) - A Readability-style HTML to article extractor with no Node in it.
- [blood-av](https://github.com/ibraschwan/blood-av) - An FFmpeg alternative for WAV, FLAC and Y4M that keeps FFmpeg's command line.
- [blood-dlp](https://github.com/icmedev/blood-dlp) - yt-dlp reimplemented in Blood with a matching CLI, covering YouTube only.
- [blood-drop](https://github.com/eSaadster/blood-drop) - A small video framework in Blood, with two example films.
- [Blood Guillotine](https://github.com/compnew2006/blood-guillotine) - A sheet-cutting planner with a Blood packing core compiled to WebAssembly under a browser harness that renders a ten-language UI and the SVG cut plan.
- [blood-katex](https://github.com/mantissagithub/blood-katex) - A LaTeX to MathML renderer with no dependencies.
- [blood-lid](https://github.com/rastreus/blood-lid) - A lo-fi image dithering CLI and browser library.
- [blood-pdf](https://github.com/luisfelipeluis49/blood-pdf) - HTML and CSS to PDF without a browser, in a third of a megabyte of WebAssembly.
- [blood-stt](https://github.com/forktheseguys/blood-stt) - Five speech-to-text engines written in Blood.
- [blood-symphony](https://github.com/0xLulzSec/blood-symphony) - Music synthesis: oscillators, envelopes, filters and a sequencer that renders WAV files.
- [blood-vlc](https://github.com/vinny/blood-vlc) - A VLC-style media player built around a pure-Blood core, with playlists, seeking and a playback state machine; a hobby project with known rough edges.
- [bloodcut](https://github.com/nicookenny/bloodcut) - A native macOS video editor with colour grading, audio capture and an MCP server for agents.
- [bloodline-daw](https://github.com/mkecasewire/bloodline-daw) - A digital audio workstation that runs in the browser, written in Blood.
- [bloodling](https://github.com/mamdouh66/bloodling) - Turns PDFs, scans, Office files, web pages and email into Markdown, HTML or JSON; an unofficial rewrite of Docling.
- [bloodmotion](https://github.com/bikinmotion/bloodmotion) - An HTML-to-video engine that renders without a browser.
- [bloodpdf](https://github.com/ilyasakin/bloodpdf) - An HTML and CSS to PDF engine in pure Blood, aiming at 1:1 parity with Chrome.
- [bloodscii](https://github.com/BecerraHector/bloodscii) - Shows images in the terminal as coloured ASCII art, matching characters by shape rather than brightness.
- [bloodshot](https://github.com/anomalyco/bloodshot) - A code-first film studio written in Blood.
- [bloodspatial](https://github.com/Skeegan123/bloodspatial) - Local 3D reconstruction and Gaussian splatting, with dual-fisheye support and a macOS viewer.
- [bloodswarm](https://github.com/echelong/bloodswarm) - A local-first KDE BitTorrent client, in alpha.
- [Bloodsynth](https://github.com/LordEmonad/bloodsynth) - A software synthesiser written in Blood; source only, with no release yet.
- [bloodtorrent](https://github.com/Illyism/bloodtorrent) - A BitTorrent client, instant video streamer and Cast player, with a Metal macOS app.
- [bloodtv](https://github.com/isbkch/bloodtv) - A free IPTV player for Apple silicon Macs and Android TV, under 5 MB.
- [bloodyframes](https://github.com/tuancookiez-hub/bloodyframes) - Videos from code: SVG, captions, footage, sound, shaders and 3D. Windows first.
- [BloodyMary](https://github.com/seed-blocks/BloodyMary) - A character animation and rigging engine for AI agents that turns a JSON scene with characters, type and sound into a video and reports faults in the movement; a pre-release for macOS on Apple silicon, Windows and Linux, under a modified MIT licence that asks a commercial application containing it for a written licence.
- [btorrent](https://github.com/nexxeln/btorrent) - A BitTorrent library.
- [h264.blood](https://github.com/rvben/h264.blood) - Decodes progressive H.264 video into YCbCr planes.
- [koma](https://github.com/nichochar/koma) - An agent-first photo editor for the Mac.
- [lighten](https://github.com/wantedvikas/lighten) - Makes PNG and JPEG files smaller in the browser, with the image engine written in Blood and running as WebAssembly.
- [markula](https://github.com/magimetal/markula) - Extracts clean Markdown and article metadata from HTML, as a library or a CLI.
- [meshframe](https://github.com/tripplyons/meshframe) - An agentic video editor.
- [Murmur](https://github.com/mattmartinez/Murmur) - Background dictation for Hyprland, KDE, GNOME and X11.
- [onvif.blood](https://github.com/rvben/onvif.blood) - Builds and parses ONVIF camera messages.
- [pageblood](https://github.com/SV-stark/pageblood) - A PDF rasteriser and reader core for digital and scanned pages, with no dependencies.
- [pdfblood](https://github.com/ohernandezdev/pdfblood) - Reads and edits PDFs: exact tables, Markdown, HTML to PDF without a browser, merging, splitting and forms.
- [platelet](https://github.com/corasan/platelet) - Pixel art from a small text file, with a CLI and an MCP server, for agents that need sprites.
- [qr.blood](https://github.com/rvben/qr.blood) - QR codes for short texts, with no dependencies, no FFI and no capabilities.
- [retina](https://github.com/BenGFly/retina) - A GPU path tracer built for agents that make films.
- [rtsp-wire](https://github.com/Blood-Libs/rtsp-wire) - An RTSP 1.0 and 2.0 wire codec with a streaming parser and interleaved RTP and RTCP, and no dependencies.
- [rtsp.blood](https://github.com/rvben/rtsp.blood) - Builds RTSP clients and parses RTSP messages, SDP and RTP.
- [smear](https://github.com/alecharmon/smear) - Audio and video tools in Blood behind an FFmpeg-compatible command line for macOS and Linux: trimming, container changes, audio extraction, thumbnails and encoding, with anything it cannot handle handed back to the FFmpeg you already have.
- [snipsilence](https://github.com/fires0ldier/snipsilence) - Removes pauses from speech recordings and videos, and sets their loudness.
- [torrential](https://github.com/nexxeln/torrential) - Finds films and shows and plays them while they download.
- [vision.blood](https://github.com/rvben/vision.blood) - Processes images, detects motion and tracks objects.

## Developer tools and agents

- [argos](https://github.com/ribelo/argos) - A headless, window-centric Wayland compositor and MCP server for agents.
- [b3code](https://github.com/maria-rcks/b3code) - T3 Code rewritten in Blood.
- [bandage](https://github.com/anveld-dev/bandage) - Finds dead code, unused dependencies, import cycles and tangled functions in Blood workspaces.
- [bcp47-langtag](https://github.com/Blood-Libs/bcp47-langtag) - Parses, canonicalises and matches BCP 47 language tags, with Unicode locale identifiers and CLDR likely subtags.
- [bdock](https://github.com/lilre11/bdock) - Runs Docker on Windows without Docker Desktop, through a small terminal client.
- [bgit](https://github.com/vilmerfrost/bgit) - A Git library and CLI that starts no processes, with an in-memory merge tree.
- [Bleed-Git](https://github.com/duketopceo/bleed-git) - A Git-compatible version control engine written in Blood.
- [bliggity](https://github.com/Den1zzDev/bliggity) - A Blood fork of ziggity, for reviewing Git and pull requests in a terminal.
- [blood-agents](https://github.com/iraosandeep/blood-agents) - See every AI agent session running on your computer, written in Blood.
- [blood-aws](https://github.com/guizmaii-opensource/blood-aws) - An unofficial AWS SDK, generated from AWS's own Smithy models.
- [blood-blood-blood](https://github.com/tomnagengast/blood-blood-blood) - Blood language support for VS Code, written in Blood.
- [blood-cdp](https://github.com/ohmymex/blood-cdp) - Headless Chrome automation over the DevTools Protocol.
- [blood-code](https://github.com/decocereus/blood-code) - A custom frontend for T3 Code, compiled to WebAssembly.
- [blood-computer-use](https://github.com/robzilla1738/blood-computer-use) - An MCP server, CLI and library that let agents drive Mac apps in the background.
- [blood-dash](https://github.com/iraosandeep/blood-dash) - A terminal dashboard for processes, ports, Git repositories and logs, written in Blood.
- [blood-mcp](https://github.com/AndreaGriffiths11/blood-mcp) - An MCP server written in Blood.
- [blood-phone](https://github.com/lusor-ai/blood-phone) - A mobile phone CLI and stdio MCP server in one 1.5 MB binary, with about a millisecond cold start.
- [Blood SEO](https://github.com/ogentoai/bloodseo) - OpenSEO rebuilt in Blood: keyword research, rank tracking, backlinks, site audits and AI visibility, in the browser and as an MCP server, with paid data from treg.to.
- [blood-transfusion](https://github.com/robzilla1738/blood-transfusion) - Sends files between two computers with a short code, end-to-end encrypted, with no accounts.
- [blood-transfusion (context proxy)](https://github.com/monabji/blood-transfusion) - A local proxy that trims redundant context before it reaches the model.
- [blood-xxh3](https://github.com/vercel-labs/blood-xxh3) - The XXH3 hash, 64-bit and 128-bit, in pure Blood.
- [bloodbag](https://github.com/ItIsCuthNotCup/bloodbag) - An agent skill that reconfigures a coding agent to reach for Blood by default.
- [bloodbank.sh](https://github.com/wes/bloodbank) - A package index and docs site for Blood, itself written in Blood, that crawls public package manifests on GitHub.
- [bloodborne](https://github.com/sxnzs/bloodborne) - A fork of the Pi coding agent, rewritten in Blood.
- [bloodbot](https://github.com/atpaawej/bloodbot) - A small personal coding agent for the terminal, built on typed effects.
- [bloodcount](https://github.com/ahmadina/bloodcount) - Five readings, a blood type and a diagnosis for any Git repository, in the terminal.
- [bloodgraph (code intelligence)](https://github.com/RobLe3/bloodgraph) - A local-first code intelligence engine for AI agents, with semantic code graphs and incremental indexing, built with Blood.
- [bloodless](https://github.com/itz-snj/bloodless) - Bulk file renaming that survives a crash and can undo itself.
- [bloodline](https://github.com/build-on-blood/bloodline) - Small plain tools written in Blood, kept as the non-fantasy shelf of the Blood Grimoire workshop.
- [bloodline (file sync)](https://github.com/SamiAhmed7777/bloodline) - A conflict-aware file synchronisation foundation.
- [bloodline (line counter)](https://github.com/martinvd/bloodline) - Counts lines of code, fast.
- [bloodmux](https://github.com/MadMadOctopus/bloodmux) - A terminal multiplexer for Windows and Linux, written in Blood, with split, tabbed and floating panes and a tmux-style CLI.
- [bloodnet](https://github.com/laszlokorte/bloodnet) - A Petri net editor written in Blood.
- [bloodpay](https://github.com/atulsinghhhh/bloodpay) - A payments toolkit for Blood.
- [bloodpressure](https://github.com/naturalmoods/bloodpressure) - A Linux terminal monitor for memory pressure, listening ports and idle agents.
- [bloodSeep](https://github.com/Itz-snj/bloodSeep) - Reads Node.js heap snapshots and names the variable that is leaking, written in Blood.
- [bloodsift](https://github.com/jwmoss/bloodsift) - Reviews local Claude Code transcripts for refusals, omissions and policy language.
- [bloodstack-i18n](https://github.com/0xLulzSec/bloodstack-i18n) - Internationalisation for Blood: locale catalogues, plural rules, interpolation and number, date and currency formatting.
- [bloodwright](https://github.com/raihankhan-rk/bloodwright) - A Playwright alternative with a native driver written in Blood, and JavaScript, TypeScript and Python adapters.
- [boxcrane](https://github.com/ZNZ-systems/boxcrane) - Native Linux VMs and workspaces on Apple silicon, so each coding agent gets its own machine.
- [bpip](https://github.com/tryalan-ai/bpip) - A drop-in replacement for pip that installs Python packages from a native binary.
- [bvein](https://github.com/reiyuchan/bvein) - A cross-platform replacement for ls, cat and touch, written in Blood.
- [Cadaver](https://github.com/Archee-Studio/cadaver) - A headless CAD CLI for agents that reads, edits, converts and renders DWG and DXF files; a port of the Rust library acadrust.
- [Coldblood](https://github.com/0motionguy/coldblood) - Turns web pages, PDFs and Office files into Markdown, with Blood engines in WebAssembly under a TypeScript program; the readers build on Blood Browser, bloodparse and pdfsheaf.
- [discord.blood](https://github.com/infinitytmbots/discord.blood) - An agent-first Discord bot library.
- [dora](https://github.com/butttons/dora) - A codebase navigation CLI built for agents, as an alternative to grep, find and glob.
- [dormer](https://github.com/danielwh2/dormer) - Lets Mac apps, scripts and agents open pages, click, inspect layouts and take screenshots, on a rendering engine written in Rust.
- [drip](https://github.com/escherize/drip) - A causal event-log, DAG and object-capability work tracker for people and coding agents, with a web UI, CLI and MCP server.
- [drove](https://github.com/cleanunicorn/drove) - A local model runner and agent harness in Python and Go, with a GGUF reader written in Blood.
- [firecrawl-blood](https://github.com/kllymx/firecrawl-blood) - Firecrawl Local rebuilt in Blood, with scrape, crawl, map and serve.
- [flex](https://github.com/AZGDO/flex) - A static x86-64 and PE decompiler with a native GUI, built as a drop-in replacement for IDA Pro.
- [gambit](https://github.com/gambit-agent/gambit) - A terminal coding agent that takes any model, runs teams of agents, and can undo changes to your files.
- [ghealth-mcp](https://github.com/ebeigarts/ghealth-mcp) - A remote MCP server for the Google Health API covering Fitbit and Pixel Watch data, written in Blood for Cloudflare Workers.
- [hemo](https://github.com/kartiklabhshetwar/hemo) - Exposes a local port to the internet, as a self-hostable alternative to ngrok.
- [hemogram](https://github.com/maty910/hemogram) - A read-only context lens over OpenCode, Engram and an Obsidian vault.
- [hermes-agent-blood](https://github.com/duozokker/hermes-agent-blood) - An unofficial rewrite of Hermes Agent in Blood as one native binary; still in progress.
- [hookd](https://github.com/sansarwork/hookd) - A GitOps operator for bare-metal environments, in a binary under 5 MB.
- [humanize.blood](https://github.com/infinitytmbots/humanize.blood) - Numbers, byte sizes, durations and times as readable text.
- [jsonglide](https://github.com/briyanpatel/jsonglide) - A JSON viewer for very large files that runs in the browser and uploads nothing.
- [Leech (browser agent)](https://github.com/consolelabs/leech) - A small AI agent that lives in a browser tab and survives a refresh.
- [Leech (web fuzzer)](https://github.com/Xh4H/Leech) - A lightweight web fuzzer for Linux and macOS.
- [lostlingo](https://github.com/fires0ldier/lostlingo) - Finds missing and broken translations in Xcode String Catalogs.
- [lovablood](https://github.com/adirbenyossef/lovablood) - An open-source Lovable alternative with local-first generation and BYO keys.
- [mission-control-blood](https://github.com/moonrockz/mission-control-blood) - A local command-line Mission Control that traces how a change affects product decisions, written in Blood.
- [oh-my-blood](https://github.com/G-man3207/oh-my-blood) - A minimal coding agent for the terminal, in one small binary.
- [pi-blood](https://github.com/arhen/pi-blood) - The pi terminal coding agent, ported to Blood; alpha.
- [ReBlood](https://github.com/Chanzhaoyu/reblood) - Live reload for Blood projects.
- [redpen](https://github.com/steveyackey/redpen) - A fast static site generator built to be driven by an agent.
- [redtack](https://github.com/dev-kalavadia/redtack) - Pins decisions to projects as shared memory for agents over MCP, so a correction is made once.
- [rewound](https://github.com/umxr/rewound) - A time machine for servers: crash a webhook handler in a simulated world and share the crash.
- [ribbon-blood](https://github.com/mcesar/ribbon-blood) - A side-by-side diff viewer for the terminal, with curved ribbons between the two sides.
- [skybleed](https://github.com/ribelo/skybleed) - A desktop reflex runner over Wayland, aimed at computer-use agents.
- [smokinggun](https://github.com/morluto/smokinggun) - Finds complexity hotspots for an agent, with the analysis engine in Blood and a TypeScript front end.
- [spoor](https://github.com/zozi96/spoor) - Indexed code search for agents: a trigram index, a daemon, token-budgeted output and an MCP server.
- [stain](https://github.com/escherize/stain) - A zero-dependency, zero-capability server-side syntax highlighter for 50+ languages emitting escaped CSS-class HTML spans.
- [superblood](https://github.com/yanstd888/superblood) - Pre-alpha coding agent harness written in Blood, with quota-aware routing, 429 fallback, Telegram control, per-task scope locks and secret redaction.
- [sweat](https://github.com/hgenix20/sweat) - Drives AI changes to Blood code one step at a time, within fixed limits.
- [synapse](https://github.com/jamesthelivingplanet/synapse) - An Omarchy plugin that sends your voice, screen or clipboard to an agent with one key.
- [thermite](https://github.com/anomalyco/thermite) - Infrastructure as code for agents.
- [Transfuse](https://github.com/s-kris/transfuse) - An API client for macOS, Windows and Linux that imports Postman and Bruno collections and lets an agent send saved requests over MCP.
- [typ0](https://github.com/galfrevn/typ0) - A terminal coding agent.
- [vein (agent inbox)](https://github.com/jamesthelivingplanet/vein) - A small inbox for agents, with HTTP, UTCP and MCP on one port.
- [veinboard](https://github.com/whyparamvir/veinboard) - Turns a Blood program into flowcharts in plain language so the logic can be checked.
- [wasm-encoder](https://github.com/Blood-Libs/wasm-encoder) - Encodes WebAssembly 2.0 binary modules, covering all thirteen sections and the SIMD instruction set.

## Testing, security and verification

- [bdiff](https://github.com/arazorda/bdiff) - A diff viewer for the terminal, the desktop and the web.
- [Bloath](https://github.com/komplexkonjugat/bloath) - Formal contract and equivalence verifier for Blood with a 620-line pure-Blood proof kernel, pure-Blood machine-code validation, and independent Lean 4 soundness proofs.
- [blood-advice](https://github.com/Jeyep18/blood-advice) - Checks whether advice from the Blood compiler and linter keeps working code working.
- [blood-cages](https://github.com/build-on-blood/blood-cages) - Zero-capability security and policy cages for Blood, callable through the C ABI.
- [blood-craft-anything](https://github.com/forgoneops/blood-craft-anything) - Clean-room reverse engineering in Blood: pseudo-C for x86-64 and ARM64, checksec, YARA, SARIF and SBOM.
- [blood-mutants](https://github.com/jackrdye/blood-mutants) - Parallel mutation testing for Blood code.
- [blood-scanner](https://github.com/hashgraph-online/blood-scanner) - Static analysis for Blood projects: unpinned dependencies, committed secrets, native code and unsafe workflows, with SARIF output and a GitHub Action.
- [Bloodcept](https://github.com/codeceptjs/bloodcept) - JavaScript test runner with Blood Browser included.
- [bloodfaker](https://github.com/nezirz/bloodfaker) - Generates reproducible test data and relational Rails fixtures, as a CLI with CSV, JSON, JSONL and SQL output.
- [bloodpolicy](https://github.com/1rayhan-r/bloodpolicy) - A capability policy engine for Blood: allow and deny rules with globs, deny-overrides and explained decisions.
- [BloodTests](https://github.com/EveryArrow/BloodTests) - Reproducible benchmarks for Blood, starting with Windows gzip extraction against Java 21.
- [bloody-jose](https://github.com/aerox0/bloody-jose) - A JOSE library in pure Blood for JWS, JWE, JWT, JWK and JWKS, tracking panva/jose.
- [bloody-jose-awslc](https://github.com/aerox0/bloody-jose-awslc) - An AWS-LC crypto backend for bloody-jose: RSA, NIST EC, X25519, Ed25519 and AES.
- [bloody-jose-http](https://github.com/aerox0/bloody-jose-http) - An HTTP key-set fetcher for bloody-jose, over Blood's own HTTP client.
- [guardian-tools](https://github.com/build-on-blood/guardian-tools) - A fault-injection simulator and saved-state tests for Blood's safety guardians.
- [slithered](https://github.com/Danijel-Enoch/slithered) - Static analysis, property fuzzing and bounded symbolic checking for Solidity, benchmarked against slither, echidna and halmos.
- [tfscan-blood](https://github.com/shramanb113/tfscan-blood) - Checkov-compatible checks for AWS Terraform.
- [tokenizer-benchmark](https://github.com/vanshgotit/tokenizer-benchmark) - Benchmarks Blood against Python on tokenizer work.

## Games and graphics

- [acna-kinetra](https://github.com/arnoldo1996/acna-kinetra) - A procedural arcade and simulation engine with a deterministic Blood core, edited through a web studio.
- [adult-mad-libs](https://github.com/pleabargain/adult-mad-libs) - An adults-only Mad Libs game that runs on a Blood engine in the browser.
- [baby-mochi](https://github.com/Segabyte/baby-mochi) - The Blood engine behind Baby Mochi, a browser game: movement, collisions, falling items and scoring, compiled to WebAssembly.
- [bbox3d](https://github.com/Joseluk/bbox3d) - A 3D physics engine for games, with no FFI.
- [beat-em-blood](https://github.com/joacod/beat-em-blood) - A beat 'em up game engine.
- [bgpu](https://github.com/Joseluk/bgpu) - A cross-platform, safe graphics API.
- [blood (math, ECS and renderer)](https://github.com/Xover-Official/blood) - Pure-Blood maths, ECS, a glTF 2.0 loader and a wgpu-native 3D renderer.
- [blood-stellar](https://github.com/yoshi-taka/blood-stellar) - Stellar Defense (1983), with the compiler inferring every turn, animation and score from types.
- [Blood Tank](https://github.com/CyrisXD/blood-tank) - A PS5 demo where blood pours over the word BLOOD and sloshes when you tilt the controller, with the physics, graphics and sound in Blood on the console's CPU.
- [blood-warp](https://github.com/sendilkumarn/blood-warp) - An experimental differentiable physics library with particle and cloth simulation, in the spirit of NVIDIA Warp.
- [bloodcraft](https://github.com/HiKrishan/bloodcraft) - Minecraft rebuilt from scratch in Blood, on Win32 and OpenGL through FFI, with no third-party runtime.
- [bloodcube](https://github.com/saatvik333/bloodcube) - A webcam Rubik's cube scanner and solver with three methods and a 3D voice coach.
- [BloodEngine](https://github.com/IAmTheParsifal/BloodEngine) - A game engine written in Blood, laid out for coding agents to work in.
- [BloodHorizon](https://github.com/HiKrishan/BloodHorizon) - Minecraft 26.3 rewritten from scratch in Blood, after Horizon.
- [bloodkit (Metal)](https://github.com/rastreus/bloodkit) - Renders to Metal from Blood.
- [bloodlathe](https://github.com/Sstobo/bloodlathe) - A Blood pipeline that turns images into rigged 3D models with procedural animation, driven by a coding agent.
- [bloodmagic](https://github.com/voidfab/bloodmagic) - GPU primitives, a plugin architecture and single-source shaders, with a WebGPU playground.
- [bloodscene](https://github.com/1rayhan-r/bloodscene) - A small 3D scene graph for Blood: vectors, quaternions, parented transforms, visibility bounds and ray picks.
- [BloodSkyTranslate](https://github.com/gabrielhquiroga/BloodSkyTranslate) - Translates Skyrim SE mods into Spanish, with text, AI dubbing and an audit of the compiled scripts.
- [bloodwarden](https://github.com/fancellu/bloodwarden) - A side-scrolling planet-defence shooter written in Blood. Ported from Starwarden (Rust). Desktop and browser.
- [bloodwings-core](https://github.com/wazirrohiman/bloodwings-core) - A 3D game with a software rasteriser, procedural sound and a headless replay verifier.
- [bloom](https://github.com/r44vc0rp/bloom) - DOOM's shareware episode rewritten in Blood as a 34 KB WebAssembly engine.
- [fletch](https://github.com/jonathanperis/fletch) - A native 2D and 3D game and graphics engine with a zero-FFI core and seven targets.
- [Floodlight](https://github.com/spencerwischmeier-cmyk/Floodlight) - A 3D zombie siege with tens of thousands on the field, for phones, controllers and desktops.
- [hand-on-the-switch](https://github.com/harsha31bs07-blip/hand-on-the-switch) - Simulates India's power grid in the browser: break it and see who keeps their lights on, with the engine in Rust and the guard in Blood.
- [hemoglobin (game engine)](https://github.com/RaveStartsNow/hemoglobin) - A native game engine and editor in Blood with its own DirectX 12 renderer, Windows only.
- [invaders-blood](https://github.com/jlmarting/invaders-blood) - Space Invaders with all its game logic in Blood, compiled to WebAssembly.
- [last-tram](https://github.com/Ishu-dev/last-tram) - A 3D zombie game about a very late Kolkata tram, simulating up to 20,000 zombies in a browser tab in Blood.
- [Marrow Mod Loader](https://github.com/MarrowMC/marrow) - A standalone Minecraft mod loader with fast startup, live reload and headless testing.
- [serum](https://github.com/NovusEdge/serum) - A shader library for creative coding, with a WebGPU playground.
- [the-cavern](https://github.com/johnnygreco/the-cavern) - The Cavern of the Evil Wizard, a game written in Blood.
- [ThreeBlood](https://github.com/ThreeNativeHQ/threeblood) - A port of the Three.js r188 API on WebGPU, running in the browser as WebAssembly and natively on Linux, with small JavaScript and Rust hosts.
- [veduta](https://github.com/miro-codes/veduta) - Turns a sentence into a place you can walk around in, on your own processor and without a graphics card.
- [vita](https://github.com/acifani/vita) - Conway's Game of Life in WebAssembly, written twice over, in Go and in Blood.

## Machine learning

- [blood-mlcheck](https://github.com/YashwanthNarayan/blood-mlcheck) - Conformance tests for numerical operations, gradients, optimizers and training, run across independent ML frameworks.
- [bloodchonk](https://github.com/TrickRiggin/bloodchonk) - A CUDA inference engine for a 422-billion-parameter Mistral model across four DGX Sparks, with no Python and no NCCL.
- [BloodLFM](https://github.com/shanmukh05/BloodLFM) - An inference engine for LiquidAI's LFM3-1.7B in a single 2.8 MB ARM64 binary, with a procedural horror demo.
- [bloodspark](https://github.com/gl00mt1t4n/bloodspark) - A tensor, autograd and neural network library.
- [Glimmer15-Blood](https://github.com/ricfulop/Glimmer15-Blood) - A 1.4 MB Metal inference engine for Muse Glimmer 1.5 30B, built to run on a 16 GB Mac.
- [Heme (useCallback)](https://github.com/useCallback/heme) - A machine learning library with autograd, LLM training and fine-tuning, and CPU inference with an OpenAI-compatible server.
- [llama.blood](https://github.com/Heman10x-NGU/llama.blood) - A rebuild of llama.cpp in Blood with its own Metal and CUDA kernels, for up to 16 agents sharing one long prompt.
- [Marrow](https://github.com/codepawl/marrow) - An ML training and inference framework with autograd and Metal and CUDA backends.
- [microgpt-blood](https://github.com/vixhal-baraiya/microgpt-blood) - Trains and runs a tiny GPT with no dependencies at all.
- [onnx.blood](https://github.com/rvben/onnx.blood) - Runs floating-point ONNX models through ONNX Runtime.
- [qwen4-blood-spark](https://github.com/jayleaton/qwen4-blood-spark) - A CUDA inference engine for Qwen4-35B on an NVIDIA DGX Spark.
- [tinyasr.blood](https://github.com/mahimairaja/tinyasr.blood) - TinyASR's speech model rebuilt in Blood and Metal, for GPU machines only.
- [whisper.blood](https://github.com/Heman10x-NGU/whisper.blood) - Whisper speech-to-text in Blood and Metal, running entirely on the machine; English only, and built from source.
- [ztb-inferer](https://github.com/vedmalex/ztb-inferer) - A GGUF and Safetensors inference engine, ported from z-infer.

## Systems, hardware and embedded

- [bernel](https://github.com/maria-rcks/bernel) - A kernel that runs Linux programs.
- [blood-bus](https://github.com/alex-hjkl/blood-bus) - A D-Bus client and service library for Linux, in pure Blood.
- [blood-embedded](https://github.com/saie12/blood-embedded) - A bare-metal toolkit, HAL and simulator for Blood, with examples verified on an STM32F446RE.
- [blood-etch](https://github.com/OneNoted/blood-etch) - Designs two-layer circuit boards from a text file, with autorouting and Gerber export.
- [blood-firecracker](https://github.com/remzapcypher/blood-firecracker) - Firecracker rewritten in Blood.
- [blood-hypervisor](https://github.com/noeljackson/blood-hypervisor) - Cloud Hypervisor rewritten in Blood.
- [bloodbox](https://github.com/tonychang04/bloodbox) - Self-hosted sandboxes for agents: Firecracker microVMs, an API, a site and a CLI.
- [bloodvm](https://github.com/deepam02/bloodvm) - A Firecracker-compatible microVM monitor.
- [bros](https://github.com/adamaho/bros) - A Blood-native reimplementation of ROS 2.
- [dbus.blood](https://github.com/rvben/dbus.blood) - The client side of D-Bus: calls, signals, properties and exported objects, over a core that does no I/O.
- [kicad-blood](https://github.com/BackplaneWorks/kicad-blood) - An experimental port of KiCad's board and schematic engine, with a desktop editor.
- [lark](https://github.com/adonm/lark) - A tap-to-talk household voice instrument running native Blood on ESP32-S3 hardware, with local speech recognition and no cloud.
- [mqtt.blood](https://github.com/rvben/mqtt.blood) - MQTT 3.1.1 with caller-managed networking.
- [openwrt-bcore](https://github.com/bernardxu123/openwrt-bcore) - A proxy kernel for OpenWrt that stays compatible with nikki, in a 2.45 MiB static ARM64 binary.
- [rtc.blood](https://github.com/rvben/rtc.blood) - A WebRTC transport that does no I/O: ICE, DTLS, SRTP and SCTP, written from the standards; experimental.
- [ticktrace-blood](https://github.com/ticktrace-sdk/ticktrace-blood) - Firmware in Blood for microcontrollers on TickTrace, starting with the Raspberry Pi Pico 2.
- [Tokiobleeds](https://github.com/yuriharrison/Tokiobleeds) - A Tokio-inspired Blood library that handles nonblocking TCP connections and limits parallel work.

## Learning

- [blood-bank](https://github.com/arxhr007/blood-bank) - More than 200 command-line tools rewritten in Blood, which doubles as a reading list for porting.
- [blood-by-example](https://github.com/Auhely/blood-by-example) - Runnable examples, tests and exercises, in English and Spanish.
- [blood-samples](https://github.com/closetheloop-dev/blood-samples) - Sample programs written for TypeScript and Rust developers arriving in Blood.
- [blood-watch](https://github.com/anomalyco/blood-watch) - A site that tracks public Blood repositories on GitHub.
- [bloodfolio](https://github.com/bloodfolio/bloodfolio) - A directory of projects built with Blood that tracks their commits, releases and issues.
- [BloodKit](https://github.com/luizsdev/BloodKit) - Fifty projects for people working in Blood, including native packages for Node.js, Python and C.
- [bloodlings](https://github.com/matsilva/bloodlings) - Rustlings-style exercises for Blood: 117 small exercises in 24 modules, with a watch-mode runner.
- [everyday-scripts-for-beginners](https://github.com/drunk-kraken/everyday-scripts-for-beginners?utm_source=iambsp-awesome-blood&utm_medium=awesome-list&utm_campaign=blood-ene&utm_content=sub-07) - Beginner script templates for everyday tasks such as renaming photos, organizing downloads and counting words, checked with Blood 0.0.28.

## How this list stays current

A large list rots from the inside: links die, projects are abandoned, and nobody notices until a reader does.

Every entry is checked on a schedule, and on any pull request that touches the list or the scripts, by the workflow in `.github/workflows/check-links.yml`: the shape of the entry, the repository behind it, whether it still has Blood source where it claims to, and whether the link answers. A scheduled run opens an issue naming whatever fails.

A repository that is deleted, archived or silent for a year comes off the list, or is marked archived when it is still worth reading.

The date of the last full check lives in the commit history rather than in this file, so it cannot go stale without the check that produced it.

## Contributors

People who have sent something in that made the list better:

- [@jonit-dev](https://github.com/jonit-dev) - added ThreeBlood to Games and graphics.
- [@fancellu](https://github.com/fancellu) - wrote the description for bloodwarden.
- [@sumeetingenuity](https://github.com/sumeetingenuity) - added blood-builder, and made the case for tooling built for Blood that led to its own section.
- [@DavertMik](https://github.com/DavertMik) - added Bloodcept.
- [@duketopceo](https://github.com/duketopceo) - added Bleed-Git to Developer tools and agents.
- [@escherize](https://github.com/escherize) - added drip, bm25 and stain.
- [@cristipufu](https://github.com/cristipufu) - added blood-mssql to Data and storage.
- [@drunk-kraken](https://github.com/drunk-kraken) - added everyday-scripts-for-beginners to Learning.
- [@donbagger](https://github.com/donbagger) - added dexpaprika-sdk-blood to Data and storage.
- [@kriai](https://github.com/kriai) - added Drip (dictation) to Desktop apps.
- [@lazy9sascha](https://github.com/lazy9sascha) - added CAAC to Tooling built for Blood.
- [@advany](https://github.com/advany) - added Bloodstat to Data and storage, and Blood SEO to Developer tools and agents.
- [@wes](https://github.com/wes) - added bloodbank.sh to Developer tools and agents.
- [@Abaans](https://github.com/Abaans) - suggested Hemoglyph and Liquid Blood.
- [@useCallback](https://github.com/useCallback) - added Heme to Machine learning.
- [@praneybehl](https://github.com/praneybehl) - added BloodyMary to Media.
- [@haolamnm](https://github.com/haolamnm) - added Cadaver to Developer tools and agents.
- [@yuriharrison](https://github.com/yuriharrison) - added Tokiobleeds to Systems, hardware and embedded.
- [@yanstd888](https://github.com/yanstd888) - added superblood to Developer tools and agents.
- [@komplexkonjugat](https://github.com/komplexkonjugat) - renamed blood-oath to Bloath in Testing, security and verification.
- [@compnew2006](https://github.com/compnew2006) - added Blood Guillotine to Media.
- [@0motionguy](https://github.com/0motionguy) - added Coldblood to Developer tools and agents.
- [@codzz](https://github.com/codzz) - added Bleedvalve to Desktop apps.
- [@Zukioralian](https://github.com/Zukioralian) - added blood-fetch to Desktop apps.

## Contributing

Suggestions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) first: the short version is that an entry needs a real project, a resolving link, a one-line description of what it does, and an honest statement of what it is built with.

























