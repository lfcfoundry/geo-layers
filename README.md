# geo-layers

Map layers and numbers for the United States: all 50 states, Washington DC and the five territories, as LFCP-geo files a browser reads piece by piece.

## What is here

- `.lfcg` files are maps: states, counties, cities and towns, ZIP code areas, tracts, block groups, congressional and state districts, school districts, metro areas, voting districts, urban areas, tribal areas, main roads, rivers, lakes and all water in `us-water/`.
- `.lfcp` files are numbers that fit one of the maps, or points: income, rent, age and more (`us-survey-`, `us-living-`), jobs and pay (`us-jobs-`), urban or rural (`us-urban-`), presidential votes by county 2000 to 2024 (`us-votes-`), people by year, commuting, census blocks as dots, and hexagons.
- The census blocks of every state and territory are in [geo-blocks](https://github.com/lfcfoundry/geo-blocks).
- `maps.json` lists every file with its exact size.
- `sources.json` says for every file which data it was made from, with links, what was done to it, and its SHA-256 checksum.
- `join/us-codes.json` lists old Census codes and what replaced them.

## Good to know

- Voting districts are those of the 2020 Census redistricting files. Those files hold no voting districts for Oregon, California and Hawaii. California and Hawaii are drawn with the lines of 2010 from TIGER/Line 2012 instead. Oregon is a file of its own, `us-voting-districts-oregon-10m.lfcg`, with the lines of 2018, because it is not from the Census and has its own license (see below).
- 2020 people counts below the level of a whole state carry small random changes the Census makes to protect people. Homes are exact. The larger the area, the smaller the share of the change.
- Survey numbers (`us-survey-`, `us-living-`) are estimates from answers collected over five years, 2020 to 2024, not a count of one day. Each comes with its 90 percent margin of error in a column ending in `_MOE`. When two places differ by less than their margins, the difference may be chance.
- Hexagons of one size are not all equally large. To show people per area, divide by the `KM2` column.
- Most outlines are the Census's simplified ones, made for drawing. For the size of a place use the `ALAND` and `AWATER` columns, not the outline.
- Territories do not vote for president, so they are blank in the votes. Alaska is one piece, because it does not count votes by county-like area.
- The survey numbers of Guam, the US Virgin Islands, American Samoa and the Northern Mariana Islands come from the 2020 Island Areas Census, with money in 2019 dollars.
- The area maps and the water files were packed tighter on 2026.12.24: 398 MB in all, was 440 MB, with the same outlines and numbers. They need the LFCP-geo reader of 2026.12.24.1924 or later; an older reader stops with "damaged part".
- The dots, the hexagons and the commuting files were packed tighter on 2026.12.25: 129 MB in all, was 174 MB, with the same values. They need the LFCP-geo reader of 2026.12.25.0110 or later; an older reader stops with "not a point layer" or "not a links file". Places come in another order than before, so match them by their code.
- The file layout is still a trial and can change.

## Sources and their terms

Each file keeps the terms of its own source. No single license covers this repository.

- US Census Bureau: 2020 Census, Island Areas Census, TIGER/Line and cartographic boundary files, American Community Survey, County Business Patterns, Population Estimates and LEHD LODES 8. Public domain. The Census Bureau does not endorse this work.
- Votes: MIT Election Data and Science Lab, County Presidential Election Returns 2000-2024 (CC0). In `us-votes-counties.lfcp`, 1,108 county results come from the results tables in English Wikipedia's articles on each state's presidential elections, where MIT's did not add up to the official state total. Wikipedia's text is under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), and these figures are credited to its contributors, not covered by MIT's CC0. State totals were checked against the Federal Election Commission.
- Oregon voting districts (`us-voting-districts-oregon-10m.lfcg`): lines of November 2018 collected from county election offices by Kevin Rancik and Steve Gerontakis, checked by the [Metric Geometry and Gerrymandering Group](https://github.com/mggg-states/OR-shapefiles) (MGGG). This file is under the [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/): credit MGGG, and share what you build from this map data under the same license. People and homes are from the 2020 Census. The other files are not covered by this license.
- Rivers, lakes and disputed areas: Natural Earth, public domain.
- Hexagons use the H3 grid by Uber (Apache 2.0).
- New on 2026.12.25: `us-elevation.lfcp` (heights), `us-people-dots.lfcp` (ready-made dots) and `us-people-grid.lfcp` (people per cell, for heat maps). They are read by `geo-grid.js`, not by the outline reader.
- Changed on 2026.12.25: in `us-people-dots.lfcp` every dot now stands at random inside its own census block, off water and land without homes. It and `us-people-grid.lfcp` leave out people in prisons, juvenile centers and military quarters (2,398,753). Same format, same reader.
- New on 2026.12.25: water in layers. `us-water-country.lfcg` holds the largest waters for a map of the whole country; `us-water-large.lfcg` is for a state or region; `us-water-ways/` (rivers, canals, bays, lakes) and `us-water-ponds/` (small ponds without a name) are for a close look, one file a state, 74 MB in all. Shores in those two folders lie within 10 meters of the Census ones, and 414 tiny waters are left out. American Samoa and the Northern Mariana Islands have no ponds file. `us-water/` still holds every point. The files in the two new folders need an LFCP-geo reader that knows stepped files; an older reader stops with "not an LFCP format 4 file".
- New on 2026.12.25: `us-water-border.lfcg`, thin strips to draw in the water color above the land, so no land shows in the middle of border rivers.
- Precision in the name, new on 2026.12.25: `-10m` means the outlines are at most 10 meters from the full-detail file they were made from (9.1 at most, measured); good down to about 4.5 meters a screen dot. `-2m` on `us-elevation-2m.lfcp` means heights are at most 2 meters off. Apart from those heights, every number is unchanged. Files without a mark are exact, or were simplified before and moved at most 9 meters in the newest packing.
- New on 2026.12.25: the area maps and the close-up water were packed again: 171 MB in all, was 243 MB. They need the LFCP-geo reader of country map 2026.12.25.2205 or later; an older reader refuses them. `us-elevation-2m.lfcp` (33 MB, `us-elevation.lfcp` is 55 MB) needs the newer `geo-grid.js`; `us-elevation.lfcp` stays until no page reads it.
- New on 2026.12.26: 41 number tables (income, rent, jobs and more by year) were packed again: 69 MB in all, was 80 MB, with every number the same. They need the LFCP-geo reader of country map 2026.12.26.0012 or later; an older reader refuses them.
- New on 2026.12.26: `us-people-grid.lfcp` is 5 MB, was 16 MB, with every count the same. It needs the `geo-grid.js` of country map 2026.12.25.2309 or later; an older one refuses it.
