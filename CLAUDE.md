# CLAUDE.md

Notes for Claude working on Joiner. What the project is, how changes ship, and the rules that came out of building it with John.

## What Joiner is

A MapLibre map that joins rows from CSV, JSON or GeoJSON files, Airtable views, Google Sheets, DataSF/Socrata datasets and other CSV links to polygon sets: SF districts, ZIPs, neighborhood sets, census tracts, H3 hexbins, Bay Area counties and ZIPs, Cultural Districts, election precincts and the districts made from them, and polygons the user uploads. Areas are colored by count, total, average or share, and rows with locations are drawn as features.

- Live at https://burritojustice.github.io/joiner/ (GitHub Pages, served from `main`). burritojustice is the primary home; civic-joy-fund/joiner runs its own copy and is updated from here once a change checks out, and other orgs may run customized copies.
- Plain HTML, CSS and JS. No build step, no modules, no npm dependencies in the page.
- Libraries come from CDNs, pinned to exact versions in `index.html`: MapLibre GL 5.16, PapaParse, h3-js 4.4.0, PMTiles 4.5.0 (Layers) and JoinKit.
- Basemap: the Protomaps `white` style with key `071e272e8d5e13b7` (allowed origin burritojustice.github.io; localhost works with any valid key). `SFBlocks.basemapKey()` picks another origin's key from sf-blocks' `region.json` (civic-joy-fund.github.io uses `6c8d7dd20c838f80`).
- Caching: `js/sfblocks.js` fetches `region.json` / `VERSION` with `cache: 'no-cache'` and other files with `?v=<version>`, so new sf-blocks data shows on the next load despite Pages' 10-minute cache.
- Data: boundaries and aliases come from burritojustice/sf-blocks, live from https://burritojustice.github.io/sf-blocks/ via `js/sfblocks.js` (same code as Block Party's inline `SFBlocks`), with the copies in `data/` and `region.json` as the fallback. `data/sf-blocks.json` stamps their version; refresh with `python3 scripts/copy_sf_blocks.py ../sf-blocks`. Change data in sf-blocks, not here.

## Files

| Path | What's in it |
| --- | --- |
| `index.html` | All the markup: top bar, sidebar cards, map, table drawer, toast, Load data dialog |
| `js/app.js` | The app. `CONFIG` at the top, then state `S` (map) and `T` (table) |
| `js/sources.js` | Reading files and links into `{ name, kind, headers, rows, geoms, geomFrom }`. Also finds geometry, reads CSVs in chunks, and handles Google Sheets, Socrata and snapshots |
| `js/airtable.js` | Airtable REST: loading tables and their linked records, the cached list of bases and tables (`catalog`), and the token (kept in sessionStorage) |
| `js/google-drive.js` | Copy of sf-blocks' `matcher/google-drive.js` (Google's picker, drive.file only). `loadDrive()` / `sheetRows()` in `app.js`; settings from sf-blocks `matcher/google.json` by origin. Test with a stand-in `window.GoogleDrive` |
| `js/layers.js` | The Layers menu (`CityLayers`): a Show \| Count pill per layer (`data-cl-show`, `data-cl-use`; Count ✓ when `S.src.fromLayer` is that layer, clicked again → `opts.stopCount` → `stopCounting()` in `app.js`; v60: rows open folded, `openRows` / `data-cl-open` (`styleToggle()`) shows `catsHTML()`, `rowMark()` the first colors; As `one` = the layer's color only; `idForUrl()` matches every non-PMTiles layer, and `boot()` waits for `CityLayers.ready` before `?url=` so a reload comes back counted), category chips (`catFields()`: a small layer's manifest `category` / `categories` / `colors`, a big layer's text fields from its `stats.json`; `cats()`, `shades()`, `pickCat()` with Block Party's only / all-but rule, `paintCats()` sets `match` colors and filters; v56: `cats().as` Shades / Colors / Shapes (`setStyle()`, `styleHTML()`; `PALETTES` bold / soft / dark, or the manifest's own `colors`), Shapes as SDF icons `cl-shape-<k>` in `cl-<id>-sym` (Block Party's `shapeImage`) and dashes as one line layer per pattern `cl-<id>-d1…d4` (data-driven `line-dasharray` throws while drawing in MapLibre 5.16 when it changes), `markHTML()` for chips and the key; the key lists values (`legendHTML()`, clicks in `wireKey()`, `keyOff` hides a layer from its box); v57: hovering a value fades the rest (`litValue()` / `unlit()`, opacity `case` per layer in `OPA`), the menu and key say "SF Layers"; `countFilter()` → `layerCountFilter()` in `app.js`, a table filter marked `fromLayer` with Map only these), sf-blocks' map layers from `data/layers/index.json` (built-in list until sf-blocks#50 is live) and `data/tiles/index.json`, drawn as `cl-<id>-fill|line|pt` under the rows, hover popup, map key rows via `legendHTML()`, `?layers=` and snapshots (`cityLayers`), **Use as data**: small layers through `loadLink(url, { name })`, big (PMTiles) ones through `loadLayerData(id)` in `app.js` (`?layerdata=`), which calls `CityLayers.readAll(id, onProgress)`: every tile at the layer's maxzoom across its bounds, decoded by `decodeMVT()` (points kept only in the tile they're in; others de-duplicated by `id` / `treeid` / `blklot`). PMTiles 4.5.0 for the big layers |
| `js/sfblocks.js` | Loads sf-blocks files live, falling back to the copies here (`SFBlocks.ready`, `.json(path)`, `.describe()`) |
| `js/vendor/joinkit.js` | Fallback copy of the pinned JoinKit commit, used when jsDelivr fails |
| `css/joiner.css` | Styles. Later versions append sections marked `/* vNN: … */`; a later rule can override an earlier one |
| `data/boundaries/`, `data/aliases.json`, `region.json` | Backup copies of sf-blocks' files (stamped in `data/sf-blocks.json`). Never fetched from DataSF at runtime |
| `reference/` | Public, city-published lists that go with layers (Cultural Districts contacts), one folder per list with a README |
| `CHANGELOG.md` | One section per version, newest first |

### Key functions in `js/app.js`

- `boot()`: loads the manifest, builds the tabs (Other is always last), starts the map, and reads the `?airtable=` and `?url=` links.
- `setLayer(id)`: switches the polygon set. For big files it shows progress toasts and calls `prepare()` first.
- `useSource(src)`: shows a loaded source. `loadFile`, `loadLink` and `loadAirtable` all end here, and then `autoMatch()` runs.
- `recompute()` chooses the key column (`pickKey`) and gets the join:
  - The join is cached in `joined`, keyed by `joinKey()`. Changing the statistic, classes or colors doesn't count again.
  - Files under 20,000 rows use JoinKit's `buildJoin` (`joinNow`). Bigger files use `buildJoinChunked` (`joinInChunks`) through `prepare()` / `refresh()`, with a progress bar.
- `classify()` turns values into classes: `JoinKit.classBreaks` (natural breaks, equal width or quantiles, with optional log). `recolor()` re-classes without recounting.
- Population density: a set with `choropleth` in its manifest entry (sf-blocks) is colored by that field on its own (`densityMeta`, `densityActive`, `densityOn`, `S.densityPref`), in the set's `choropleth.breaks` (`fixedClasses`; quantiles without them), with a palette from `SEQ_PALETTES` (`densityPal`, `S.densityPal` / `S.densityFlip`, the menu under its legend: `densityControlsHTML`) and no area labels; `censusTip` adds people, homes and density to the hover. The Density button (`#density-toggle`) overrides. It turns off by itself once loaded data matches the set.
- Uploaded polygon sets: `nameProps()` ranks the fields that could name areas, `uploadedFC()` builds the set from the raw features by one of them (joining pieces that share a name), `useUploadedName()` / `renderUploadName()` drive "Name areas by".
- `normalizerFor(meta)` builds the forgiving name matcher (`JoinKit.makeLooseNormalizer`). `delimFor(col)` detects columns that list several areas in one cell. `areasOfRow(i)` gives every area a row is in.
- `loadHex()` builds the H3 grid. Auto resolution, switch zooms and short codes come from `JoinKit.hex`. Names come from `hexNameSet()`: neighborhoods, or counties from level 7 down.
- A file's one color (v58): `S.rowStyle.color` ('' = Auto) from `SWATCHES` (`#row-swatches`); `rowColorNow()` gives Auto as the palette's `rows` color or the first of `AUTO_ORDER` with `colorGap()` over 150 (then 90) from every color in `CityLayers.colorsOn()`; SF Layers' `changed` re-applies it.
- Units (v59): a layer's `units` from the sf-blocks manifest (`{ elev_m: 'm' }`) goes on `src.units` when it's counted; `JoinerUnits` (`pref` ft / m, localStorage `joiner.units`, `show(v, u)`, `label(k, u)`) formats those columns in the table (`showIn`, `unitOf`), the row popup and the SF Layers hover; the switch is `data-cl-unit` in the menu's foot.
- Lines from a file: `slimLine(g)` sets `_slim` on rows that aren't one street-sized LineString (under 1 km); `lineWS()` draws those about 3 px and `hlLineW()` gives them a slim hover highlight, while street-sized lines keep `lineW()` / `hlW()` (v57).
- Key (v60): at most 300 px wide; `legendOf()` names what's counted above the statistic.
- SF Layers in the key (v63): `legendHTML()` in `layers.js` folds to one line (`keyPref.fold`, header `data-cl-kfold`, color dots) or lists one row per layer (checkbox, `keyStrip()`, name, count, `data-cl-kopen` arrow); open layers (`keyPref.open`) show their "by" choice and values, "Fold all" is `data-cl-kfoldall`. A filtered layer keeps its "only … · show all" line while closed. Saved in localStorage `joiner.clkey` / `joiner.clkeyopen`; the default is the list.
- Water layers (v61): an sf-blocks layer with `draw: 'water'` (Water in 1850–52) is one fill in the basemap's water color (`waterColor()`), no outline, Count or categories; `placeWater()` puts it before `bounds-glow` while areas draw over the basemap (`opts.waterBefore` from `app.js`), else just after the basemap's last water fill, and runs again from `applyAreaOrder()` and `applyAreasVisible()`. v69: the menu's Historic section (`hist()` in `render`: ids starting `shoreline` / `chart_` / `fire_`, or a `year` before 1950) comes after City and Big layers. v62: a water layer whose manifest lists several `categories` (surveys) shows one at a time: `waterPick` / `waterYear()`, pill `waterPillHTML()` (`data-cl-wyear`), filtered in `paintCats()`.
- Table: `tableRowIdx()` → `searchAndFilter()` → `renderTable()`. **Map only these** sets `S.mapMask`, and `maskJoin()` narrows the join to those rows.

## How a change ships

Each version is one PR on its own branch:

1. Branch from an up-to-date `main`, named `vNN-short-name`. If the previous PR isn't merged yet, branch from its branch, but still open the PR against `main` and say "Includes #NN". Never target another PR's branch: two stacked PRs were merged into their parent branches after those had gone to `main`, and never reached it.
2. Bump `_BUILD_VERSION` at the top of `js/app.js`.
3. Add a `## vNN` section at the top of `CHANGELOG.md`: what changed, in plain words, for John rather than for a developer.
4. Commit, ending the message with the attribution lines from the session's system reminder.
5. Push with `git push -u origin <branch>`, then open the PR. `gh pr create` doesn't work here because GraphQL is blocked, so use the REST API: `gh api repos/burritojustice/joiner/pulls -f title=… -f head=… -f base=main -f body=…`. The body is the changelog section, how it was tested, and the attribution footer.
6. John merges. A GitHub Action tags each version on `main`.

If the stop hook says a branch is "unpushed" right after a push, it's because the local fetch refspec doesn't track that branch. Fix it with `git config --add remote.origin.fetch '+refs/heads/*:refs/remotes/origin/*'`, then `git fetch`.

## JoinKit

The join logic lives in [burritojustice/maplibre](https://github.com/burritojustice/maplibre/tree/main/joinkit) as `joinkit/joinkit.js`, and Selecter uses it too.

- It's pure functions with no dependencies. The `JoinKit.hex.*` helpers take the h3-js module as their first argument.
- Tests: `node --test test/*.test.js` in `joinkit/`. The hexbin test needs `h3-js` on `NODE_PATH`; there's a copy under the scratchpad `cdn/` folder.
- Joiner pins one commit in `index.html`, keeps the same commit in `js/vendor/joinkit.js`, and loads the vendor copy if the CDN fails.
- To update:
  1. Merge the JoinKit PR.
  2. Change the sha in `index.html`.
  3. Refresh the vendor copy: `git -C ../maplibre show <sha>:joinkit/joinkit.js > js/vendor/joinkit.js`.
- New JoinKit functions are additions; existing ones keep Selecter parity (`test/parity.test.js`).

## Boundary layers

- Layers are built in sf-blocks: add one to its `data/boundaries/sources.json`, run `python3 scripts/get_layers.py <id>` there (`--file <id>=<path>` for a local export), open a PR in sf-blocks, then copy the files here with `scripts/copy_sf_blocks.py` once it's merged. The fields below are set in `sources.json`.
- `tab` decides where the layer shows. Layers that share a tab name become a menu; `"tab": "Other"` puts it in the Other menu, which always ends with **Upload polygons (GeoJSON)…**.
- `regional: true`: the map zooms out to the whole layer, and the layer's bbox doesn't count toward the SF home view.
- `dissolve: { from, by }` builds districts from precincts (US House, State Senate, Assembly, BART). sf-blocks' `get_layers.py` carries a port of JoinKit's `dissolve`. The source layer must come earlier in `sources.json`.
- Sources:
  - The Bay Area counties came from a California county boundaries file (the nine counties, simplified to about 20 m), not DataSF `wamw-vt4s`.
  - The Bay Area ZIPs came from the DataSF CSV export (simplified to about 10 m).
  - The precincts came from DataSF `d6x4-hefw`.
  - The Cultural Districts came from a DataSF export of `5xmc-5bjj` (2026-10-25). Their `match` uses `stripSuffix` (drops "Cultural District"). Aliases ("Calle 24", "SoMa Pilipinas", …) are in sf-blocks' `data/aliases.json` under the layer id; any layer can have them there.

## Rules John has set

- **Data notes:** what we learn about a file format's, data source's or service's quirks goes in `DATA-NOTES.md` (numbered, each item saying what we do about it), in the same PR as the fix. City data quirks go in sf-blocks' DATA-NOTES files instead.
- **Creek fix on every map:** hide Protomaps `water_stream`, and filter "Creek" and "Arroyo" names out of `water_river` and waterway labels.
- **Tokens never go in the URL.** The Airtable token stays in sessionStorage for the tab. `?airtable=` carries the view link only.
- **No contact fields:** don't request email, phone, mailing address, attachments or users from Airtable unless the user adds them back.
- **No PII in commits, PRs, outputs or geo tables.** For test files from John that have names, emails or phones (like the SF Planning notification list), make a reduced copy in the scratchpad and never commit it.
- **Public contact lists go in `reference/`,** not Airtable, so orgs without Airtable can use them: contacts the city or the organization publishes (Cultural Districts, SF Planning's neighborhood group list). Each row has `source_url` and `checked`. Private contacts never go in the repo.
- Keep `name` as a primary identifier in Airtable tables.
- Push the branch **and** open the PR.
- UI words:
  - "Count" (not "Number of rows"), "H3 hexbins", "Map only these".
  - Say what happened in plain language.
  - Toasts for anything slow, with a progress bar when there's a count to show.

## Testing

Tests are headless Playwright scripts run from the scratchpad, not committed. The pattern:

- Serve the repo on `http://localhost:8766` with a small Node server.
- Route CDN library URLs to local copies: MapLibre, PapaParse and h3-js under the scratchpad `cdn/` folder, and JoinKit from `../maplibre/joinkit/joinkit.js`.
- Serve the Protomaps style from a saved `white-style.json`, with tiles returning 204.
- Mock outside services with `page.route`: Airtable (`api.airtable.com`, including the CORS preflight), Google Sheets (`docs.google.com`) and DataSF (`data.sf.gov`).
- Read state through `window.Joiner` (`state`, `table`, `map`, `version`), and take screenshots of the panels you changed.
- Launch Chromium with `--use-gl=swiftshader`. Timings that include drawing are slow there, so time JS work inside the page (`performance.now()`), or profile it with CDP `Profiler`.
- Useful generated files:
  - a 367k-row lat/lon CSV, for big-file progress;
  - a 12k-row California points CSV, for hexbins and filters;
  - a 1,500-point US CSV, for scope beyond SF;
  - `schools-test2.geojson`, a small points file.

The session's network goes through an allowlist. Domains John adds take effect in a new session. The list has included `data.sf.gov`, `api.protomaps.com`, `protomaps.github.io`, `cdn.jsdelivr.net`, `unpkg.com`, Google Fonts, census and California GIS sites, and `docs.google.com` with `googleusercontent.com`. If a site is still refused, mock it or ask John to export the file into a folder linked to the session.

## Related projects

- **Selecter:** `burritojustice/maplibre/selecter`, the GeoJSON viewer whose point and outline styles Joiner borrowed.
- **sf-blocks:** `burritojustice/sf-blocks`, the main copy of SF's boundaries, aliases, layers and streets. Changes to data go there first.
- **Block Party:** `burritojustice/block-party`, the CNN street-segment lookup. Its data feeds the Airtable "Block Party 2026 geo" and "2025 geo" tables (base `appzHWTq3Hzmr12vY`).
- Planned: joining by lists of CNNs (street segments), the same way cells listing several neighborhoods work now.
