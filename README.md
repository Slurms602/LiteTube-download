# LiteTube (download)

LiteTube is a light Windows app for watching YouTube: a queue of the videos you pick, each playing in its own small
window that sleeps (no player running) until you click it. Where you stopped is remembered, and the next start
continues there. No browser, no ads, no account needed.

**Download:** the newest installer is on the [Releases page](../../releases/latest) (`LiteTube-Setup-<version>.exe`).
For Android phones: `LiteTube-Android-<version>.apk` on the [Releases page](../../releases) (see *Android* below).

## Install

1. Download `LiteTube-Setup-<version>.exe` from the [newest release](../../releases/latest) and run it.
   It installs for your Windows account only (no administrator rights needed).
2. The installer is not code-signed yet, so Windows may show "Windows protected your PC": click **More info**, then
   **Run anyway**.
3. Windows 10 or 11, 64-bit. Everything it needs is included (the mpv player, yt-dlp and Deno).

Your queue and settings are kept in `%APPDATA%\LiteTube`; installing a newer version over an older one keeps them.
Uninstall from Windows' *Apps* settings like any program.

## Using it

- Copy a YouTube link anywhere (or several): it is added to the queue. Ctrl+V in LiteTube or dropping links works too.
- Double-click a video to play it. Videos LiteTube has looked up ahead (marked *starts at once*) start in a second or two.
- Paste a channel's link (youtube.com/@name) to see its videos; *Follow* puts its new videos under the *New* tab.
- Right-click a video for more: favorite, download (best quality, 4K, 1080p... or sound only), browse its channel.
- In a video window: Space pause, Left/Right 5 s, F fullscreen, A sound only, C subtitles, S favorite, N next video.
- SponsorBlock skips sponsor segments (press U to watch one anyway).

## If a video does not play

YouTube sometimes asks some networks (often VPNs) to "confirm you're not a bot". Try without the VPN, or in LiteTube's
menu choose *yt-dlp > Use my browser's YouTube cookies* (Firefox works best).

LiteTube's log is in `%APPDATA%\LiteTube\logs\litetube.log`.

## Android

LiteTube for Android keeps the same kind of queue on the phone: videos you share to it (*Share* > *Add to LiteTube* in
the YouTube app or the browser) or copy, or find in it (type words in the box at the top to search YouTube; a video's
menu has *More from* its channel; the *New* tab lists the new videos of the channels you follow), looked up ahead so
they start at once, playing in the background with the lock screen's controls or in a small window, with sponsor
reads skipped.

1. On the phone, open the [Releases page](../../releases), find the newest *LiteTube for Android* release and tap
   `LiteTube-Android-<version>.apk`.
2. Open the downloaded file. Android asks once to allow installing apps from your browser (or file manager): allow it.
3. Android 8 or newer, 64-bit ARM (nearly every phone of the last eight years).

New versions are offered inside the app (menu > *Check for a new version* too); Android asks you to confirm each
install.

## Sync between your PC and phone

LiteTube 0.5.0 for Windows and LiteTube 0.2.1 for Android keep each other in step: the queue (in its order, where each
video was left), the watched list, favorites, "listen only" and followed channels.

1. On one device, open the menu > *Sync with my other devices* > *Start syncing* (on the PC: *This is my first
   device: make a code*). It shows a code like `ABCD-EFGH-...`.
2. On each other device, the same menu entry: enter that code and press *Join*. On the phone, *Send* shares the code
   (to yourself by email or a chat), and *Copy* on the PC puts it on the clipboard.

Each person has their own code: keep it to yourself, it opens your lists. What is sent is encrypted with it, so
LiteTube's sync server cannot read it. Friends make their own code on their own devices.

## Licences

LiteTube is MIT-licensed (LICENSE). It bundles mpv (GPL), yt-dlp (Unlicense) and Deno (MIT) unchanged; the Android
app bundles yt-dlp and Python (Chaquopy). See THIRD_PARTY_NOTICES.md for their sources.
