# Zoom SDK Inspector

A browser bookmarklet that extracts Zoom Web SDK configuration from any page running the Zoom Meeting SDK. Built for auditing [Jumbo](https://jumbo.live) platform sites, but works on any site embedding the Zoom Web SDK.

One click gives you the SDK version, SharedArrayBuffer Origin Trial token, and Zoom App Key — copied as tab-separated values ready to paste into a spreadsheet or Coda table.

## What it extracts

**Zoom SDK Version** — Parsed from `<script src="https://source.zoom.us/X.X.X/...">` tags.

**SharedArrayBuffer Origin Trial Token** — Finds `<meta http-equiv="origin-trial">` tags, decodes the base64 payload, and displays the origin, feature, expiry date, and subdomain scope. SharedArrayBuffers are required for Zoom's multi-threaded audio/video processing, and the Origin Trial token is what enables them without requiring full cross-origin isolation headers.

**Zoom App Key (SDK Key)** — Extracted from iframe `src` URL parameters, `ZoomMtg` globals, inline scripts, and same-origin JavaScript files. Automatically filters out Firebase/Google API keys to avoid false matches.

## Installation

1. Open `index.html` in your browser (or visit the [GitHub Pages version](https://justinritchie.github.io/zoom-sdk-inspector/))
2. Drag the blue "Zoom SDK Inspector" button to your bookmarks bar
3. Navigate to any site running the Zoom Web SDK
4. Click the bookmarklet

## How it works

The Zoom Web SDK is typically loaded inside a same-origin iframe on Jumbo platform sites. The bookmarklet scans both the parent page and all accessible iframes to find:

1. `<script>` tags loading from `source.zoom.us`
2. `<meta http-equiv="origin-trial">` tags with `UnrestrictedSharedArrayBuffer` tokens
3. The SDK key from iframe URL parameters (`?sdkKey=`), `ZoomMtg` globals, inline scripts, and fetched JavaScript files

A floating HUD overlay displays the results. Clicking the HUD copies everything to your clipboard as tab-separated values with column headers, ready to paste into Coda or any spreadsheet.

## Clipboard output format

The clipboard output is two rows (headers + data), tab-separated:

```
URL    SDK Version    SAB Token    SAB Origin    SAB Expiry    App Key
https://example.events/page/    3.13.1    AiwkBSJ4gfc...    https://example.events:443    2026-05-15    9Mea1RwdT1Ci1WLF_gKdg
```

Paste directly into Coda, Google Sheets, or Excel and the values fill across columns automatically.

## License

MIT
