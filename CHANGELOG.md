# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.5.0] - 2026-12-07

### Added

- The web version starts on free ROMs that play everything: **Free: Tank Wars ROMs**, the default ROM profile, starts the assembly version, the BASIC version and the disk at once, with no ROM file of your own. The set is NCode Group's C64 ROMs from [NCodeGroup/c64-roms](https://github.com/NCodeGroup/c64-roms), release v0.1.0: a KERNAL, Commodore 64 BASIC V2 ported from Microsoft's MIT-licensed BASIC for the 6502, a character set and a 1541 DOS that reads disks, all under the MIT License, vendored in `vendor/tank-wars-roms/`, pinned by SHA-256 and served with their licence and notices at `tank-wars-roms/` ([ADR-1016](docs/decisions/1016-the-site-takes-its-default-roms-from-c64-roms-releases-pinned-by-sha-256.md)).
- `node tools/site-try.mjs` plays the built site in a headless browser: it checks that the emulator takes the four ROMs, and that the assembly version, the BASIC version and the disk start ([ADR-1016](docs/decisions/1016-the-site-takes-its-default-roms-from-c64-roms-releases-pinned-by-sha-256.md)).
- `node tools/vendor.mjs fetch <download folder>` downloads one folder of pinned downloads alone, such as `vendor/tank-wars-roms`.

### Changed

- **Free: MEGA65 Open ROMs** is a choice in the ROM panel instead of the default. A visitor who was on it without replacing a slot moves to **Free: Tank Wars ROMs** on the next visit, once; one who replaced a slot or chose **Your own ROMs** stays where they were ([ADR-1016](docs/decisions/1016-the-site-takes-its-default-roms-from-c64-roms-releases-pinned-by-sha-256.md)).
- The page starts a disk by typing `LOAD"*",8`, waiting until the program is in memory and typing `RUN`, on any ROMs ([ADR-1016](docs/decisions/1016-the-site-takes-its-default-roms-from-c64-roms-releases-pinned-by-sha-256.md)).

## [1.4.0] - 2026-12-06

### Added

- The web version's ROM panel offers ROM profiles, each naming a ROM for the emulator's KERNAL, BASIC, character set and 1541 drive slots, and says which programs the chosen profile plays: **Free: MEGA65 Open ROMs**, the default, plays the assembly version, and **Your own ROMs** plays every program once its four slots hold your own files ([#51](https://github.com/polewskm/c64-tank-wars/issues/51), [ADR-1015](docs/decisions/1015-the-web-versions-page-offers-rom-profiles-and-any-slot-takes-the-visitors-own-rom.md)).
- In any profile, any slot takes a ROM file of your own, which stays in your browser, kept for that profile, and goes only to the emulator; the panel marks each replaced slot, puts the profile's own ROM back with one click, offers each program whose slots are all filled, and warns when only one of KERNAL and BASIC is replaced ([#51](https://github.com/polewskm/c64-tank-wars/issues/51), [ADR-1015](docs/decisions/1015-the-web-versions-page-offers-rom-profiles-and-any-slot-takes-the-visitors-own-rom.md)).

### Changed

- The four Commodore ROM files given to the web version's earlier ROM fields become the slots of its **Your own ROMs** profile on the next visit, which plays the BASIC version and the disk with them ([#51](https://github.com/polewskm/c64-tank-wars/issues/51), [ADR-1015](docs/decisions/1015-the-web-versions-page-offers-rom-profiles-and-any-slot-takes-the-visitors-own-rom.md)).

## [1.3.1] - 2026-12-05

### Added

- A weekly workflow compares the commits the vendored emulator (vc64web) and Open ROMs are pinned at with their upstreams' newest commits, keeps one open issue, labeled `vendor-update`, while either has moved, and closes it once both are current; `node tools/vendor-updates.mjs check` makes the same comparison locally ([#29](https://github.com/polewskm/c64-tank-wars/issues/29), [ADR-1007](docs/decisions/1007-the-web-version-embeds-vc64web-vendored-at-a-pinned-commit.md), [ADR-1008](docs/decisions/1008-open-roms-boot-the-web-version-and-commodore-roms-come-from-the-visitor.md)).
- CI uploads each run's web version as the `c64-tank-wars-site` artifact, beside the programs and disk in `c64-tank-wars`, so a reviewer can try a pull request's page in a browser before it merges: download it into a clone's empty `artifacts/site/` and run `node tools/serve.mjs`, as [CONTRIBUTING.md](CONTRIBUTING.md) says ([#34](https://github.com/polewskm/c64-tank-wars/issues/34)).
- The weekly vendor-updates workflow also watches NCode Brand: while NCodeGroup/brand has a release at least three days old that is newer than the one `vendor/brand/brand.lock.json` pins, the `vendor-update` issue names it and says how to take it, and `node tools/vendor-updates.mjs check` prints the same comparison ([#36](https://github.com/polewskm/c64-tank-wars/issues/36), [ADR-1012](docs/decisions/1012-the-web-versions-page-is-typescript-react-and-mui-themed-with-ncode-brand.md)).

### Changed

- The README's Play It section says how to play each release in VICE, from the disk on any C64, on the C64 Ultimate from a USB stick, on the project's site, and in the web emulators C64 Online and VirtualC64 Web, with a link that opens the assembly version in VirtualC64 Web, and a table of where each way was tried and what started. The design answers which web emulators a release can link, and the journal tells the Play anywhere epic's story ([#27](https://github.com/polewskm/c64-tank-wars/issues/27)).
- [AGENTS.md](AGENTS.md) says that `web/` holds the page every version shares, built with pnpm, that `vendor/` changes only through `node tools/vendor.mjs fetch` and NCode Brand's `vendor-brand.mjs`, never by hand except each folder's `README.md`, and that the site's emulator page changes only through `EMULATOR_PAGE_CHANGES` in `tools/site-build.mjs` ([#35](https://github.com/polewskm/c64-tank-wars/issues/35), [ADR-1011](docs/decisions/1011-the-sites-vc64web-page-stays-on-the-site-and-the-games-page-takes-the-visitors-roms.md), [ADR-1012](docs/decisions/1012-the-web-versions-page-is-typescript-react-and-mui-themed-with-ncode-brand.md)).

### Fixed

- [CONTRIBUTING.md](CONTRIBUTING.md)'s VICE command autostarts `artifacts/v1/tankwars.d64`, the disk `./build/build.ps1` builds for the `src/v1` folder, and the list says the build writes each version folder to `artifacts/<folder>/` ([#32](https://github.com/polewskm/c64-tank-wars/issues/32)).
- On a phone, the web version shows the C64's screen with its touch joystick and Fire button without scrolling, upright or turned: on a touch screen the page's header holds only the title and the line under it, and once the emulator plays, and again when the phone turns, the page scrolls the screen and the controls into view ([#39](https://github.com/polewskm/c64-tank-wars/issues/39)).
- Without a touch screen, the web version sizes the C64's screen to fit the window below the page's header, so all of it shows without scrolling, never narrower than the C64's own 320 pixels ([#39](https://github.com/polewskm/c64-tank-wars/issues/39)).

## [1.3.0] - 2026-12-05

### Added

- Each release publishes the web version to GitHub Pages at <https://c64.ncode.io/>: the newest version plays at the root and each version folder on a page of its own, such as `/v1/`, with its programs and disk beside it for web emulators on other sites to load, and the release's notes link its version's page. The Publish the web version workflow rebuilds the site from the newest release after each release, and Run workflow publishes it again for a release's tag ([#25](https://github.com/polewskm/c64-tank-wars/issues/25), [ADR-1009](docs/decisions/1009-github-pages-serves-every-version-folder-rebuilt-at-each-release.md), [ADR-1013](docs/decisions/1013-the-site-is-served-at-the-root-of-its-custom-domain.md)).
- The web version plays with a gamepad and on a touch screen. Every gamepad the browser reads steers the current player through joystick port 2: the left stick or the d-pad turns the barrel and sets the power, and A, B, X, Y, the shoulder buttons and the triggers fire. On a touch screen, the page shows a joystick and a Fire button below the C64's screen when the phone is upright and either side of it when it is turned, and the screen fits either way. The page's controls list names the keys, the gamepad and the touch controls ([#24](https://github.com/polewskm/c64-tank-wars/issues/24), [ADR-1014](docs/decisions/1014-the-page-steers-joystick-port-2-from-its-own-gamepad-and-touch-controls.md)).

## [1.2.0] - 2026-12-05

### Added

- The web version: `./build/build.ps1` builds a page into `artifacts/site/` that plays the game in vc64web, a C64 emulator in the browser, with a page for each version folder and the newest at the root, and `node tools/serve.mjs` serves it locally. The assembly version starts at once on the MEGA65 project's Open ROMs; the BASIC version and the disk start once you give the page your own Commodore ROM files, which stay in your browser. The PC's cursor keys, RETURN and SPACE play the game ([#23](https://github.com/polewskm/c64-tank-wars/issues/23), [ADR-1007](docs/decisions/1007-the-web-version-embeds-vc64web-vendored-at-a-pinned-commit.md), [ADR-1008](docs/decisions/1008-open-roms-boot-the-web-version-and-commodore-roms-come-from-the-visitor.md), [ADR-1011](docs/decisions/1011-the-sites-vc64web-page-stays-on-the-site-and-the-games-page-takes-the-visitors-roms.md)).
- The web version's page is written in TypeScript with React and Material UI and styled with NCode Brand's Instrument, light or dark as your system is set, with public-domain photos of the Commodore 64 and the 1541 drive and the game's title in C64 Pro Mono; its About area credits the licences, the photos and the fonts. Every address on the site is relative, so it is served at the root of any domain ([#23](https://github.com/polewskm/c64-tank-wars/issues/23), [ADR-1012](docs/decisions/1012-the-web-versions-page-is-typescript-react-and-mui-themed-with-ncode-brand.md), [ADR-1013](docs/decisions/1013-the-site-is-served-at-the-root-of-its-custom-domain.md)).

### Security

- The web version loads nothing from another site: the site's copy of vc64web's page leaves out its analytics script and its redirect to another site, and stops loading when another site's page frames or opens it ([#23](https://github.com/polewskm/c64-tank-wars/issues/23), [ADR-1011](docs/decisions/1011-the-sites-vc64web-page-stays-on-the-site-and-the-games-page-takes-the-visitors-roms.md)).
- The page builds only from packages pinned in `web/pnpm-lock.yaml`, each at least three days old, with no package's install script run, and from NCode Brand files whose release's build provenance is verified before they are taken ([#23](https://github.com/polewskm/c64-tank-wars/issues/23), [ADR-1012](docs/decisions/1012-the-web-versions-page-is-typescript-react-and-mui-themed-with-ncode-brand.md)).

## [1.1.0] - 2026-12-05

### Added

- Decision records for playing anywhere: the web version embeds vc64web ([ADR-1007](docs/decisions/1007-the-web-version-embeds-vc64web-vendored-at-a-pinned-commit.md)), boots the MEGA65 Open ROMs and takes Commodore's ROMs only from the visitor ([ADR-1008](docs/decisions/1008-open-roms-boot-the-web-version-and-commodore-roms-come-from-the-visitor.md)), is published on GitHub Pages at a URL for each version folder ([ADR-1009](docs/decisions/1009-github-pages-serves-every-version-folder-rebuilt-at-each-release.md)), and each disk starts with a BASIC V2 menu ([ADR-1010](docs/decisions/1010-each-disk-starts-with-a-basic-v2-menu-from-its-version-folder.md)); the design lists them as D7 to D10 ([#21](https://github.com/polewskm/c64-tank-wars/issues/21)).
- Each disk starts with a menu, [src/v1/menu/menu.bas](src/v1/menu/menu.bas): `LOAD"*",8` and `RUN`, or an emulator's autostart, show the title, the version and the disk's two programs, assembly and BASIC. Up and down on a joystick in either port or the cursor keys move its marker, and fire, RETURN or SPACE load and run the pick. It needs Commodore's ROMs ([#22](https://github.com/polewskm/c64-tank-wars/issues/22), [ADR-1010](docs/decisions/1010-each-disk-starts-with-a-basic-v2-menu-from-its-version-folder.md)).

### Changed

- Autostarting a release's disk, such as with `x64sc -autostart`, shows its menu instead of starting the assembly version; `LOAD"TANK WARS",8,1` still loads that version directly ([#22](https://github.com/polewskm/c64-tank-wars/issues/22)).

### Fixed

- A release's notes link each file at the release's tag, so their links work on the release page ([#19](https://github.com/polewskm/c64-tank-wars/issues/19)).

## [1.0.0] - 2026-12-05

### Added

- The duel on flat ground, in [BASIC V2](src/v1/basic/tankwars.bas) and [6502 assembly](src/v1/asm/tankwars.asm): two players take turns setting the barrel's angle (0–180) and the shot's power (0–100), and the shell flies under gravity; hitting the other tank wins, and fire starts a new game. A joystick in either port or the cursor keys aim, and the fire button, RETURN or SPACE fire. Both run on a stock PAL or NTSC C64.
- [src/](src/README.md) keeps every version of the game, one folder per major version, starting with [v1](src/v1/README.md).
- `./build/build.ps1` builds each iteration's `tankwars.prg`, `tankwars-basic.prg` and disk `tankwars.d64` into `artifacts/<folder>/` with 64tass and the project's Node.js tokenizer and disk writer; `./build/test.ps1` tests them.
- Each release carries `tankwars-<tag>.prg`, `tankwars-basic-<tag>.prg` and `tankwars-<tag>.d64`, built by CI from its tag, out of the folder that holds its version.
