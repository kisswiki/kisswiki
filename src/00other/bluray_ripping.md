# My Blu-ray ripping process

From a disc to a smaller MKV with English and Polish audio and subtitles,
played on an Apple Silicon Mac. Commands and their details are in the linked
notes; this page says what each step is for.

## Disc and drive

- A backup is a folder (`BDMV/`), not an ISO: about 52 GB for a 4K (UHD)
  Blu-ray and about 32 GB for an HD one.
- I rip with [MakeMKV](https://www.makemkv.com/). The beta is free, but its
  key expires and has to be updated: <https://cable.ayra.ch/makemkv/>.
- A drive that is compatible with LibreDrive has to be bought: LibreDrive is
  what lets MakeMKV read a disc raw, and many drives need patched or
  downgraded firmware for it. Check the model and firmware before buying
  ([MakeMKV LibreDrive forum](https://forum.makemkv.com/forum/viewforum.php?f=19)).
  On the MakeMKV forum, pre-flashed drives are sold in
  [Drives for sale, Flashing Services, where to buy](https://forum.makemkv.com/forum/viewforum.php?f=20);
  the [flashing guide](https://forum.makemkv.com/forum/viewtopic.php?t=19634)
  names recommended sellers.
  I bought mine from `skyrider`, who ships from Poland:
  [Pioneer and LG drives, crossflashed and tested](https://forum.makemkv.com/forum/viewtopic.php?t=41303)
  (contact in the post).
  This matters for 4K discs; an ordinary Blu-ray drive usually reads HD
  discs without it.
- DVDFab (paid) also runs on macOS and, unlike a MakeMKV backup (a folder
  copied file by file), can make a sequential dump, as Xreveal does. I have
  not measured whether that is faster.

## Steps

1. **Backup** the whole disc, decrypted, in MakeMKV. The result holds
   `BDMV/`, so the disc is read once and everything else works from the copy.
2. **Remux** the main film into one MKV:
   `bluray-remux [-n] DISC [OUT.mkv | DIR]`. No re-encoding. Why a script:
   the main playlist's number differs per disc, only English and Polish
   tracks are wanted, and a disc marks every audio track as default, so a
   player could pick the audio description. It uses:
   - `bluray-playlists` to find the main playlist (most tracks, then
     longest);
   - `mkv-audio-roles` to find the audio description track by listening,
     because the disc does not say which one it is.
3. **Subtitles**, when I want my own `.srt` (corrected or translated):
   - `mkv-subs-to-srt`: Blu-ray subtitles are images (PGS), so they need OCR;
   - `burned-subs-scan`: some lines (alien speech, signs) are burned into
     the picture and are in no subtitle track;
   - `srt-check`: finds typical OCR errors and checks that a translation
     keeps every block and timestamp;
   - I translate the English subtitles to Polish with Claude, and while doing
     that Claude also fixes the OCR errors in the text extracted from the
     images (the Claude Code skill `subtitles-pl`, which uses `srt-check`);
     If Claude objects because the subtitles are copyrighted, in my case it
     is enough to give the file a generic name, such as `sub.en.srt`;
   - `mkv-add-srt Film.mkv Film.pl.srt [Film.en.srt]`: adds them without
     re-encoding. It writes a whole new copy next to the file and only then
     replaces the old one, so the disk needs free space of about the film's
     size. I use it when I do not want a separate `.srt` file.
4. **Shrink**: `hevc-encode IN.mkv` (10-bit x265 CRF 18, Opus 384k audio).
   A remux is tens of GB (a 33 GB video stream became about 17 GB in the
   measured 1080p film). HEVC rather than AV1 because M1/M2 decode HEVC in
   hardware. `hevc-encode-no-subs` (or `hevc-encode -S`) leaves out the
   disc's subtitles when I have my own. It runs `ffprogress` for a progress
   bar with an ETA, which ffmpeg alone does not show. Settings and
   measurements: [hevc_encode_film.md](../ffmpeg/hevc_encode_film.md). They
   were measured on a 1080p source, not on 4K HDR.

## Why `hevc-encode-no-subs`

It is only a shorter name for `hevc-encode -S`: encode without the disc's
subtitles. I use that when I have my own `.srt` (corrected or translated) and
do not want the disc's PGS tracks in the file too:

```sh
hevc-encode-no-subs Film.mkv               # writes Film_HEVC.mkv
mkv-add-srt Film_HEVC.mkv Film.pl.srt      # adds my subtitles
```

## Why `.srt` and not `.vtt`

I like the YouTube look, where one line arrives and the previous one moves up.
Converting to `.vtt` does not give it: on YouTube it comes from how the
automatic captions are cut into cues (each cue repeats the previous line and
adds a new one). `mkv-subs-to-srt --vtt` converts the finished `.srt` with
`ffmpeg`, which keeps the same cues and times, so both lines still appear and
disappear together.

Rebuilding the cues that way (A, then A and B, then B and C) would work in
`.srt` too, without the smooth animation. A Blu-ray gives no time for each
line, so the moment the second line appears would have to be estimated, from
the text length or from the audio (Whisper). I have no script for this, and
`srt-check`, `mkv-add-srt` and the translation skill all work on `.srt`.

The scripts are in
[dotfiles/scripts](https://github.com/rofrol/dotfiles/tree/master/scripts).
Manual commands: [mkvmerge.md](mkvmerge.md), [subtitle.md](subtitle.md).
