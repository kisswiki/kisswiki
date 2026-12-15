- https://github.com/sindresorhus/quick-look-plugins

## Thumbnails of mkv files in Finder

macOS does not read Matroska, so Finder shows the icon of the app that opens
`.mkv` (IINA, VLC) instead of a thumbnail, even when the file has a cover
embedded (yt-dlp `--embed-thumbnail`).

QuickLook Video (<https://github.com/Marginal/QuickLookVideo>) adds a format
reader and a video decoder as macOS Media Extensions; with them the system
reads mkv itself, and Finder shows the embedded cover as the thumbnail
(QuickLook Video 3.14, macOS 27). With a `cover.webp` it showed a frame of the
video; after converting the covers to JPEG, `qlmanage -r cache` and reopening
the folder, Finder showed the covers.

```shell
brew install --cask quicklook-video
```

Then open QuickLook Video once and turn on both extensions in System Settings >
General > Login Items & Extensions > Media Extensions.

The cover should be JPEG or PNG (Matroska's cover art); yt-dlp attaches the
YouTube thumbnail as `cover.webp` unless given `--convert-thumbnails jpg`.
