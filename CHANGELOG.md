# Changelog

All notable changes to this profile repo are documented here. The format is
based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
project adheres to [Date Versioning](https://datevers.ing) since v26.10.23 (`YY.MM.DD`, the UTC release date, with `-1`, `-2`… for later releases the same day); earlier releases used [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## v26.12.14

### Changed

- **The Stux.Group brands are in Stux.Group's new order**, as on stux.group and services.stux.group: Stuxedo,
  Stux.Dev, Stux.Games, Stux.Music, StuxAPIs, Stux.Design, Stux.Digital, Stux.Cloud.

## v26.11.29

### Added

- **A Fluxer line under My Projects:** Fluxer.Music, Setup.Fluxer.Now, Fluxer.Life, Fluxer.Dad and Fluxer.How
  (coming soon, so not linked yet).

## v26.11.15

### Changed

- **A `test` → `staging` → `main` workflow.** Work and releases happen on `test`; changes go live in two steps,
  through pull requests: `test` → `staging`, then `staging` → `main`. Nothing is pushed to `staging` or `main`
  directly, and GitHub protects both branches. CONTRIBUTING.md has a new "Branches and going live" section, and the
  README's Versioning section says how releases move.
- **`commit.sh` and `commit.bat` refuse to run on `staging` or `main`**, since releases are made on `test`. After
  tagging, they print the push command and the two `gh pr create` commands for going live; they used to say to push
  `main`.
- **CI also runs on `staging` and `test`**, and on pull requests into `staging`, so those pull requests get the same
  checks as the ones into `main`.

## v26.11.10

### Added

- **The StuxieDev banner** across the top of the profile: the name, the slogan, the avatar art and the pixel bi kat,
  with stuxie.dev's glow and bouncing logo, animated (`assets/banner.gif`), the same banner as on Discord, Fluxer and
  Bluesky

## v26.11.06

### Added

- MyAnimeList in "Jellyfin plugins", StuxieDev Projects and StuxieDev Links in "On the web", and git-scripts and the CU Classification Calculator in "Tools", matching the projects on stuxie.dev
- YouTube and X badges in "My Socials", matching the socials on stuxie.dev
- Rust, Godot, CSS, Svelte, Node.js, Docker, nginx and Linux in "Languages & Tools", matching stuxie.dev

### Changed

- "More..." under "My Projects" links to stuxie.dev/portfolio; the old `#portfolio-section` anchor no longer exists
- CI checks the version with `tests/version.sh`, the same checks as a local release, instead of its own looser pattern

## v26.10.23

### Added

- `tests/version.sh`, which checks that `VERSION.md` is a valid Date Version, a real calendar date not in the future, and the same as the newest entry in this changelog

### Changed

- Switched from Semantic Versioning to [Date Versioning](https://datevers.ing): releases are numbered by their UTC release date as `YY.MM.DD`, with `-1`, `-2`… for later releases the same day. This release follows v1.6.2
- `commit.sh` and `commit.bat` refuse a `VERSION.md` that isn't a valid Date Version or is dated in the future (UTC), and warn when it's dated before today
- `README.md` and `CONTRIBUTING.md` describe Date Versioning and the release steps
- The CI version check accepts Date Versions (`YY.MM.DD`, `YY.MM.DD-N`)

## v1.6.2

### Changed

- The logos and icons in the Markdown docs (README and the like) follow GitHub's light or dark theme, using each brand's `logo-light`/`logo-dark` and `icon-light`/`icon-dark` files

## v1.6.1

### Changed
- SNAIRK replaces Sm.lol in "Featured Projects", with its icon and tagline. Sm.lol isn't a StuxieDev project. SNAIRK is no longer repeated under "My Projects", matching how the other featured projects are listed only once.

## v1.6.0

### Added
- Stux.Digital, Stux.Design and Stux.Games in "My Organisations", each with its icon, tagline and stats card.
- The three Jellyfin plugins (AnimeThemes, Trakt, YouTube Sync), SNAIRK and StuxieDev Status in "My Projects".

### Changed
- "My Organisations" now leads with Stux.Group across the full width, followed by its brands in the same order as the stux.group website (Stuxedo, Stux.Dev, Stux.Cloud, StuxAPIs, Stux.Music, Stux.Digital, Stux.Design, Stux.Games), then Ream.st, TWRAR, TS4RLS and TIGHC.
- "My Projects" is grouped into Jellyfin plugins, On the web and Tools, instead of one line.

### Fixed
- The daily.dev card linked to `daily.dev/StuxieDev`, which is a 404. It now links to `app.daily.dev/stuxiedev`.

## v1.5.0

### Added
- GitHub Actions CI (`.github/workflows/ci.yml`) checking the key repo files exist, workflow YAML is valid, and `VERSION.md` has a matching `CHANGELOG.md` release heading.
- Release workflow (`.github/workflows/release.yml`) that publishes a GitHub Release when a `vX.Y.Z` tag is pushed, with notes taken from the matching `CHANGELOG.md` section.

## v1.4.1

### Changed
- The StuxieDev Website tagline in "Featured Projects" changed from "Always Developing!" to the fuller "Websites, Games & Apps, Always Developing!", in line with the RoboStux and Sm.lol taglines.

## v1.4.0

### Added
- "Featured Projects" section above "My Projects": the StuxieDev Website (stuxie.dev), RoboStux, and Sm.lol, each with its icon and tagline, laid out like the "My Organisations" grid.

### Removed
- Sm.lol and RoboStux removed from the "My Projects" list, now that they're featured.
- Stux.Group, Stuxedo, StuxAPIs, and Ream.st removed from "My Projects", since they're already listed under "My Organisations". Gaymer.Social / Gaymer.Coffee removed as well.

## v1.3.0

### Added
- "My Projects" now includes StuxieDev Archives (archives.stuxie.dev, now live) and Fix Blank Steam Icons, plus a link below the list to [projects.stuxie.dev](https://projects.stuxie.dev), the full index of StuxieDev projects.
- PowerShell added to the "Languages & Tools" skill icons, which Fix Blank Steam Icons is partly written in.

## v1.2.0

### Added
- "My Organisations" grid now includes TWRAR, TS4RLS, and TIGHC, each with their real org icon and a tagline pulled from the org's own GitHub description, plus a `stats.svg` embed matching the pattern used for every other org in the grid. The previous single `colspan="2"` Stux.Dev row is now paired with TWRAR to keep the grid a clean 2-column layout.

## v1.1.9

### Changed
- "My Organisations" grid's Ream.st subtitle changed from "Multi Stream Viewer Provider. All Channels._ One Screen." to Ream.st's actual slogan, "One Viewer, One Provider, Multiple Streams!"

## v1.1.8

### Added
- `README.md`'s "My Organisations" grid gained three rows for the orgs built out this session: Stux.Cloud, Stux.Music, and Stux.Dev, each with its icon, slogan, and activity metrics widget, matching the existing Stux.Group/Stuxedo/StuxAPIs/Ream.st rows.

## v1.1.7

### Fixed
- `CONTRIBUTING.md`'s StuxieDev logo URL still pointed at the old `media.stuxie.dev/global/logo.png` host — corrected to `https://global.media.stuxie.dev/logo.png`
- `README.md`'s own avatar and "Built & Maintained by StuxieDev" footer credit now use the hosted `https://global.media.stuxie.dev/icon.png` icon instead of the live GitHub avatar shorthand (`github.com/StuxieDev.png`), including inside the `wsrv.nl` resize-proxy URL
- `README.md`'s "My Organisations" grid avatars swapped from live GitHub org avatars to each org's own hosted icon: Stux.Group → `https://global.media.stux.group/icon.png`, Stuxedo → `https://global.media.stuxedo.com/icon.png`, StuxAPIs → `https://global.media.stuxapis.net/icon.png`, Ream.st → `https://global.media.ream.st/icon.png`

## v1.1.6

### Fixed
- `Generate Devcards` workflow's `devcard` and `devcard-dark` jobs both committed
  to the same `devcard` branch in parallel, racing on its HEAD sha and failing
  with a 409 whichever job committed second — serialized `devcard-dark` after
  `devcard`

## v1.1.5

### Changed
- `CONTRIBUTING.md`'s general contact address changed from `contact@stuxie.dev` to `hello@stuxie.dev`, matching the convention used across other StuxieDev/Stux.Group repos

## v1.1.4

### Changed
- Footer's attribution line reformatted to match Automater's standard StuxieDev footer (icon + link) - no footer existed here before

## v1.1.3

### Changed
- Website badge color changed from dark grey (`24292F`) to purple (`6B00A2`)
- "Languages & Tools" now uses a single [skillicons.dev](https://skillicons.dev) icon strip instead of individual shields.io badges

## v1.1.2

### Fixed
- Org stats SVGs in "My Organisations" render via `<foreignObject>` with no `viewBox`, so forcing `width="400"` on the `<img>` (their native size is 480px) made Chromium-based renderers clip the card content instead of scaling it, leaving it looking left-shoved rather than centered — set to their native `width="480"` instead

## v1.1.1

### Fixed
- Org stats images in "My Organisations" weren't actually centered — `<td align="center">` isn't reliably honored by GitHub's renderer; each cell's content is now wrapped in `<div align="center">` (the pattern already proven to work elsewhere in this README) instead

## v1.1.0

### Added
- "Languages & Tools" section with badges for the languages/tools actually used across my repos (Python, PHP, JavaScript, TypeScript, Go, C#, C++, Java, Vue.js, HTML5, Bash, Git, Discord.py)

### Changed
- Website buttons now point to `stuxie.dev` instead of the `stux.ie` short link
- Website badges no longer do a live online/offline check — replaced with a static badge
- "My Organisations" table is now centered and forced to full width, matching the rest of the page

## v1.0.1

### Fixed
- LinkedIn badge missing its icon — shields.io's built-in `linkedin` logo slug
  doesn't render, so it's now embedded as a base64 SVG data URI instead

## v1.0.0

### Added
- `VERSION.md` and `CHANGELOG.md` to track releases
- `commit.sh`/`commit.bat` to commit and tag releases from `VERSION.md`
