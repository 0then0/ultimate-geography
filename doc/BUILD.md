# Building and updating Ultimate Geography

## Updating Anki

Back up before importing. Keep the existing notes so Anki can match their
GUIDs and preserve reviews. Use **If newer** for notes and note types for
routine releases. Disable **Import any learning progress** and **Import any
deck presets**. Check the import summary before syncing. If notes fail to
import, check the language, distribution channel and note type first.

The original Russian [migration baseline](reference-audit.json) needs **Always**
for notes and note types and **Merge note types**. This may replace local
fields and styling. Existing cards may remain in their original subdecks.
Manually renamed fields or changed model IDs may require separate migration.
Avoid switching between CrowdAnki, GitHub APKG and AnkiWeb without testing
in a backup profile. Matching GUIDs alone cannot resolve every model conflict.

## Build from a checkout

Install [uv](https://docs.astral.sh/uv/) and run these commands from the repository
root. The default CPython is 3.14. CI covers standard GIL builds from 3.10
through 3.15. Some platforms need a C compiler and Python headers for 3.15.
The export group includes Anki's backend. Desktop Anki is optional.

```sh
uv sync --locked --group export
uv run --locked --group export python utils/generate_and_build.py recipes/source_to_anki.yaml
uv run --locked --group export python utils/verify_sources.py
uv run --locked --group export python utils/export_apkg.py
```

Brain Brew generates standard and extended CrowdAnki folders under `build/`.
For CrowdAnki, import the desired folder containing `deck.json`.
The exporter packages only the seven supported standard decks. Each language
gets an APKG, a ZIP with source and license files, and a JSON manifest in
`build/releases/`. Add `--language JA` to export Japanese alone.
Use `--output DIR` to change the destination.

## AnkiWeb publishing package

After building the standard folders, run:

```sh
uv run --locked --group export python utils/export_apkg.py --ankiweb
```

This creates `build/ankiweb/Ultimate_Geography_<version>_AnkiWeb.apkg`
in a disposable collection. It contains all seven children of
`Ultimate Geography: Countries, Capitals, Flags & Maps`. It never opens a
user profile, syncs or publishes. Keep this file separate from GitHub assets.

The publishing profile uses `Ultimate Geography [EN]+` (1793173797803) and
`Ultimate Geography [RU]+` (1793173976717). Public GitHub builds keep
1600000000001 and 1574587964637 respectively, without the plus sign.
Other types match. Both exports use the same GUIDs, fields, templates and media.

1. Back up the publishing profile and import the combined package with the
   routine settings above. Check for skipped conflicts and duplicates.
2. Verify 323 notes and 996 cards per language, then sync with AnkiWeb.
3. In AnkiWeb, use **Actions → Share** for each child under its existing path.
   Keep the title, update the version and release link, and preserve attribution.
   Confirm each resulting listing has its previous ID.

## Checks and releases

Run both recipes for CI parity. The standard recipe above must run before
export. Run the following after exporting all seven public packages.

```sh
uv run --locked --group export python utils/generate_and_build.py 'recipes/source_to_anki_[experimental].yaml'
uv run --locked --group export python -m unittest discover -s utils -p 'test_*.py' -v
uv run --locked --group export python utils/verify_release.py
```

See [validation](VALIDATION.md) for historical upgrade tests and browser checks.
See [contributing](../CONTRIBUTING.md) for linting and editorial conventions.

Before a content release, advance `RELEASE` and `SOURCE_EPOCH` in
`utils/locales.py` and update the changelog. Anki uses the source timestamp
for **If newer**. The optional `SOURCE_DATE_EPOCH` environment variable overrides
it in Unix seconds. Rebuild and verify before tagging. Compare semantic hashes
for content equivalence. Generated database IDs and ZIP metadata may change
binary hashes. Publish the seven ZIPs, JSON manifests and checksums together.
