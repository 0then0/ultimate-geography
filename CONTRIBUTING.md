# Contributing

For a correction, open an issue with the language, card name, suggested text,
source URL and date checked. For a code change, describe how to reproduce the
problem and include a regression test where practical. Keep personal Anki
collections out of reports. See [conduct](CODE_OF_CONDUCT.md) and
[security reporting](SECURITY.md).

1. Follow the [build guide](doc/BUILD.md) from a checkout.
2. Edit the sources below. Generated files in `build/` are disposable.
3. Review the [content guidelines](doc/CONTENT.md), run the checks and open
   a pull request describing affected languages and compatibility.

## Localized source workflow

Pronunciation hints live in `country_pronunciation.csv` and
`capital_pronunciation.csv`, with their source/coverage registers in `doc/`.
Read [PRONUNCIATION.md](doc/PRONUNCIATION.md) before editing them. Every individual
name needs a sourced reading or a documented exemption from the rule register.
Foreign readings must visibly identify their actual language; local aliases must
not be presented as the pronunciation of a different exonym. Preserve
standard spellings and append fields rather than changing established ordinals.
Do not run live dictionary extraction as part of a build.

The explanations live in `src/data/flag_note.csv` and `map_note.csv`.
English uses the unsuffixed field; other languages use `:<code>`, including
`:ja` and `:pt-br`. Add or edit translations in the existing derivative CSVs.
Do not add fallback English to make a missing translation pass validation.
Keep country keys, existing GUIDs, field order and note-model identities stable.
European Portuguese `:pt` and Brazilian Portuguese `:pt-br` are separate.

Shared four-direction templates are in `src/note_models/templates/shared`, CSS
in `src/note_models/style_shared.css`, and labels/HTML language tags in
`src/note_models/translations.csv`. `utils/locales.py` defines the supported
public languages and stable APKG model IDs. JA/PT-BR GUIDs were populated once;
builds must not regenerate them. Both forward recipes support all seven variants.
The English reverse recipes retain the extra fields; reverse editing of other
languages is not implemented.

Existing DE/ES/FR geographical names were retained where compatible with the
English content. New explanation translations and Japanese names were prepared
with machine assistance, followed by terminology/exonym corrections. PT-BR starts
from upstream Portuguese with Brazilian spelling and corrections. They are
editable source text and do not require a translation service during a build.
Native-language editorial review is welcome, particularly for Japanese prose.
Keep links/HTML intact and use dated primary sources for factual changes.

## Checks

Use Node.js 24 and npm for Biome. Before submitting, build both recipes, run `verify_sources.py`, export all seven
APKGs, and run:

```sh
uv run --locked --group export ruff check .
uv run --locked --group export ruff format --check .
npm ci --ignore-scripts
npm run check
uv run --locked --group export python -m unittest discover -s utils -p 'test_*.py' -v
```

Use `npm run format` for supported JS/CSS/JSON and `uv run --locked --group export ruff format .`
for Python. Biome does not format CSV/YAML/Markdown here; do not feed Anki HTML
through a formatter that may change its standalone `--` separator. Review diffs
for accidental data, link, license or GUID changes. Template/translation changes
also require `verify_release.py` followed by `node utils/verify_layout.cjs` with
an existing Playwright/Chromium installation. Check narrow and desktop widths,
both themes, Japanese glyphs and long names. Generated reports stay in `build/`.
