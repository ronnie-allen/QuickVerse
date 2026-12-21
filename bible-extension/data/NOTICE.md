# Bundled Bible text — provenance and terms

The MIT license in the repository root covers the extension's code. It does
**not** cover the scripture text in this directory. These three files are
third-party translations, redistributed here so the extension works offline.
Each remains subject to the terms set by its publisher and by the API it was
retrieved through.

| File | Translation | Retrieved from |
|---|---|---|
| `niv.json` | New International Version (English) | `https://rest.api.bible/v1` (API.Bible) |
| `amp.json` | Amplified Bible (English) | `https://rest.api.bible/v1` (API.Bible) |
| `tovbsi.json` | Tamil Old Version (Tamil) | `https://api.bible.berinaniesh.xyz` (Tamil Bible API) |

NIV and AMP are published by third parties (NIV: Biblica; AMP: The Lockman
Foundation). TOVBSI's rights sit with its publisher. None of those rights are
granted by this repository's license, and nothing here should be read as a
sublicense of the text.

## If you fork this

The code is yours to reuse under MIT. The text is not. If you plan to publish a
build, check the terms of the API you would fetch from — API.Bible, for example,
requires an API key and carries its own attribution and redistribution rules —
rather than shipping these files.

## Shape of the data

```
{ "JHN": { "3": { "16": "For God so loved the world…" } } }
```

Book abbreviation → chapter → verse number → text. `scripts/audit-data.js`
checks that every book and chapter in `popup/popup.js` is present and that no
chapter is empty. It checks structure, not wording: it cannot tell you whether a
verse was transcribed correctly, only whether the slot exists.
