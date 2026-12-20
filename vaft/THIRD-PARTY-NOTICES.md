# Third-party notices

## Purple Adblocker

`vaft.user.js` 37.3.0 includes `readM3u8Segments`, `mapsOfM3u8Lines`, `nearestM3u8Segment`,
`liveBaseOfM3u8Lines`, and `mergeAdSegments` — an ad-segment backup merge (`MergeAdSegmentsWithBackups`)
adapted from [Purple Adblocker](https://github.com/arthurbolsoni/Purple-adblock)
(`serviceWorker/src/modules/player/{segments,sequence,m3u8}.ts`).

- Copyright (c) Arthur Bolsoni
- Licensed under the Apache License, Version 2.0 — https://www.apache.org/licenses/LICENSE-2.0
- Upstream: https://github.com/arthurbolsoni/Purple-adblock

Adaptations: single backup playlist per merge (vaft fetches backups sequentially) and ad
detection via the `,live` EXTINF convention shared with vaft's `stripAdSegments`, instead of
Purple's marker lists.

Per Purple's license, do not run vaft and Purple Adblocker on the same Twitch session at the
same time — they interfere with each other.