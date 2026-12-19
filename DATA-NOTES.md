# Joiner: what we've learned about its data and services

Quirks of the files, links and services Joiner reads, and what we do about each. Boundaries and city layers are built in sf-blocks, so their quirks are noted there: [streets and areas](https://github.com/burritojustice/sf-blocks/blob/main/data/DATA-NOTES.md), [map layers](https://github.com/burritojustice/sf-blocks/blob/main/data/tiles/DATA-NOTES.md) and [the Assessor's roll](https://github.com/burritojustice/sf-blocks/blob/main/data/assessor/DATA-NOTES.md). Code gotchas stay in CLAUDE.md. Add to this when something surprises you.

## Area names

1. **People write area names many ways**: "Calle 24" for the Latino Cultural District, district numbers with or without "District". Matching is loose (`normalizerFor()`), Cultural Districts drop "Cultural District" (`stripSuffix`), and other names come from sf-blocks' `aliases.json`.
2. **One cell can list several areas** ("Mission; Bernal Heights"). `delimFor()` finds the separator, and a row counts in each area it names.
3. **Leading zeros matter.** Assessor block numbers like "0001" must stay text to match. They do: a CSV of all 5,405 blocks matched every one (2026-12-17).

## Boundary sets

4. **Some sets aren't from DataSF's own copy.** Bay Area counties are from a California county boundaries file, simplified to about 20 m; Bay Area ZIPs from DataSF's CSV export, simplified to about 10 m; precincts from `d6x4-hefw`, with districts made by dissolving them.
5. **Uploaded polygon files rarely say which field names an area.** `nameProps()` ranks the candidates, and the user can pick another under "Name areas by". Pieces with the same name are joined into one area.

## Files and links

6. **Big CSVs freeze the page if read at once.** Files over 20,000 rows are read and joined in chunks, with a progress bar.
7. **Lines in files come in two kinds**: street-sized lines (under 1 km, one LineString) and everything else (routes, outlines). They're drawn at different widths (`slimLine()`).

## Services

8. **Airtable:** the token stays in sessionStorage, never in a link (`?airtable=` carries the view only). Contact fields (email, phone, address, attachments, users) are skipped unless the user adds them back.
9. **Google Drive** works through the picker with the `drive.file` scope only, configured per origin from sf-blocks' `matcher/google.json`.
10. **The basemap key is tied to an origin** (burritojustice.github.io; civic-joy-fund.github.io has its own, from `region.json`).
11. **GitHub Pages caches for 10 minutes.** sf-blocks files are fetched with `?v=<version>`.
12. **This sandbox can't reach DataSF, Airtable or Google**, so tests mock them with `page.route`.
