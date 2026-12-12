# Cutline

[![On GitHub's Eye View](https://img.shields.io/badge/on-GitHub's_Eye_View-39d0ff)](https://johnnythetank.github.io/githubs-eye-view/#layers=virginia-forest-clearing)

**Forest clearing in Virginia, mapped from free satellite pictures, with a published error rate.**

Live map: https://acpatrick.github.io/cutline/

Cutline checks every 2 km square of Virginia in each new Sentinel-2 satellite picture (about every 5 days) and marks woods that turned to bare ground and stayed that way. Each clearing gets an outline, a date range, its size, and flags when it comes close to a mapped stream or sits on a conservation easement or other protected land.

About 98% of the acres marked "Cleared" are real clearings, and the map finds about 3 in 4 acres of all clearing. Both numbers come from checking random spots across the state by eye. How it works, how it was checked and where it falls short: https://acpatrick.github.io/cutline/methods.html

## What's here

This repository holds the published site, updated as new pictures come in:

- `index.html`: the map, with search by town, ZIP or address
- `county/`: a page for each county and city
- `largest.html`, `easements.html`, `trees-cut-near-me.html`, `methods.html`
- `finds.csv` and `finds.geojson`: every clearing, for spreadsheets and GIS
- `feed.xml`: an RSS feed of map updates

## Using the data

The findings (outlines, dates, acres, tiers and flags) are free to reuse under CC BY 4.0. Please credit **"Cutline (acpatrick.github.io/cutline)"** and link back so others can find the error rate. Road and stream names stay under OpenStreetMap's ODbL, and the pictures under Copernicus and USDA terms: see `DATA-LICENSE.txt`.

Spot a mistake? [Open an issue](https://github.com/acpatrick/cutline/issues). Questions, press or partnerships: perilune.gps@gmail.com

Cutline is a Perilune project, alongside [Heliograph](https://acpatrick.github.io/heliograph/), which tells you whether RTK GPS will work today.
