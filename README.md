# Vyana — Private Beta

A calm, 60-second breathing companion that lives in your browser. Everything runs on
your own machine — nothing about how you feel leaves your device. This is an early
beta, so **all features are unlocked**.

## Download

Get the latest build from the **[Releases page](../../releases/latest)** — download the
`vyana-vX.Y.Z.zip` asset.

## Install (Chrome or Edge) — about 2 minutes

1. **Unzip** the file you downloaded. You'll get a folder like `vyana-v0.1.0`. Keep it
   somewhere it won't be deleted — the extension runs from this folder.
2. Open your browser:
   - Chrome: `chrome://extensions`
   - Edge: `edge://extensions`
3. Turn on **Developer mode** (top-right in Chrome / left sidebar in Edge).
4. Click **Load unpacked** and select the unzipped `vyana-v0.1.0` folder.
5. Click the puzzle-piece icon in the toolbar and **pin** Vyana so it's one click away.

> A note like "not from the Web Store" is expected for a private beta — it just means it
> was installed directly rather than from the store.

Full walkthrough + what to try: see **[TESTING.md](./TESTING.md)**.

## Two things to know

- **No auto-updates.** Unpacked builds don't update themselves. When a new version is
  posted to Releases, download the new zip and re-load it in `chrome://extensions`.
- **AI conversation is optional.** Vyana works out of the box in a "choose how you feel"
  mode. The AI chat only turns on if you add your own Google Gemini (or OpenAI-compatible)
  API key in Attune's settings. With a cloud key on, your messages are sent to that
  provider — the app tells you when this is active.

## Privacy

Your wellness data stays local on your device. Removing the extension removes everything.

## Feedback

Rough and honest beats polished. I'd love to know:
1. First 60 seconds — was it obvious what to do?
2. Did a practice actually help you feel a bit calmer?
3. Attune — did the suggestion fit how you felt?
4. Anything confusing, slow, or that felt "off"?
5. Would you keep it pinned? Why / why not?
