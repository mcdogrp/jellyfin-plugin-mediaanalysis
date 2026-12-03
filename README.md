# Media Analysis for Jellyfin — by McDonaldGroup

![Media Analysis](assets/thumb.jpg)

Media Analysis looks at every movie, episode, music track, audiobook and book in your Jellyfin libraries and shows what you actually have — and what needs fixing:

- **Video** — resolution, codec, HDR / Dolby Vision, bit depth, bitrate, frame rate and container, plus resolution × codec.
- **Audio & subtitles** — codecs (incl. Atmos and DTS-HD MA), channel layouts, languages, subtitle coverage and formats.
- **Music & books** — formats, lossless vs lossy quality tiers and sample rates.
- **Storage** — space by library, type and codec, with the largest and highest-bitrate files.
- **Duplicates** — compares every copy's resolution, HDR, codec, bitrate and audio side by side, and proposes deleting the lower-quality copy only when the copies are confirmed identical (same id, same running time, no edition differences).
- **One-click fixes** — green Fix / Fix All buttons delete confirmed duplicate copies, remove missing files from the library, download missing posters from TMDb, and let you pick the right TMDb match for unmatched titles. Every item is re-checked before anything changes.
- **Issues** — 18 checks including missing files, unprobed files, duplicate movies and episodes, unmatched metadata, missing posters, episodes without numbers, no audio in your language, legacy codecs and low resolution. Filter, click through to the item, and export to CSV.

Every breakdown can be measured by item count, storage or runtime. The analysis reads what Jellyfin already knows about each file, so it never re-probes or changes your media.

Requires **Jellyfin 12.x**.

## Install (recommended): add the McDonaldGroup repository
1. In Jellyfin go to **Dashboard → Plugins → Repositories** and click **+**.
2. Name: `McDonaldGroup Media Analysis` — URL:
   ```
   https://raw.githubusercontent.com/mcdogrp/jellyfin-plugin-mediaanalysis/main/manifest.json
   ```
3. Open **Catalog**, find **Media Analysis**, click **Install**, then restart Jellyfin.

New versions appear in Dashboard → Plugins. To have them install themselves, turn on **Automatically install new versions** in the plugin's Settings tab.

## First run
Open **Dashboard → Media Analysis** and click **Run analysis**. To keep the report current, add a schedule under **Dashboard → Scheduled Tasks → Analyze media libraries**. Thresholds (preferred audio language, low-resolution cutoff, high-bitrate limit) are on the **Settings** tab.

## Privacy
Everything stays on your server. Media Analysis doesn't contact any outside service.

---
Not affiliated with the Jellyfin project.
© McDonaldGroup — [mcdonaldgroup.ca/jellyfin](https://mcdonaldgroup.ca/jellyfin)
