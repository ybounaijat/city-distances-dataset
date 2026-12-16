# City Distances Dataset

110 cities in 48 countries, and 65 city pairs with the straight-line (great-circle) distance between them, in kilometres and statute miles. Released by [DistanceChecker](https://distancechecker.com/) under CC BY 4.0.

**These are straight-line distances. They are not road distances, not routes, and not travel times.**

- Version 1.0, released 2026-12-10
- Dataset page: https://distancechecker.com/data/city-distances/
- Calculator: https://distancechecker.com/tools/distance-between-cities/ - the interactive version of the same calculation, city to city, straight-line distance plus an estimated travel time
- Licence: [CC BY 4.0](LICENSE)

## Files

| File | Rows | What it is |
|---|---|---|
| \`data/cities.csv\` | 110 | City name, ISO 3166-1 alpha-2 country code, country name, latitude, longitude |
| \`data/pairs.csv\` | 65 | Two cities with their coordinates, the great-circle distance in km, and the same distance in statute miles |
| \`data/meta.json\` | - | Machine-readable manifest: licence, attribution, method, counts, column descriptions, SHA-256 of each file |

The SHA-256 of both CSVs is recorded in \`meta.json\` and matches the files as published.

## Method

- **Coordinates:** city-centre latitude and longitude from the [GeoNames](https://www.geonames.org/) \`cities15000\` dataset, at 5 decimal places, WGS 84.
- **Distance:** Haversine great-circle distance on a sphere with the IUGG mean Earth radius, 6,371.0088 km, rounded to the nearest whole kilometre.
- **Miles:** \`straight_line_km / 1.609344\`, one decimal place.
- **Earth model:** a sphere. Against a WGS 84 ellipsoidal (Vincenty) computation at these distances the difference is within about 0.5%.
- **Verification:** every \`straight_line_km\` value was recomputed from the coordinates in the same files during the build. The largest difference was 0.499 km, which is the effect of rounding to whole kilometres.

## Limitations

Read these before using the data for anything that matters.

1. **Straight-line only.** No road, rail, sea or air distance is included, and none is implied.
2. **City-centre coordinates.** Two cities are measured centre to centre, which is not the same as measuring between the places a traveller actually starts and ends.
3. **65 pairs, 110 cities.** This is a sample, not a complete matrix. A pair that is not in \`pairs.csv\` can be computed from \`cities.csv\` with the method above.
4. **No routing, no travel time.** DistanceChecker does not currently produce road routes or journey durations. Its travel-time figures are an estimate, distance divided by an assumed average speed, and they are arithmetic rather than navigation data. Do not treat any time derived from these distances as a predicted journey duration.
5. **No elevation, no traffic, no seasonality.** None of it is in here.
6. **Rounding.** Kilometres are whole numbers, so a 0.5 km difference between two runs is rounding rather than error.

## Attribution and licence

The compilation and the computed distances are released under [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/).

The city coordinates come from **GeoNames** (\`cities15000\`), which is itself released under CC BY 4.0. The coordinates remain GeoNames' work and are redistributed here under the same licence with attribution; they are not relicensed.

Suggested attribution, as used in \`meta.json\`:

> DistanceChecker. City Distances Dataset, version 1.0 (2026-12-10). https://distancechecker.com/data/city-distances/ City coordinates from GeoNames (https://www.geonames.org/), CC BY 4.0.

If you redistribute the data, keep that sentence with it and keep this file.

## Citation

See \`CITATION.cff\`, or cite as above with the version and date.

## Corrections

If a coordinate or a distance is wrong, say so and it gets fixed and dated. The contact address is on the dataset page.
