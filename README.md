# Base64 Encoder / Decoder

A zero-dependency, single-file web tool that encodes text to Base64 and decodes it back — fully offline, nothing leaves your browser.

## Features

- **Encode / Decode** text with live conversion as you type
- **Unicode-safe** — uses UTF-8 (`TextEncoder`/`TextDecoder`), so emoji and CJK text round-trip correctly
- **URL-safe alphabet** option (`-` and `_` instead of `+` and `/`, no padding)
- **Swap** button to flip input and output and switch direction
- **File to Base64** — drop any file (or click to choose) to encode its raw bytes
- **Copy** output to clipboard and **download** it as a `.txt` file
- Tolerant decoding: ignores whitespace and repairs missing padding

## Usage

Open `index.html` in any modern browser — no build step, no server, no dependencies.

1. Type or paste text in the top box.
2. Click **Encode** (or switch to **Decode** for the reverse direction).
3. Copy or download the result from the bottom box.

## Notes

- Standard Base64 per RFC 4648.
- Decoding uses `atob` after normalising the input; invalid input shows a clear error message instead of failing silently.
