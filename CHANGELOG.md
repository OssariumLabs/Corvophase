# Corvophase patch notes

## 3.1.1 · December 29, 2026

Corvophase now speaks nine languages. Open **Alt+N → Display → Language** to switch while you listen. If you lose your bearings, open the fourth tab and pick the first option in the top menu to return to your browser language.

### Changes

- **Display** now groups language, indicator appearance and panel position. Find **Diagnostics** and **Storage and privacy** under **Monitor**.
- Diagnostics replaces the old test report. Open it to check the audio engine and recent error details. Refresh updates the snapshot. Close clears it and leaves your event history intact.
- [Share a ten-band EQ curve](eq/README.md) or [help translate Corvophase](translations/README.md) on GitHub. Shared curves use manual entry in this version. Keep your settings backup private.

### Localization

- Choose English, Romanian, Japanese, Spanish, Brazilian Portuguese, German, French, Korean or Simplified Chinese. **Browser default** follows your browser with English as the fallback.
- The language changes immediately across YouTube, Shorts and Twitch in the same browser profile. Your audio settings stay separate by site. Private windows keep the language choice in that tab only.
- Translated controls include help text, accessible labels, presets, event history and the Chrome and Opera GX setup screen. Profile names stay as typed. Technical diagnostics and exported event records keep their English wording.

### Bug fixes

- Fixed stale effect buttons and saved-channel labels when changing languages.
- Switching languages in another tab now preserves unfinished wheel and EQ edits.
- A pending backup restore keeps the correct confirmation text for Merge, Replace or Undo when the language changes.
- Existing audio errors update to the selected language. The setup screen can continue if the saved language takes too long to load.

### Optimizations

- Switching languages updates the existing panel in place. Playback, the audio connection and active effects keep running.
- Corvophase reuses translated labels and loads manual language data from the installed package. No online translation service or additional browser permissions are required.

The audio processor and backup format are unchanged. Store availability may differ by browser.

[User guide](GUIDE.md) · [Report a problem](https://github.com/OssariumLabs/Corvophase/issues/new?template=help.yml)
