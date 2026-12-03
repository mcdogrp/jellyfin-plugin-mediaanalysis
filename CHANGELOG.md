# Changelog — Media Analysis by McDonaldGroup

Versions are `MAJOR.MINOR.BUILD.0`. Every update bumps BUILD unless it's marked as a minor or major release.
The first line under the newest version is shown in Jellyfin's plugin details.

## 1.0.8.0
- Duplicates: Keep / Delete choice on every copy, including groups marked "Needs review"
- Keeping one copy marks the other for deletion (and vice versa); every group always keeps at least one copy
- Nothing is deleted until you press Apply Deletions, which shows the count and size first

## 1.0.7.0
- Duplicates tab: compares the quality of every copy and proposes deleting the lower-quality one, only when copies are confirmed identical
- Green Fix / Fix All buttons for duplicates, missing files, unmatched titles and missing metadata
- Missing posters downloaded straight from TMDb (then your other image providers)
- TMDb match picker for unmatched movies and series
- Option to install new versions automatically (Settings tab, off by default)

## 1.0.5.0
- First public release for Jellyfin 12.x
- Overview, Video, Audio, Subtitles, Music & Books, Storage and Issues tabs, with CSV export
- About tab and plugin logo
