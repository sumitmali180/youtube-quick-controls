# YouTube Quick Controls

A lightweight **Manifest V3 Chrome Extension** (`v1.4.0`) that adds compact horizontal rows of **Video Display & Zoom** (`Fit`, `Stretch`, `Fill`, `Original`, `Zoom +`, `Zoom −`, `Reset`), **Playback Speed** (`0.25x`–`3.0x`), and **Video Quality** (`Auto`, `144p`–`2160p`) pill controls directly **above YouTube's Like button** across normal watch pages, **fullscreen mode**, and **YouTube Shorts** — plus optional **video-only auto-fullscreen** when clicking any YouTube video.

---

## Features

- **Directly Above the Like Button (Three Compact Single-Row Groups):** Anchors cleanly above YouTube's action bar aligned with the Like button:
  - **Row 1 – Video Display & Zoom:** `[ Fit ] [ Stretch ] [ Fill ] [ Original ] | [ Zoom + ] [ Zoom − ] [ Reset ]`
  - **Row 2 – Playback Speed:** `[ 0.25x ] [ 0.5x ] [ 0.75x ] [ 1.0x ] [ 1.25x ] [ 1.5x ] [ 1.75x ] [ 2.0x ] [ 2.5x ] [ 3.0x ]`
  - **Row 3 – Video Quality:** `[ Auto ] [ 144p ] [ 240p ] [ 360p ] [ 480p ] [ 720p ] [ 1080p ] [ 1440p ] [ 2160p ]`
- **One-Click Video Display Modes (`Fit`, `Stretch`, `Fill`, `Original`) & Smooth Zoom (`Zoom +`, `Zoom −`, `Reset`):**
  - **Fit** (`object-fit: contain`): Scales the video proportionally to fit within the player frame without cropping.
  - **Stretch** (`object-fit: fill`): Stretches video width and height to fill 100% of the player frame.
  - **Fill** (`object-fit: cover`): Scales the video proportionally to cover the entire player frame, cropping excess edges.
  - **Original**: Restores YouTube's native untouched video sizing and aspect ratio.
  - **Zoom + / Zoom − / Reset**: Smoothly zooms the video in or out in `0.1x` increments (`0.5x`–`2.5x`) and resets zoom back to `1.0x` in one click while preserving the active display mode and clipping overflow cleanly inside the player container.
  - Applies immediately on click with a clear active-state indicator (`aria-pressed="true"`), persists across fullscreen toggles on the same video, and never interferes with native YouTube controls.
- **Video-Only Auto-Fullscreen on Video Click:**
  - When enabled in the extension popup (**Auto-fullscreen on video click**, enabled by default), clicking any YouTube video opens **only `#movie_player`** directly in fullscreen mode (without YouTube's outer page header, comments, or scrollable sidebar).
  - Syncs idle auto-hide (`~2.5s` inactivity) for both YouTube's native player chrome and quick controls, suppresses YouTube's false `"Full screen is unavailable"` tooltip in video-only fullscreen, and lets you exit cleanly via **`F`**, the **two-arrows fullscreen button**, or **`Esc`**.
  - Never triggers unexpectedly on page refresh without a click, never toggles out when clicking next videos inside fullscreen, and stays exited after you leave fullscreen on the current video.
- **One-Click Instant Playback Speed Control:**
  - Standard presets: `0.25x`, `0.5x`, `0.75x`, `1.0x`, `1.25x`, `1.5x`, `1.75x`, `2.0x`, `2.5x`, `3.0x` (plus any additional speeds exposed dynamically by YouTube or set externally/via popup).
  - Applies immediately in a single click via `video.playbackRate` without pausing, seeking, or restarting playback, highlighting the active speed pill (`aria-pressed="true"`).
  - Stays bidirectionally synced when speed is changed via YouTube shortcuts (`Shift+>` / `Shift+<`) or native controls.
- **Dynamic One-Click Video Quality Control:**
  - Displays standard resolution pills alongside `Auto` (and `4320p` when available), dynamically disabling (`aria-disabled="true"`) unavailable or still-loading options so unavailable resolutions are never selectable.
  - Verifies quality switches with YouTube's player API before highlighting the newly active pill; if YouTube cannot apply a resolution, keeps the previous quality active, displays a subtle warning tooltip (`⚠`), and falls back cleanly.
  - Handles still-loading video manifests (with an inline `Loading…` status indicator) and live quality transitions.
- **Fullscreen Support (Top Layer):**
  - Renders inside `document.fullscreenElement` so controls remain visible in Chrome's Fullscreen Top Layer.
  - Places controls directly above the fullscreen Like button in modern YouTube fullscreen layouts (`.ytp-fullscreen-quick-actions`), with a non-overlapping overlay fallback above `.ytp-chrome-bottom` when `.ytp-fullscreen-quick-actions` is hidden or absent.
  - Prevents click-through pause/play, hotkey leakage (`Space` / arrows), pill clipping, and idle auto-hide while interacting with the toolbar.
- **Native Idle Auto-Hide Behavior:**
  - Automatically fades out all control rows smoothly (`opacity: 0`) after ~2.5 seconds of mouse inactivity across normal watch, Shorts, and fullscreen modes without shifting page layout or affecting playback.
  - Reveals controls immediately on mouse movement over the player and keeps them visible while hovering, clicking, keyboard-focusing, switching quality, or displaying warning tooltips.
- **YouTube SPA & Shorts Support:**
  - Tracks `yt-navigate-start`, `yt-navigate-finish`, `yt-page-data-updated`, `popstate`, active Shorts reel attributes (`ytd-reel-video-renderer[is-active]`), and DOM mutations with debouncing and `AbortController` teardown to prevent duplicate buttons or leaks.
- **Dark & Light Theme Adaptation + Persistent Settings:**
  - Follows YouTube's live `html[dark]` / `ytd-app[dark]` theme tokens automatically.
  - Extension popup (`popup.html`) lets you toggle quick controls, toggle **Auto-apply on new videos**, toggle **Auto-fullscreen on video click**, and configure default speed & quality using `chrome.storage.sync` (with automatic `chrome.storage.local` fallback).

---

## Folder Structure

```text
youtube-quick-controls/
├── manifest.json       # MV3 configuration & dual-world content script registration
├── page-bridge.js      # MAIN-world YouTube player API RPC bridge
├── content.js          # ISOLATED-world UI injection, display/zoom/speed/quality & auto-fullscreen logic
├── styles.css          # Single-row pill styles, video scaling/zoom, Light/Dark theme & fullscreen rules
├── background.js       # MV3 service worker seeding default settings
├── popup.html          # Extension settings popup markup
├── popup.css           # Adaptive Light/Dark popup styles
├── popup.js            # Popup storage controller
├── icons/              # Extension icons (16x16, 48x48, 128x128 PNG)
└── README.md           # Extension documentation
```

---

## Installation (Load Unpacked in Chrome)

1. Open Google Chrome and navigate to `chrome://extensions/`.
2. Enable **Developer mode** using the toggle in the top-right corner.
3. Click **Load unpacked**.
4. Select the **`youtube-quick-controls/`** folder directly (the folder containing `manifest.json`).
5. Pin **YouTube Quick Controls** from Chrome's Extensions toolbar menu (optional) to configure defaults via the popup.
6. Open or refresh any YouTube watch video or Short (`https://www.youtube.com/watch?v=...` or `https://www.youtube.com/shorts/...`).

---

## How Fullscreen Injection & Video-Only Auto-Fullscreen Work

When a web page enters fullscreen via the Fullscreen API, Chrome promotes `document.fullscreenElement` (`#movie_player` or `ytd-watch-flexy`) into the browser's **Top Layer**. Any element left outside `document.fullscreenElement` — including the normal watch-page Like toolbar (`ytd-watch-metadata #actions`) — is covered and invisible regardless of `z-index`.

YouTube Quick Controls solves this using a coordinated strategy:

1. **Dual-World Bridge Without CSP Errors (`page-bridge.js` + `content.js`):**
   YouTube enforces strict **Trusted Types CSP** (blocking inline `<script>` injection), while MV3 `ISOLATED` content scripts cannot read JavaScript methods attached to `#movie_player`. Registering `page-bridge.js` declaratively with `"world": "MAIN"` in `manifest.json` grants safe `#movie_player` / `#shorts-player` API access and exchanges typed, origin-verified `window.postMessage` messages with `content.js` (`"world": "ISOLATED"`).
2. **Fullscreen Top-Layer Anchoring (`findFullscreenAnchor`):**
   On `fullscreenchange` (with short follow-up checks as YouTube lazily hydrates fullscreen chrome), `content.js` inspects `document.fullscreenElement`:
   - **Modern Fullscreen Overlay (`.ytp-fullscreen-quick-actions`):** When visible, locates the fullscreen Like button inside `document.fullscreenElement`, mounts `#yqc-controls-host` directly inside `#movie_player` (so `overflow: hidden` on `.ytp-fullscreen-quick-actions` cannot clip pills), and aligns it directly above the fullscreen Like button's coordinates via `getBoundingClientRect()` + `ResizeObserver`.
   - **Classic Fullscreen Fallback:** When `.ytp-fullscreen-quick-actions` is hidden (`display: none`) or absent, mounts inside `document.fullscreenElement` above `.ytp-chrome-bottom` clear of playback/scrubber/right controls.
3. **Video-Only Auto-Fullscreen (`#movie_player`):**
   When **Auto-fullscreen on video click** is enabled and you click a `/watch` link or video card on YouTube, `content.js` calls `requestFullscreen()` directly on `#movie_player` (using the active browser user gesture from your click), syncs idle auto-hide (`data-yqc-fs-autohide`) with YouTube's player controls and cursor, suppresses YouTube's `"Full screen is unavailable"` notice, and intercepts `F` / `.ytp-fullscreen-button` clicks to exit cleanly via `document.exitFullscreen()`.
4. **Interactive Guardrails:**
   - Accessible `role="toolbar"` container wrapping `role="group"` display/zoom, speed, and quality rows with `focusgroup="toolbar wrap"` (plus roving-`tabindex` arrow-key fallback) and full Light/Dark theme + high-contrast (`forced-colors`) adaptation.
   - Pointer/keyboard propagation inside `#yqc-controls-host` is stopped (`stopPropagation()`) so clicks do not toggle play/pause and arrow keys/`Space` do not trigger YouTube hotkeys.
   - Hovering or focusing controls triggers a lightweight `.ytp-autohide` keepalive so controls do not fade away mid-selection.

---

## Known Limitations

- **Browser User-Gesture Requirement for Auto-Fullscreen:** Chrome's Fullscreen API requires an active user gesture in the current tab. Clicking any video inside YouTube satisfies this automatically; opening a `/watch` URL directly in a brand-new tab from outside YouTube or refreshing a watch page cannot enter fullscreen automatically without a click in that tab.
- **Unlisted / Deprecated Internal Quality APIs:** YouTube deprecated official programmatic quality overrides in the public IFrame API. Quality discovery (`getAvailableQualityLevels`, `getAvailableQualityData`) and switching (`setPlaybackQualityRange`, `setPlaybackQuality`) rely on internal `#movie_player` / `#shorts-player` methods in the `MAIN` world, which YouTube can change across player updates.
- **Adaptive Bitrate (ABR) Buffer Delay:** Calling `setPlaybackQualityRange()` asks YouTube's ABR engine to prefer the selected resolution for upcoming segments, rather than rewriting or flushing already-buffered media chunks (because the extension intentionally does **not** intercept or modify network requests). High-buffer videos may take a few seconds before `getPlaybackQuality()` reports the new resolution; if the player refuses or retains another tier after verification, the UI preserves the active pill and displays a subtle warning tooltip.
- **Initial Loading Window & Shorts:** While a video's DASH manifest is still initializing, YouTube may temporarily return an empty list or only low-tier qualities; the extension displays `Loading…` while disabling unready pills and refreshes automatically. Many Shorts expose a single fixed quality or omit quality tiers altogether; unavailable or Premium-locked options (`isPlayable === false`) are disabled cleanly (`aria-disabled="true"`).
