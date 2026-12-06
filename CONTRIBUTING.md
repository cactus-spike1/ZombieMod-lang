# Contributing Translations

1. Edit the existing `lang/<language-code>.json` for your language, or add a
   new JSON file using the language code as its filename.
2. Preserve translation keys and format placeholders such as `%s`, `%1$s`, and
   `\n`; only change the translated values.
3. Keep `language.name`, `language.region`, and `language.code` present and
   non-empty. The filename, not `language.code`, determines the resource path.
4. Add or update the matching entry in `languages.json`, using the filename
   code, display name, region, and bidirectional flag when needed.
5. Save files as UTF-8 JSON and check that both JSON files parse before
   submitting.
6. Open a pull request with the language code and a short summary of the
   changes.