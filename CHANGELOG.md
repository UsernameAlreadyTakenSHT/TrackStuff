## v0.2.0 — 2026-12-02

A maintenance release: the libraries the app is built with, brought up to date; no new feature.

- Updated libraries: Android Gradle plugin 9.5.3, Kotlin 2.5.0, KSP 2.3.14, Gradle 9.9.3, Compose BOM 2026.11.01, Activity 1.13.0, Core 1.19.1, Lifecycle 2.11.1, Navigation 3 1.2.2, Room 2.8.5, DataStore 1.3.0, OkHttp 5.5.1, Retrofit 3.0.0, kotlinx.coroutines 1.11.0, kotlinx.serialization 1.13.0, Commons Compress 1.28.0, AndroidX Test 1.7.0 / JUnit 1.3.0 / Espresso 3.7.0.
- Now compiled against API 37.1; nothing changes on the phone.

## v0.1.12 — 2026-11-20

Fixes from a full review of the code; no new feature.

### Trakt / Simkl sync
- **No more duplicated plays on Trakt after reconnecting or importing a backup.** The first sync of a title after connecting the account or importing a library used to send its whole history again. Now the more advanced side is kept and only the difference is sent; when Trakt is ahead, the local title follows Trakt.
- Finishing a show sends only the episodes that were left; going back from "Completed" to "Watching" adds nothing.
- A sync no longer reshuffles "Continue watching" and "History": a title is only touched when its status or position really changes.
- A removed title no longer comes back when something else changed on Trakt before the sync.
- Removals respect the Trakt rate limit, and the "Sync" button of Settings runs to the end when you leave the screen.

### Library data
- **The library can no longer be wiped by a missing migration**: the destructive fallback is gone from the library database (it stays on the re-downloadable IMDb / omdb.org datasets).
- Updates made at the same time no longer overwrite each other (a "+1" tapped during a sync could be lost).
- The Android backup includes the write-ahead files of the database, so a restored library is up to date.
- Import: episode lists are fetched again right away, and titles known only to omdb.org are not added twice.
- Titles imported by a first sync keep being completed (poster, description) after the app was killed in the middle.

### Other fixes
- New seasons arrive on their own; a season that fails to load no longer leaves a partial episode list.
- On a network Android has not validated, the cache answers first and the network is still tried.
- The TVDB sign-in is renewed after a refusal and when the key changes.
- A shared IMDb / TMDB link opens one page, not one more at every rotation.
- Search: no "was cancelled" message when typing fast.
- Settings: a key pasted just before leaving the screen is saved; exporting over a longer file no longer leaves a corrupt JSON.
- No white flash at start-up in dark mode.

Library database unchanged (version 12). Install over 0.1.11 (same signing key).

## v0.1.11 — 2026-09-19

- **Offline Discover, complete this time.** The cards use thumbnails while the prefetch only stored the page posters, so titles never scrolled to stayed grey offline. The automatic prefetch now caches the thumbnails of every title of every row on Wi-Fi (the first 20 per row on mobile data) plus the pages of the first titles; "Cache Discover" caches thumbnails, pages and posters of everything.
- **Welcome dialog on first launch** with an empty library: import the library and settings files of an earlier install from Settings → Backup, or set the API keys. Shown once.
- **About block in Settings**: installed version and build, a link to the GitHub releases page (the one Obtainium watches), credits.

Install over 0.1.10 (same signing key). Coming from 0.1.9 or earlier: see the 0.1.10 notes (new application id — export, install, import).

## v0.1.10 — 2026-09-19

### New application id — read before installing
The package is now `io.github.usernamealreadytakensht.trackstuff` (was `com.example.trackstuff`). Android sees it as a **new app**: it installs next to 0.1.9 and starts empty.
1. In 0.1.9: Settings → Backup → **Export** the library and the settings (two JSON files).
2. Install 0.1.10, then Settings → Backup → **Import** both files.
3. Uninstall the old TrackStuff; re-download the IMDb / omdb.org datasets if you use them; in Obtainium, add the repository again.

### Fixes
- **Offline posters**: the Discover prefetch never actually stored the posters (responses were closed unread; OkHttp only caches a body while it is read). Fixed — "Cache Discover" and the automatic prefetch now keep the posters.
- **"Connected, no internet"** (Wi-Fi without uplink, no mobile signal, captive portal) counts as offline: the cache answers at once instead of every request timing out; timeouts shortened.

Same signing key. Debug keys are not embedded: set your API keys in Settings or import your settings file.

## v0.1.9 — 2026-09-19

- **Offline search**: full-text index on the IMDb and omdb.org datasets (titles and translated titles, every word as a prefix) — instant whatever the position of the word. Existing data is indexed by a migration in the background at the first start (a minute or two with the Full datasets), no re-import needed.
- **Trakt / Simkl sign-in**: the Trakt token is renewed a week before it expires, a 401 during a sync triggers one renewal and a retry, and a refused renewal (or a revoked Simkl token) disconnects the account with a "connect again in Settings" message instead of failing silently.
- **Landscape / tablets**: the tabs move to a rail on the left on wide screens.
- **Themed icon** (Android 13+): the film-frame holes are cut out so they stay visible when the icon is tinted.

IMDb and omdb.org databases 4 → 5 (migrations, no data loss). Install over 0.1.8 (same signing key). Debug keys are not embedded: set your API keys in Settings or import your settings file.

## v0.1.8 — 2026-09-18

- **Discover**: the automatic page prefetch really runs once every 12 h (the stamp is now stored, so a cold start no longer walks the ~200 cached pages with the "Caching pages…" line); the saved rows appear at once on start-up while the fresh load runs in the background; the pull-to-refresh indicator only shows for an explicit refresh.
- **Pages**: the Sources line names where the ratings and the credits came from (TMDB, TVDB, OMDb API, IMDb datasets, omdb.org), not only the poster and description.
- **Settings**: realistic duration for the Full IMDb import (5–10 min on a recent phone).

Library database 11 → 12 (migration, no data loss). Install over 0.1.7 (same signing key). Debug keys are not embedded: set your API keys in Settings or import your settings file.

## v0.1.7 — 2026-09-14

One thing, for people who want Discover to work with no network at all.

### Added
- **Settings → Cache → "Cache Discover"** caches the page and poster of every title of every TMDB and TVDB Discover row — about a thousand pages, ~150 MB the first time; pages already cached are not downloaded again. Progress line and Cancel; at most once an hour.

## v0.1.6 — 2026-09-14

A search that looked like an endless load, and the offline prefetch extended to mobile data.

### Fixed
- **Offline search scanned the alias tables.** With the Full datasets that is millions of rows, so the IMDb / omdb.org search took many seconds per keystroke and looked like it never finished. Aliases are now prefix-only (indexed); the fallback scan covers the title tables only.

### Changed
- **Discover prefetches on mobile data too**, 8 titles per row (20 on Wi-Fi), and a line under the chips shows the progress ("Caching pages for offline use… 46/214") — about a minute after a load.

## v0.1.5 — 2026-09-14

Offline mode, source chips in search, and a more compact title page.

### Added
- **Offline.** Discover rows are saved to a file and reused when a source is unreachable; on Wi-Fi the first 20 pages of every online row are prefetched (JSON + poster) so they open offline; a request that fails while the system reports connectivity falls back to the cached response.
- **Source chips in search** (Auto, TMDB, TVDB, IMDb, omdb.org): one database only, or the automatic cascade.
- **TVDB link on movies too**, the id looked up by IMDb id and stored.

### Changed
- **Compact title page**: poster as tall as the text column, ratings beside it, genres on their own line, Info section (country, seasons, episodes, age rating) above Credits, episode list folded behind the Progress row, one-line where-to-watch.

## v0.1.4 — 2026-09-13

Episode-level tracking, where-to-watch, shared links, and a batch of fixes and internals.

### Added
- **+1 on Continue watching cards**, **Next: SxEy** with episode title and air date, and an **Upcoming** row (next episode to air).
- **Episode lists on series pages** (TMDB, then TVDB, then OMDb API): season chips, tap an episode to set the position; folded behind the Progress row.
- **Where to watch in your region** (TMDB, data by JustWatch): streaming, free, rental, purchase; logos open JustWatch.
- **Library filter** (title, category) and **pull-to-refresh** (sync now); Discover pull-to-refresh.
- **Shared links**: IMDb, TMDB, Trakt and TVDB pages open the matching title — from the share sheet, or directly once "Open supported links" is enabled.
- **Discover, TMDB**: Upcoming (your region, re-releases filtered) and Top rated rows; series gain Top rated.

### Changed
- **Compact page**: ratings beside the poster, Info section (country, seasons, episodes, age rating), synopsis before credits.
- **Discover, TMDB**: Upcoming and Top rated replace In theaters.
- **Indigo theme**, blank strip above the tab bar removed, non-blocking start-up.
- **Library database 9 → 11** (migrations, no data loss).

### Fixed
- **Secrets (keys, tokens) are kept out of the Android cloud backup** and masked in debug logs.
- **Discover memo and rendering fixes**, TVDB thumbnails, indexed offline search, readable error messages, sync failures shown once.

### Removed
- **Rating and notes** on titles.

## v0.1.3 — 2026-09-13

Sync fixes — important before syncing with an existing Trakt / Simkl account — and a sturdier
import.

### Fixed
- **A first sync duplicated the whole watched history**: titles imported from a service were pushed straight back. They no longer are.
- **Pushes are deltas**: only the episodes watched since the last push; moving back un-marks the later episodes; back to Plan to watch clears the plays and returns the title to the watchlist. Verified against real Trakt and Simkl accounts.
- **Titles a service cannot resolve stay unsynced** instead of being deleted at the next pull; Simkl reconciliation no longer deletes titles that were pushed but never pulled; disconnecting a service forgets its sync state; no reconciliation on the first pull after connecting.
- **Library exports from 0.1.0 import again.**
- **Pages are never degraded by a refresh.**

### Changed
- **Imports are cancellable**, an interrupted dataset import is flagged (its data is not used until re-imported), and each step shows its own progress and ETA alongside the overall one.
- **Series creators from the IMDb datasets** now include the `created by` credit.

## v0.1.2 — 2026-09-12

Import progress you can read, and a few things verified on a real phone.

### Added
- **Dataset imports (IMDb, omdb.org) show the current step** with its percentage and ETA, plus an overall percentage and ETA for the whole import (download + parsing).

### Changed
- **IMDb series creators** are also read from the `created by` job (e.g. Breaking Bad); an update of already imported data is allowed once before the monthly limit.

### Fixed
- **A cancelled import goes back to idle** instead of showing an error.
- **Statuses verified on device**: movies are Plan to watch / Completed, series switch to Watching on the first episode marked.

## v0.1.1 — 2026-09-12

Three statuses instead of many, and a way to move to another phone without re-entering keys.

### Added
- **Settings export / import**: API keys, Trakt / Simkl credentials and sign-in tokens, preferences — set up another phone without re-entering keys or re-pairing.
- **A sync that failed offline is retried** automatically when the network comes back.

### Changed
- **Statuses reduced to Plan to watch / Watching / Completed.** Watching follows the progress (first episode marked); movies are planned or completed. Existing libraries are migrated.

## v0.1.0 — 2026-09-12

First release.

### Added
- **Track movies, series, documentaries and anime** from TMDB, TVDB, OMDb API and the IMDb / omdb.org datasets, with Trakt and Simkl sync.

