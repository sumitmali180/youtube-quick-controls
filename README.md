# YouTube Quick Controls

A lightweight, zero-dependency **Manifest V3 Chrome Extension** (`v1.4.0`) that puts compact, single-row **Video Display & Zoom**, **Playback Speed**, and **Video Quality** controls directly above YouTube's Like button across regular watch pages, fullscreen mode, and YouTube Shorts — plus optional **video-only auto-fullscreen** when clicking any YouTube video.

## What It Adds

- **Row 1 – Video Display & Zoom:** `Fit`, `Stretch`, `Fill`, `Original` | `Zoom +`, `Zoom −`, `Reset`
  - Instant `object-fit` scaling (`contain`, `fill`, `cover`, or native `Original`) and smooth `0.5x`–`2.5x` zoom (`0.1x` steps) clipped cleanly inside the player frame.
- **Row 2 – Playback Speed:** `0.25x`, `0.5x`, `0.75x`, `1.0x`, `1.25x`, `1.5x`, `1.75x`, `2.0x`, `2.5x`, `3.0x` (plus custom speeds from YouTube or the popup)
  - Updates `video.playbackRate` immediately without pausing and stays synced with YouTube shortcuts (`Shift+>` / `Shift+<`).
- **Row 3 – Video Quality:** `Auto`, `144p`–`2160p` (and `4320p` when available)
  - Dynamically enables only playable resolutions for the current video and verifies actual quality transitions.
- **Video-Only Auto-Fullscreen on Video Click:**
  - Automatically opens clicked YouTube `/watch` videos in `#movie_player`-only fullscreen (no YouTube header, comments, or scroll below the video), syncs idle auto-hide (`~2.5s`), and exits cleanly via `F`, the two-arrows fullscreen button, or `Esc`.
  - Can be toggled on/off anytime from the extension popup (**Auto-fullscreen on video click**).

## Quick Start (Load Unpacked in Chrome)

1. Open `chrome://extensions/` in Google Chrome and enable **Developer mode**.
2. Click **Load unpacked** and select [`youtube-quick-controls/`](youtube-quick-controls/).
3. Open YouTube and click any video or Short.
4. Click the extension icon in Chrome's toolbar to configure **Enable quick controls**, **Auto-apply on new videos**, **Auto-fullscreen on video click**, **Default playback speed**, and **Default video quality**.

See [`youtube-quick-controls/README.md`](youtube-quick-controls/README.md) for architecture details, fullscreen injection behavior, and known YouTube API limitations.

## Permissions & Privacy

- **`storage` only:** Saves your preferences in `chrome.storage.sync` (with automatic `chrome.storage.local` fallback).
- **Scoped content scripts:** Runs exclusively on `https://www.youtube.com/*` with zero external network requests, zero tracking, and zero stream/ad interception.
