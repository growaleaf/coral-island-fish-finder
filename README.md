# Coral Island: Fish Finder & Sell Price Reference

Static page. A "catchable now" filter (season, weather, time, location) shows matches sorted by sell price, so you can decide in a few seconds whether to cast here. A full sortable, searchable table of all 69 fish sits below it.

## Data

Parsed from `../source_bloxodes.html` (bloxodes.com, "All 69 Fish and How to Catch Them in Coral Island", https://bloxodes.com/wiki/coral-island/fish, fetched 2026-12-02; page itself says "Updated on November 18, 2026") via `../parse.py` into `../parsed.json`, then embedded in `data.js` by `../gen_data_js.py`.

69 fish parsed, 0 anomalies, no duplicate names or catalog numbers. Time and weather fields are kept as the literal source strings, including some location-conditional compound values (e.g. "Surface: Evening • Night • Mine: All Day") and one casing inconsistency in the source itself ("All day" vs "All Day", both treated as always-catchable by the filter, case-insensitively).

## Files

- `index.html` — the page
- `data.js` — the 69 fish's season/weather/time/location/rarity/sell-price/museum data (also usable from Node via `module.exports`)
- `test.js` — known-answer tests, run with `node test.js`

## Caveat

Single source, base sell price only. Actual in-game sell price can vary with the fish's quality and size. Verify in-game.
