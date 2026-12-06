# ZombieMod Languages

Community-maintained language files for ZombieMod.

## Layout

Each translation is stored as `lang/<language-code>.json`. The filename is the
code Minecraft uses to locate the resource, for example `lang/ru_ru.json`.
Keep the `language.name`, `language.region`, and `language.code` metadata in
each file; the client reads the display name and region from the JSON.
The client downloads the catalog and selected translation from this repository
at runtime and caches them locally. English is bundled with the client as an
offline fallback.

When adding or renaming a language file, update `languages.json` with its
filename code, display name, region, and bidirectional flag where applicable.
The catalog is refreshed by clients at runtime, so translation updates do not
require a client release.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request. Changes
are checked automatically for valid JSON and required metadata.