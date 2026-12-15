- https://github.com/sindresorhus/quick-look-plugins

## Thumbnails of mkv files in Finder

macOS does not read Matroska, so Finder shows the icon of the app that opens
`.mkv` (IINA, VLC) instead of a thumbnail, even when the file has a cover
embedded (yt-dlp `--embed-thumbnail`).

QuickLook Video (<https://github.com/Marginal/QuickLookVideo>) adds a format
reader and a video decoder as macOS Media Extensions; with them the system
reads mkv itself, and Finder shows the embedded cover as the thumbnail
(QuickLook Video 3.14, macOS 27), but only a JPEG one: three copies of one
video, never shown in Finder before, with `cover.jpg`, with `cover.webp` and
with no cover, showed the cover, a frame and a frame.

```shell
brew install --cask quicklook-video
```

Then open QuickLook Video once and turn on both extensions in System Settings >
General > Login Items & Extensions > Media Extensions.

yt-dlp attaches YouTube's thumbnail as is, as `cover.webp`, unless given
`--convert-thumbnails jpg`.

When one file still shows the app icon though its cover is like the others',
Finder keeps an old thumbnail: `qlmanage -r cache`, then relaunch Finder
(Option-right-click its Dock icon > Relaunch, or `killall Finder`).
