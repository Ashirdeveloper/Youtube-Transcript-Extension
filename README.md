# YouTube Transcript Extractor

A simple Chrome/Edge extension that extracts and displays transcripts from YouTube video pages. Use the popup to refresh and copy available transcripts directly from the currently active YouTube video.

## Screenshot
The extension generating the transcript of a video
<img width="1102" height="597" alt="image" src="https://github.com/user-attachments/assets/a33ffaf7-fb9d-4386-878b-c4ae36409675" />

## Features

- Extracts transcripts from YouTube watch pages
- Displays transcript text in an extension popup
- Copy transcript to clipboard with one click
- Refresh transcript on demand

## Files

- `manifest.json` - extension manifest and permissions
- `popup.html` - popup UI layout
- `popup.js` - popup logic for transcript extraction and clipboard copying
- `background.js` - background service worker for lifecycle events
- `content.js` - content script injected into YouTube pages
- `styles.css` - popup styling
- `icons/` - extension icon assets

## Installation

1. Open the browser's extensions page:
   - Chrome: `chrome://extensions`
   - Edge: `edge://extensions`
2. Enable **Developer mode**.
3. Click **Load unpacked**.
4. Select the `youtube-transcript-extension` folder.
5. Open a YouTube video and click the extension icon.

## Usage

1. Navigate to a YouTube video page.
2. Click the extension icon.
3. If a transcript is available, it will appear in the popup.
4. Click **Copy Transcript** to copy the extracted transcript text to your clipboard.
5. Click **Refresh** to re-run extraction if the transcript did not load.

## Notes

- The extension works only on YouTube video watch pages (`youtube.com/watch`).
- Transcript extraction depends on the current YouTube page structure and may not work for every video or if YouTube changes its UI.

## Development

- Modify the extraction logic in `popup.js` and `content.js` to support additional transcript selectors or YouTube UI updates.
- `background.js` is currently used for simple installation and tab update logging.

## License

This project is provided as-is. Adjust, improve, and reuse for your own needs.
