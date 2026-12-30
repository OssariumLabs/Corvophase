# Help translate Corvophase

You can help with one awkward button label or an entire language. You only need the words on the screen. The development code stays private.

[Request a language or suggest a correction](https://github.com/OssariumLabs/Corvophase/issues/new?template=language.yml) · [See language discussions](https://github.com/OssariumLabs/Corvophase/issues?q=is%3Aissue+in%3Atitle+%22Language%22)

## Suggest one change

Tell us which panel you were using, what it says now and what would sound natural. Include the language and region when it matters, such as Portuguese for Brazil. A sentence about the meaning can help us choose between a short button label and a longer explanation.

## Contribute a language

1. Look through [open requests](https://github.com/OssariumLabs/Corvophase/issues?q=is%3Aissue+is%3Aopen+in%3Atitle+%22Language%22) to avoid duplicating another translator’s work.
2. Copy [the English template](en.json). In your fork, add a new file under `translations/` using the language code, such as `it.json` or `pt-BR.json`. Leave the original template intact.
3. Translate the text on the **right**. Keep the English keys on the left exactly as given, including spaces. Leave unfinished values in English and list any unfinished sections in the pull request.
4. Open a pull request against this repository. Include the language name in its own script, the region if relevant, and any wording that would benefit from a second reader. For a short correction, the [language form](https://github.com/OssariumLabs/Corvophase/issues/new?template=language.yml) is enough.

### Example

```json
{
  "Volume": "Volume",
  "Display": "Aspetto",
  "Band {0}": "Banda {0}"
}
```

- Preserve each numbered placeholder such as `{0}` and `{1}` exactly as often as it occurs. You can change their order.
- Keep brand names, shortcuts and audio units recognizable. Preserve the meaning of volume limits, privacy choices and warnings. Keep buttons short enough for a narrow player.
- Use plain UTF-8 JSON with double quotes. Avoid comments, duplicate keys, markup and scripts. Submit your own wording that Ossarium Labs may edit and include in Corvophase.
- Please leave out names, emails, logs, screenshots with account details, settings backups and extension files. Your GitHub identity and contribution will be visible publicly.

The English template tracks the next interface and may include labels you have yet to see in the store version. Ossarium Labs reviews wording and layout before including translations in a future build. Posting an issue or merging a file here cannot change anyone’s installed extension.

[Back to Corvophase](../README.md)
