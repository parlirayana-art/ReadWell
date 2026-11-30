# ReadWell (v0.1)

A Chrome extension that adapts any website to the way you read. Take a one-minute quiz once, and every site you visit adjusts its text size, line spacing, letter and word spacing, font and background tint. There's also an optional reading ruler that highlights the line under your mouse.

## Install (2 minutes)

1. Unzip the folder.
2. In Chrome, go to `chrome://extensions`.
3. Turn on **Developer mode** (top right).
4. Click **Load unpacked** and choose the `readwell` folder.
5. Pin ReadWell from the puzzle-piece menu, click it, and take the quiz.

It also works in Edge, Brave and other Chromium browsers.

## Files

| File | What it does |
|---|---|
| `manifest.json` | Extension setup (Manifest V3, storage permission only) |
| `defaults.js` | Shared settings, tints and fonts |
| `popup.html/.css/.js` | The quiz, and the controls to fine-tune your profile |
| `content.js` | Applies your profile to every page you open |

## Privacy

Settings are saved with `chrome.storage.sync`. Nothing is sent to any server.

## Testing plan (for real user feedback)

1. Ask 5–10 people, ideally including some who find reading hard, to install it.
2. Have them read the same long article with ReadWell off, then on.
3. Ask: *Was it easier to read? (1–5)*, *Which setting helped most?*, *What was annoying?*
4. Note what you change because of their feedback. That's your proof of iteration.

## Ideas for v0.2

- Text-to-speech for selected text
- Per-site on/off switch
- Bundle a dyslexia-friendly font (e.g. OpenDyslexic, which is free to use)
- Focus mode that narrows long lines of text
