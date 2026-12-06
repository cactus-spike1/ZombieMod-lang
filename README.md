# ZombieMod Languages

Community-maintained language files for ZombieMod.

## Layout

Each translation is stored as `lang/<language-code>.json`. The filename is the
code Minecraft uses to locate the resource, for example `lang/ru_ru.json`.
Keep the `language.name`, `language.region`, and `language.code` metadata in
each file; the client reads the display name and region from the JSON.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request. Changes
are checked automatically for valid JSON and required metadata.