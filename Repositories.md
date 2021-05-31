## Location Repository
This repository hooks into the Geocodio API and is responsible for returning lat/long and a formatted address given a query by the end user. This could probably be optimized better to return better error messages, but for now it's fine (no distinction between a bad query and the max limit of 2500 requests hit for the day).

## Star Repository
This repository queries MongoDB for a list of stars that fall within a given range of right ascension, declination tuple. Said values were determined using the [python tooling.](https://github.com/joshrap67/StarSandwich/wiki/Tooling)