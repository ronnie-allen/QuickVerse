# QuickVerse

Chrome extension for browsing and copying Bible verses in **TOVBSI** (Tamil), **NIV** (English), and **AMP** (English).

## Why this exists

I take sermon notes in Google Docs. You know - to mention a verse, you alt-tab to Google, type it in, scan through results, copy the text, paste it in your doc, realise the formatting's wonky, fix it, alt-tab back. By then you've missed half the sermon.

I got tired of that. So I built this. One shortcut, pick the verse, copy, paste. Two seconds, back to your notes.

## Screenshots

| English (NIV & AMP) | Tamil (TOVBSI) | Switch translations |
|---|---|---|
| ![English verses](screenshots/eng.png) | ![Tamil verses](screenshots/tam.png) | ![Translation switcher](screenshots/lang.png) |

## Features

- **3 translations** — TOVBSI (Tamil), NIV (English), AMP (English)
- **Browse mode** — pick Book → Chapter → Verse from dropdowns
- **Search mode** — type a reference like `John 3:16` and hit Enter
- **Instant copy** — click the button, then `Ctrl+V` wherever you need it
- **Keyboard shortcut** — `Ctrl+Shift+B` / `Cmd+Shift+B` to open the popup
- **Zero network** — everything runs locally, no API calls, no tracking, no data leaves your machine
- **Verse number badge** — clean display with the verse number in a circle

## Installation

### Chrome Web Store

Coming soon.

### Developer mode (for now)

1. Open `chrome://extensions/`
2. Enable **Developer mode** (toggle top-right)
3. Click **Load unpacked**
4. Select the `bible-extension/` folder

## Translations

| Translation | Language | Verses |
|---|---|---|
| TOVBSI | தமிழ் (Tamil) | 31,102 |
| NIV | English | 31,102 |
| AMP | English | 31,103 |

## Usage

1. Press `Ctrl+Shift+B` or click the extension icon
2. **Browse** — select a book, chapter, and verse from the dropdowns
3. **Search** — switch to the Search tab and type something like `Matthew 5:9`
4. **Switch translations** — click the badge in the top-right corner (says "தமிழ் (TOVBSI)" by default) and pick another version
5. **Copy** — click **Copy to Clipboard**, then paste (`Ctrl+V`) into your doc

## Privacy

QuickVerse collects nothing. No analytics, no network requests, no data sent anywhere. Clipboard access only happens when you click the copy button. All Bible data is bundled locally.

## Contributing

Issues and pull requests are welcome at [github.com/ronnie-allen/QuickVerse](https://github.com/ronnie-allen/QuickVerse).

1. Clone the repo and load `bible-extension/` as an unpacked extension (see Installation above).
2. Make your change — there is no build step, so reloading the extension is enough.
3. Run the data audit before opening a PR:

   ```
   node bible-extension/scripts/audit-data.js
   ```

   It exits non-zero if a book or chapter is missing from any translation, and prints the cross-translation gaps it finds.

Good first tasks: the reference parser rejects valid shorthand like `Jn 3:16` and `John 3` (see `parseReference()` in `popup/popup.js`), and the alias map has 190 hand-maintained entries.

## License

The extension source is [MIT licensed](LICENSE) — the HTML, CSS, JavaScript, audit script and manifest.

The bundled Bible text in `bible-extension/data/` is **not** covered by that license. Those are third-party translations; see [`bible-extension/data/NOTICE.md`](bible-extension/data/NOTICE.md) for where each file came from and which terms apply.
