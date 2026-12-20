# Project Goal
These scripts are designed to block ads on the website Twitch.tv. They work, currently, for the most part. Twitch is constantly evolving in how it injects ads, though, so with the project having been abandoned 10 months ago and no more updates being planned, I'd like us to see what we can do to update and continue the code for the scripts in the "vaft" directory there in the repo.

- Original Repo Source:  https://github.com/pixeltris/TwitchAdSolutions/
- Script locations within the repo:  https://github.com/pixeltris/TwitchAdSolutions/tree/master/vaft
### uBlock Origin Original Config Line
- userResourcesLocation https://raw.githubusercontent.com/pixeltris/TwitchAdSolutions/master/vaft/vaft-ublock-origin.js

## What this is

`vaft` ("Video Ad-Free Twitch") hooks Twitch's HLS worker fetch, detects ad segments in the `.m3u8` playlists, and transparently serves a clean backup stream (fetched with alternate `playerType` access tokens) in place of the ad-broken one. Upstream, when no clean backup is available it fell back to stripping ad segments — a fallback that in practice yields a black screen for the whole ad duration (see [The black-screen "stripping" bug](#the-black-screen-stripping-bug)). By default (`LeakAdsInsteadOfBlackScreen = false`) the clean backup plays untouched during ads; only when every backup comes back ad-laden does vaft fall back to stripping ad segments (black screen for the ad). Setting `LeakAdsInsteadOfBlackScreen = true` leaks the ads instead of stripping: playback continues, banner reads `(leaking)`. Since 37.3.0, ad-laden backups are no longer discarded outright: `MergeAdSegmentsWithBackups` (ported from [Purple Adblocker](https://github.com/arthurbolsoni/Purple-adblock), Apache-2.0 — see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)) replaces their ad segments with the backup's own live segments, so playback can continue even when every backup is ad-laden.

Two variants live in this directory (nearly identical, ~1100 lines each):

| File | Use with |
|---|---|
| `vaft.user.js` | A userscript manager (Violentmonkey, Tampermonkey) |
| `vaft-ublock-origin.js` | uBlock Origin "My filters" / user resources |

Upstream history: the repo was archived **2026-03-05** ("no longer interested in Twitch"); the last change to `vaft.user.js` was **2026-02-28** ("Fix vaft streams starting in a paused state when opened in a new tab #492"). Script version is `37.3.0` locally (upstream `37.0.0`; internal conflict guard is the `tm29` variant).

## Installation

> **Do not combine Twitch-specific ad blockers** (vaft + Purple ADB + TTV LOL PRO etc.) — they fight each other. Pick one. Upstream's own recommendation list favors proxies (TTV LOL PRO) over these scripts; vaft is the "alternative" tier.

### Option A — userscript manager (recommended)

1. Install a userscript manager: [Violentmonkey](https://violentmonkey.github.io/), [Tampermonkey](https://www.tampermonkey.net/), or [Userscripts](https://apps.apple.com/us/app/userscripts/id1463298887) (iOS). Greasemonkey does **not** work with these scripts.
2. Open `vaft.user.js` (e.g. drag it into the browser) — the manager should prompt to install it. Or use the manager's "add script" and paste the file contents.
3. **Chrome (MV3) only:** enable user scripts — `chrome://extensions` → vaft/Tampermonkey/Violentmonkey **Details** → toggle **Allow user scripts** on.
4. Open Twitch and hard-refresh a stream. Verify in the developer console: you should see `hookWorkerFetch (vaft)` at document start. If the console shows `skipping vaft as there's another script active`, another Twitch ad blocker is loaded — remove it.

The userscript's `@updateURL`/`@downloadURL` point at this repo's raw files, so installed copies auto-update from here. Note: as of 37.2.3 the script is branded **vaft (Immaridel)** (`@name`/`@namespace` changed from the abandoned TwitchAdSolutions ones), so Tampermonkey/Violentmonkey treat an existing old-named install as a *different* script — uninstall the old one, then install from this repo's `vaft.user.js`.

### Option B — uBlock Origin

1. uBO Dashboard → **My filters** → add:
   ```
   twitch.tv##+js(twitch-videoad)
   ```
2. uBO Dashboard → **Settings** → enable **I am an advanced user**, click the cog (advanced settings), set `userResourcesLocation` from `unset` to the script URL. To use a local copy:
   ```
   userResourcesLocation file:///C:/git/userscripts/vaft/vaft-ublock-origin.js
   ```
   (any URL works — raw GitHub, a self-hosted https URL, or a local file path; space-separate multiple entries).
3. Restart the browser or toggle the uBO extension off/on so it loads the resource.
4. Verify as in Option A (`hookWorkerFetch (vaft)` in console on a Twitch stream).

Caveats from upstream: the uBO injection has [randomly stopped applying for unknown reasons (#200)](https://github.com/pixeltris/TwitchAdSolutions/issues/200) — prefer the userscript variant. For security, upstream recommends a permalink URL (no auto-update) if you use the hosted script. To uninstall: remove the filter, set `userResourcesLocation` back to `unset`.

### Verifying it works

Start a stream during an ad break: the top-left banner should read `Blocking ads (embed)` (clean backup serving) or `Blocking ads` (ads leaked, playback continues). `Blocking ads (stripping)` only appears with `LeakAdsInsteadOfBlackScreen = false` — the old strip-to-black behavior, which stalls players (see [The black-screen "stripping" bug](#the-black-screen-stripping-bug)). The console will show `vaft:` warnings explaining why each backup fetch failed.

### Known limitations (upstream `issues.md`)

- Streams sometimes appear **offline when ads occur** ([#477](https://github.com/pixeltris/TwitchAdSolutions/issues/477), cause unknown upstream).
- Long-standing **freezing / buffering / repeating segments / audio desync** around ads (multiple m3u8s confusing the player); the script's auto pause/play "buffering fix" mitigates it. Tunables: `PlayerBuffering*` options in `declareOptions` (vaft.user.js:50).
- Long **black screen** when the player reloads entering/leaving ads on slow systems.
- **No `m.twitch.tv` (mobile web) support** and no plans upstream.
- HEVC (2K/4K) streams: player reloads on HEVC→non-HEVC switch; `SkipPlayerReloadOnHevc` trades this for error #4000/#3000 on some systems.

## The black-screen "stripping" bug

**Symptom (reported for both variants):** during an ad break the banner reads `Blocking ads (stripping)` and the player shows a black screen for the entire ad duration.

**Mechanism:** when vaft detects an ad playlist it tries to fetch a clean backup stream (alternate `playerType` access tokens). If every backup attempt fails, there is nothing clean to serve, so it strips the ad segments out of the *only* playlist it has — leaving the player nothing to play. Upstream maintainers confirmed the server side fights back: backup `playerType`s are subject to the same ad checks / A-B testing as the main player ([#506](https://github.com/pixeltris/TwitchAdSolutions/issues/506), [#481](https://github.com/pixeltris/TwitchAdSolutions/issues/481), [#478](https://github.com/pixeltris/TwitchAdSolutions/issues/478)), so "the backup is always clean" cannot be assumed. Two flavors:

1. **All backups come back ad-laden** — every candidate playlist still contains `stitched` ad segments, so stripping removes everything.
2. **All backup fetches fail** (403/404/network) — previously swallowed by empty `catch (err) {}` blocks: no console output at all, then the original (ad) playlist gets stripped → black screen.

**What this fork changed** (`@version` 37.2.2):

- `vaft:` `console.warn` diagnostics on every backup-failure path (GQL `errors` response, non-200 token, non-200 usher, both fetch `catch`es) — flavor 2 is now visible in the console instead of silent.
- `hookFetch` captures Twitch's own `Client-ID` and persisted-query `sha256Hash` from live GQL traffic and self-heals the hardcoded values (`UpdateClientId` / `UpdateGQLQueryHash`) — guards against rotation of either secret. (The hardcoded pair was verified working server-side on 2026-12-19: usher v2 + embed → HTTP 200, zero `stitched` in the media playlist.)
- Fixed `stripAdSegments` to actually write rewritten lines back (`lines[i] = line;`) — the tracking-URL rewrite was dead code before.
- New `LeakAdsInsteadOfBlackScreen` option (default `false`): when enabled, a playlist that still contains the `stitched` ad marker is served as-is — ads play instead of a black screen.
- Backup search no longer serializes token/usher round trips per player type at ad time (the ~15 s midroll freeze): backup encodings are warmed in the background during clean playback (`BackupEncodingsWarmInterval`, 90 s) and any still-missing ones are fetched in parallel before the search starts. Each ad-laden backup is now logged (`vaft: Backup <type> still contains ads, trying the next player type`).
- Fixed a regression from the warm-cache change above (`@version` 37.2.1): the three new backup helpers (`fetchBackupEncodings`, `fetchBackupEncodingsIfMissing`, `warmBackupEncodings`) were defined in the main script but missing from the hooked-worker script template, so every m3u8 fetch threw `ReferenceError` inside `processM3U8` and its promise never settled — the player hung on every playlist request (black screen, no autoplay, spinner, then Twitch Error #2000). They are now injected into the worker, and a `processM3U8` failure rejects the fetch instead of hanging it.
- Added a one-time `vaft vNN loaded` console log so the loaded copy can be identified in the browser console, and bumped the conflict-guard version so a fresh copy always supersedes older ones (`@version` 37.2.2).
- Renamed the project from the abandoned upstream's "TwitchAdSolutions" to **vaft (Immaridel)**: `@name`/`@namespace` repointed, the conflict-guard global renamed `window.twitchAdSolutionsVersion` → `window.immaridelVersion` (so an old-named copy no longer suppresses this one — uninstall it), and an attribution comment citing the original repo added to both variants (`@version` 37.2.3).
- **Playback now continues through ads** (reported regression: preroll/midroll ads paused playback with the banner reading "Blocking midroll ads (stripping)"): the blank MP4 stubs used for stripped segments stall players that can't play them (notably HEVC streams, whose ad segments are blanked wholesale even when a clean backup exists). `LeakAdsInsteadOfBlackScreen` now defaults to `true` and the leak gate is unconditional — a clean backup serves untouched (higher resolution when the backup ladder offers it), ad playlists leak with the banner up, and no blank stubs are ever generated. Set the option back to `false` for the old strip-to-black behavior (`@version` 37.2.4).
- Hardening pass (`@version` 37.2.5): the ad-segment probe fetch in `processM3U8` gets a `.catch()` (was an unhandled promise rejection on network failures); the `localStorage.setItem` volume/mute/quality writes in the hook-failure fallback are each guarded so a throwing write (e.g. Firefox `SecurityError` on opaque origins) can't skip the quality restore; the ad banner now reads "(leaking)" instead of "(stripping)" when ads are played through, matching actual behavior.
- Fixed a 37.2.7 regression that broke every ad break (`@version` 37.2.8): `haveAdTags` latched `streamInfo.IsShowingAd`, which made the ad-end branch (`else if (streamInfo.IsShowingAd)`) unreachable — after the first detected ad the script never left ad mode: no player reload at ad end, stripping state never reset, banner stuck, and the player kept consuming blank stubs until it crashed (Error #2000, ~15–20 s into playback). Restored 37.2.3 semantics (no latch) plus the ad-end state resets (`IsStrippingAdSegments`, `NumStrippedAdSegments`, `IsUsingModifiedM3U8`, `LastPlayerReload`). Also removed the `allowLeakingBackup` gate, which skipped the entire backup search when `LeakAdsInsteadOfBlackScreen = true`, so clean backups were never served in leak mode.
- **Backup merge instead of backup rejection** (`@version` 37.3.0): when a backup playlist still contains ads, vaft now replaces each ad segment with that backup's own live segments instead of discarding the backup (`MergeAdSegmentsWithBackups`, ported from [Purple Adblocker](https://github.com/arthurbolsoni/Purple-adblock), Apache-2.0 © Arthur Bolsoni — see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)). Segment matching prefers Twitch live-sequence numbers, falling back to program-date-time proximity; candidates whose init section differs from the main playlist's are never used. A fully merged backup is adopted immediately; a partial merge is kept as a last resort when no clean backup is found. This targets the black screens on heavy-midroll channels (mst3k/rifftrax-style) where every backup comes back ad-laden.

**Still open:** flavor 1 (all backups ad-laden) is mitigated client-side since 37.3.0 (`MergeAdSegmentsWithBackups` replaces ad segments with the backup's own live segments), but it is still not locally reproducible for testing: `window.simulateAds()` cannot fabricate `stitched` playlists.

## Proposed changes

Goals: **reliable** (works as Twitch evolves, no player breakage), **efficient** (fewer requests, less CPU), **capable** (live *and* VOD, tunable). Ordered by impact.

### 1. Fix the playback breakage (reliability — highest priority)

The root cause of freezing/buffering/desync is that during ads the player is forced to consume **multiple different m3u8 files** (main playlist → backup playlist → stripped playlist). The current mitigation is reactive: `monitorPlayerBuffering()` (vaft.user.js:766) polls every 600 ms and fires pause/play or a player reload after `PlayerBufferingSameStateCount` stuck frames.

Two mitigations for this area already landed in this fork — diagnostics + the `LeakAdsInsteadOfBlackScreen` escape hatch, see [The black-screen "stripping" bug](#the-black-screen-stripping-bug); the ideas below are still open.

- **Make the backup stream the single source during ads.** Once a clean backup m3u8 is found for a channel, pin it for the whole ad break (already partially done via `ActiveBackupPlayerType`) instead of re-evaluating per playlist request; never hand the player a stripped playlist *and* a backup in the same break.
- **Replace the polling heuristic with event-driven recovery.** React to the player's `bufferingchanged`/error states directly where available; keep the poll only as a fallback. Reduce `PlayerBufferingDelay` CPU churn and eliminate false triggers during genuine buffering.
- **Fix #477 (stream appears offline during ads).** Upstream never found the cause; instrument `StreamInfos` state transitions and correlate with Twitch's GQL `PlaybackAccessToken` responses to find what flips the channel offline.

### 2. Self-heal against Twitch changes (reliability)

The script hardcodes values Twitch can rotate at will:

- Persisted GQL query hash `ed230aa1…` (vaft.user.js:697, `getAccessToken`) and the shared `ClientID` — when Twitch changes these, backup-stream fetching dies silently. **Done in this fork:** `hookFetch` captures Twitch's own `Client-ID` and persisted-query `sha256Hash` from live GQL traffic and self-heals the hardcoded values at runtime (`UpdateClientId` / `UpdateGQLQueryHash`; the hardcoded pair was verified server-side 2026-12-19, kept as fallback), and the swallowed `catch (err) {}` blocks now emit `vaft:` console warnings. Still open: also extract from page state / JS bundles as a second source.
- `AdSignifier = 'stitched'` is the only ad-detection signal; cross-check against GQL ad-segment markers so a marker change degrades gracefully (stripping mode) instead of leaking ads. *(open)*

### 3. VOD support (capability)

Currently live-only: `getAccessToken` hardcodes `isLive: true, isVod: false` (vaft.user.js:697) and the buffering monitor only acts when `content.type === 'live'` (vaft.user.js:766). VODs carry preroll/midroll ads through the same HLS pipeline, so:

- Detect VOD playback (`content.type === 'vod'`, parse the vodID from the URL) and request tokens with `isVod: true`.
- Reuse the same backup/strip machinery on VOD encodings playlists; midroll detection already keys off `"MIDROLL"` tags.

### 4. Reduce request churn (efficiency)

- Backup fetch does up to 3 player types × 2 passes × (token + encodings + playlist) requests per ad break. **Cache the clean encodings playlist + playback token per channel/playerType with a TTL** (token expiry is ~seconds-to-minutes; encodings change only on stream restart — the script already detects dead encodings via a probe fetch, vaft.user.js:299).
- The preroll ad `.ts` fetch (one per m3u8 response, vaft.user.js:553) exists to keep Twitch's ad cache warm; keep it but coalesce with the strip logic so it doesn't double-request.
- Post-reload "minimal requests" window (vaft.user.js:577) is a band-aid for the same churn — fixing #1 above makes it unnecessary.

### 5. Maintainability (housekeeping)

- **Single source of truth.** The two files are byte-for-byte twins except for the uBO wrapper (`twitch-videoad.js text/javascript` first line + hostname check). Generate one from the other via a tiny build step (or keep only the userscript and a 3-line loader for uBO) so fixes can't drift.
- Options in `declareOptions` are compile-time constants; expose the `PlayerBuffering*`/`AlwaysReloadPlayerOnAd`/`SkipPlayerReloadOnHevc` knobs as a small localStorage-backed settings UI (or at minimum documented one-line edits) — upstream's issues.md is essentially a manual tuning guide.
- Add regression coverage around `window.simulateAds()` / `window.allSegmentsAreAdSegments()` (vaft.user.js:1186) — they exist but nothing exercises them; a headless harness could assert "no ad segment reaches the player" across fake-ad scenarios before each release.

### Explicitly out of scope (unless asked)

- `m.twitch.tv` mobile-web support (upstream declined; separate codebase path).
- Low-latency HLS (`.m3u8` partial segments) — worth investigating later since Twitch rolls LL-HLS out to more users; the worker-hook approach should still apply.