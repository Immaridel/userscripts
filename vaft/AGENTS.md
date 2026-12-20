# AGENTS.md — vaft (Twitch ad-blocking scripts)

Context for future edits. Verified against HEAD `c52a470` (repo root `C:/git/userscripts`; history imported from the old repo `C:/git/scripts`, branch `vaft`).

**Browser target: Firefox only.** Since Google's release of Manifest V3 — which all but killed plugin capabilities in Chrome, Chromium, and Edge — all testing and use of this script should be focused on Firefox.

## What this is

Fork of pixeltris/TwitchAdSolutions `vaft` — blocks Twitch ads by rewriting m3u8 playlists.

| File | Role | Notes |
|---|---|---|
| `vaft.user.js` | Tampermonkey userscript, 1198 lines | `@version 37.2.4` at L4 |
| `vaft-ublock-origin.js` | uBlock Origin resource file, 1187 lines | line 1 is `twitch-videoad.js text/javascript` (NOT JS); no `@version` |
| `README.md` | User-facing docs + "What this fork changed" changelog | update on behavior changes |
| `AGENTS.md` | This file | |

## Twin rule (critical)

Every code edit MUST be mirrored into BOTH script files, then verified:

1. TM syntax: `node --check vaft.user.js`
2. uBO syntax: `tail -n +2 vaft-ublock-origin.js > .tmp.js && node --check .tmp.js` (line 1 isn't JS; delete `.tmp.js` after)
3. Twin parity: CRLF-stripped diff of the two files must show ONLY the expected deltas: the TM userscript header block (L1–13) vs uBO's single line 1, and uBO's IIFE hostname guard (`if (/(^|\.)twitch\.tv$/.test(document.location.hostname) === false ) { return; }`).
4. CRLF: `file` must report "with CRLF line terminators" for all files. The `edit` tool preserves CRLF; never rewrite whole files with LF-only tools.

Version bumps: `@version` only in `vaft.user.js` L4 (+ README refs). Internal `ourImmaridelVersion = 28` / `window.immaridelVersion` (TM L17, uBO L6) is the conflict guard — separate from `@version`; bump only when intentionally retiring an installed copy (the guard skips when an active copy's version is `>=`, so injecting a new copy while an older one is active in the same page context will self-skip — remove the old copy first for live tests).

## Architecture map (`vaft.user.js` anchors; uBO twin is ~11 lines earlier)

- L24 `scope.AdSignifier = 'stitched'` — ad marker in m3u8 text.
- L26 `scope.GQLQueryHash = 'ed230aa…'` — pinned persisted-queries hash for `PlaybackAccessToken`; refreshed at runtime via `UpdateGQLQueryHash` (~L1036). If stale, token fetches fail and the E5 warning prints the GQL `errors` JSON.
- L27 `scope.BackupPlayerTypes = ['embed', 'popout', 'autoplay']` — embed/popout serve Source quality; autoplay serves 360p. (`picture-by-picture-CACHED` is commented out.)
- L33 `scope.FallbackPlayerType = 'embed'`.
- L34 `scope.BackupEncodingsWarmInterval = 90000` (0 disables warming).
- L60 `scope.LeakAdsInsteadOfBlackScreen = false` — escape hatch: play the ads instead of stripping to black when no clean backup exists.
- L314 `LastBackupWarmTime: 0` — streamInfo field for the warm throttle.
- L471 `fetchBackupEncodings(streamInfo, playerType, realFetch)` + siblings `fetchBackupEncodingsIfMissing`, `warmBackupEncodings`.
- L516 `processM3U8(url, textStr, realFetch)` — the hot path.
- L579 `prefetchedBackupTypes` — F2 parallel prefetch set, built just before the outer `for (let playerTypeIndex = startIndex; …)` backup loop.
- L647 `LeakAdsInsteadOfBlackScreen` accept-if branch.
- Other tunables: `PlayerReloadMinimalRequestsTime=1500` (L39), `SimulatedAdsDepth=0` (L49, `simulateAds(depth)` test hook rejecting the first `depth-1` playerTypes), `PlayerBufferingDelay=600`, `PlayerBufferingSameStateCount=3`, `PlayerBufferingMinRepeatDelay=8000`.

Flow: Twitch web worker fetches m3u8 → postMessage bridge → main-thread `processM3U8` → if the playlist contains `stitched`, walk backup playerTypes (GQL token → usher encodings URL → media playlist → clean check) → serve the cleaned playlist. **Any `await` inside the backup loop directly delays the playlist response** — that is what a "stall" is.

Caching semantics: usher *encoding masters* are stable for hours → safe to warm/prefetch into `streamInfo.BackupEncodingsM3U8Cache[playerType]` (an object keyed by type string — enumerate with `types.filter(t => !!cache[t])`, NOT `.filter(Boolean)`). *Media playlists rotate* → never warm them.

## Backup-encodings warm/prefetch (F1–F3, shipped in 37.2.0)

Why: a ~15 s midroll freeze. Root cause was the serial per-playerType token+usher round trips inside `processM3U8` when `embed`/`popout` are server-side dirty (Twitch A/B test; issues #506/#481/#478) — each dirty type burned round trips before `autoplay` (360p) was reached. uBO's 2–4 s gap was the same code where `embed` happened to be clean.

- **F1** — during ad-free playback, `warmBackupEncodings` refills empty cache slots in the background (interval-guarded; `LastBackupWarmTime` stamped synchronously before the first `await` to prevent stampede). Trigger fires right after the `haveAdTags` check.
- **F2** — before the backup loop, all missing encodings are fetched via `Promise.all(fetchBackupEncodingsIfMissing(...))` (skipped when `isDoingMinimalRequests`); prefetched types count as fresh (`isFreshM3u8` seeded from the prefetch set) so a dirty prefetched type isn't refetched inline.
- **F3** — dirty backups are logged: `vaft: Backup <type> still contains ads, trying the next player type`.
- `fetchBackupEncodings` never rejects (catches everything → `return null` + `console.warn`); that makes `Promise.all` in warm/prefetch safe.
- `-CACHED` suffix handling: GQL queries use `playerType.replace('-CACHED', '')`; usher URLs and warnings use the full type.
- Usher URL shape: `https://usher.ttvnw.net/api/(v2/)channel/hls/<channel>.m3u8` + `allow_source=true&allow_audio_only=true&allow_spectre=true&allow_persistent_tokens=false&fast_bread=true&player_backend=mediaplayer&playerType=<type>`, with `sig`/`token` searchParams; Client-ID `kimne78kx3ncx6brgo4mv6wki5h1ko`.

## Known limits (do not "fix" in code)

- If `embed`+`popout` are server-side dirty on an account, `autoplay` (360p) is the only clean option — no client fix changes the resolution. `LeakAdsInsteadOfBlackScreen` is the user-facing escape hatch.
- Black screen (same issues): no clean backup → only strippable content remains.
- The 15 s → 2–4 s gain is partly theoretical; confirm with a live Tampermonkey midroll test (watch for F3 lines to see which types are dirty).

## Testing recipes

- Unit-test real code without a browser: slice `vaft.user.js` between markers (e.g. `indexOf('    async function fetchBackupEncodings(')` … `indexOf('    async function processM3U8(')`), inject via `new Function('getAccessToken','V2API','BackupPlayerTypes','BackupEncodingsWarmInterval', extracted + '; return {…}')`; mock fetches as `{ status, json: async () => body, text: async () => body }`. Restore mock state between cases.
- Live GQL token: `VAL=$(printf '%s' "$(jq -r '.data.streamPlaybackAccessToken.value' gql.json)" | jq -sRr @uri)` — **no trailing newline** (a trailing `%0A` causes 403 `nauth_sig_invalid`).
- Never commit test artifacts (`gql.json`, `val.txt`, `sig.txt`, `usher.json`, `enc.txt`, `master*.txt`, …) — several contain access-token material.

## Environment & workflow

- cwd `C:/git/userscripts/vaft`; repo root `C:/git/userscripts` (`git show HEAD:./vaft.user.js` works from cwd). Windows; `$TMPDIR` unset → use local temp files (`.tmp.js`) and delete them after. Prefer `curl`; `node` is available.
- Never compose `edit` find-texts from memory — re-read first; line anchors go stale after any edit. Split large edits across calls.
- Commits go through the eval `commit` namespace (`d = await commit.draft(); await d.only(<globs>); await d.commit(subject, body)`), never raw `git add`/`git commit`. Unrecorded lines (user's own edits) are never preselected — check `show(path)` and `take` deliberately before excluding them.
- Fork history: E1–E8 fixes (`@version` 37.1.0), F1–F3 stall fix (37.2.0). Behavior changes bump `@version` + add a README changelog bullet.

## Open items

- User live Tampermonkey re-test of a real midroll (confirm stall reduction; F3 logs reveal dirty backup types per account).