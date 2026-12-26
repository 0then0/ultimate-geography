# Changelog

This changelog records changes to this independent Ultimate Geography fork.
Dates use `YYYY-MM-DD`. Unreleased work is not part of a published package until
it appears in a tagged GitHub release.

## Unreleased

- Add a combined AnkiWeb export and update tests for both distribution channels.
- Simplify installation instructions and refresh the project icon.

## 2026.12.26 (2026-12-26)

- Update Nauru to Naoero, retain the previous name in explanations and keep
  Japanese ナウル. Use Yaren in Brazilian Portuguese and label source readings.
- Update the North Korean flag proportions and use the dark blue Honduran flag.
  New filenames prevent collisions with images from earlier imports.
- Clarify French overseas administrative arrangements and correct German
  capital terminology. Remove a redundant English alias for Laayoune.
- Revise 47 pronunciation fields across the seven decks compared with the
  first December build. Separate Russian stress variants, complete compound
  names, correct IPA and use the modern Japanese reading for Pyongyang.
- Check Russian spelling and stress per component and verify upgrades from
  the October release with the updated pronunciation records.
- Keep the seven deck names, note GUIDs, models and all 996 cards per language.

## 2026.10.27 (2026-10-27)

- Add 14 territorial flags, retaining all 323 note GUIDs and existing cards;
  the standard deck now has 996 cards, 235 flag descriptions and 564 media.
- Explain Northern Ireland’s Union Flag status and distinguish Belfast’s city
  flag. Correct Saint Lucia’s triangle layering and Vatican JA/PT-BR key
  translations; label the Kanak/FLNKS flag and its status for New Caledonia.
- Include downloaded SVG provenance, licenses and the dated flag correction
  register; verify exactly 14 new cards and preservation of existing reviews.

- Add separate, sourced pronunciation/stress/reading hints for the seven public
  languages, with all 3,815 individual names audited and attributed. Preserve
  names and GUIDs; explicitly label source-language readings and local aliases.
- Reject incomplete audits, stale names, undocumented exemptions, empty IPA and
  foreign readings without visible language labels. Package the rule register.
- Make desktop map panels follow image dimensions, removing the wide empty area
  to the right; retain proportional images and stacked mobile panels.
- Check pronunciation visibility, source provenance, and migration from the
  actual 2026.10.25 packages with review history preserved.

## 2026.10.25 (2026-10-25)

- Add the shared responsive interface and flag/map explanations to Spanish,
  German and French while retaining their existing note GUIDs.
- Add Japanese and Brazilian Portuguese (`PT-BR`) with separate note, model and
  deck identities. Existing European Portuguese (`PT`) remains available.
- Build and validate seven public language variants: RU, EN, ES, DE, FR, JA and
  PT-BR; verify repeated imports and simultaneous installation.
- Add language markup, Japanese line breaking and CJK font fallbacks.
- Add contributor, security, issue and pull-request guidance; configure line
  endings, editor defaults, generated-file exclusions and read-only CI access.

## 2026.10.20 (2026-10-20)

First public release of the fork, based on upstream commit `6725c0f` and the
corrected Russian reference APKG.

- Ship RU/EN variants with 323 notes, 982 cards and 550 media files each.
- Add 221 flag descriptions, 323 map explanations and dated sources for
  significant geographical corrections.
- Preserve per-language GUIDs and verify updates retain review history.
- Adopt responsive light/dark card templates with always-visible explanations.
- Retain Unlicense for content/code and the original image licenses; include
  author attribution and source links in release archives.
- Add native APKG export, semantic manifests, import/layout checks, uv, Ruff,
  Biome and monthly grouped Dependabot updates.
- Support CPython 3.10–3.15; select Python 3.14 by default.
- Fix packaging alongside generated QA/release folders and UTF-8 handling under
  non-UTF-8 locales; add four regression tests across the Python matrix.
