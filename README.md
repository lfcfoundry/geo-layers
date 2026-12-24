# geo-layers

Map layers and numbers for the United States: all 50 states, Washington DC and the five territories, as LFCP-geo files a browser reads piece by piece.

## What is here

- `.lfcg` files are maps: states, counties, cities and towns, ZIP code areas, tracts, block groups, congressional and state districts, school districts, metro areas, voting districts, urban areas, tribal areas, main roads, rivers, lakes and all water in `us-water/`.
- `.lfcp` files are numbers that fit one of the maps, or points: income, rent, age and more (`us-survey-`, `us-living-`), jobs and pay (`us-jobs-`), urban or rural (`us-urban-`), presidential votes by county 2000 to 2024 (`us-votes-`), people by year, commuting, census blocks as dots, and hexagons.
- `us-blocks/` holds the census blocks of Texas and Pennsylvania. All other states and territories are in [geo-blocks](https://github.com/lfcfoundry/geo-blocks).
- `maps.json` lists every file with its exact size.
- `join/us-codes.json` lists old Census codes and what replaced them.

## Good to know

- Oregon has no voting districts here, and the lines of California and Hawaii are from 2010. The Census has none newer.
- Territories do not vote for president, so they are blank in the votes. Alaska is one piece, because it does not count votes by county-like area.
- The survey numbers of Guam, the US Virgin Islands, American Samoa and the Northern Mariana Islands come from the 2020 Island Areas Census, with money in 2019 dollars.
- The file layout is still a trial and can change.

## Sources

- US Census Bureau: 2020 Census, Island Areas Census, TIGER/Line and cartographic boundary files, American Community Survey, County Business Patterns, Population Estimates and LEHD LODES 8. Public domain. The Census Bureau does not endorse this work.
- Votes: MIT Election Data and Science Lab, County Presidential Election Returns 2000-2024 (CC0). 1,108 county results come from the results tables on Wikipedia, where MIT's did not add up to the official state total. State totals were checked against the Federal Election Commission.
- Rivers, lakes and disputed areas: Natural Earth, public domain.
- Hexagons use the H3 grid by Uber (Apache 2.0).
