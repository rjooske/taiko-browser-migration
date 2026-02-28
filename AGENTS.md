# Taiko Browser Migration Tool

A SvelteKit app for migrating Taiko no Tatsujin score data from the old browser version to the new format.

## Project Structure

```
src/
├── routes/
│   └── +page.svelte       # Main migration tool UI
├── lib/
│   ├── songs.json         # Old song database (dirname -> {title, charts})
│   ├── songs-new.json     # New song database (2813 songs with tjaPath, title, subtitle, charts)
│   ├── variables.scss     # SCSS variables
│   └── index.ts           # Library exports
├── app.html               # HTML shell
└── app.d.ts               # Type declarations
```

## Data Formats

### Old Storage (StorageOld)

- Type: `[string, ResultV1 | ResultV2][]`
- Key format: `"dirname/difficulty"` (e.g., `"1/3"`)
- ResultV1: `{ version: undefined, score, good, ok, badOrMiss, roll }`
- ResultV2: `{ version: 2, score, good, ok, badOrMiss, roll, cleared }`

### Old Songs (songs.json)

- Record of dirname -> `{ title: string, charts: [{ difficulty, level }] }`

### New Songs (songs-new.json)

- Array of `{ tjaPath, audioPath, title, subtitle?, charts: [{ difficulty, level }] }`
- ~2813 songs, 88 have no subtitle, 141 have whitespace-only subtitle

### Output Storage (StorageNew)

- `{ version: 1, favoriteTjaPaths: string[], legacyResults: LegacyResult[] }`
- LegacyResult: `{ tjaPath, difficulty, ...result }`

## Key Functions

- `levenshtein(a, b)`: String distance for fuzzy matching
- `findClosestTitles(query)`: Find best song matches using levenshtein on title only
- `processData()`: Parse inputs and generate candidates
- `buildConvertedJson()`: Build output with tjaPath (not display title)

## Commands

```bash
npm run dev      # Start dev server
npm run check    # Type check (svelte-check)
npm run format   # Format code
```
