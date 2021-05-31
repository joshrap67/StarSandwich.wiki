MongoDB is a NoSQL database. Each database has collections, and in those collections are documents. There is only one collection for Star Sandwich: "stars". There was really no need to have a separate collection for constellations since there are only 88 of them, I just hard coded a map of abbreviations to names in one of the data transformation classes.

A basic repository pattern is used. Services perform business logic on the data the repository fetches from the database. There are two repositories:

## Location Repository
This repository hooks into the Geocodio API and is responsible for returning lat/long and a formatted address given a query by the end user. This could probably be optimized better to return better error messages, but for now it's fine (no distinction between a bad query and the max limit of 2500 requests hit for the day).

## Star Repository
This repository queries MongoDB for a list of stars that fall within a given range of right ascension, declination tuple. Said values were determined using the tooling discussed elsewhere in this Wiki.

There are currently only two services worth mentioning.
## Star Service
The star service must first convert a latitude and longitude to two sets of right ascension and declination. For the above RA and dec, the declination is simply the observer's latitude. The right ascension is obtained by determining the mean sidereal time at Greenwich, and then adding the longitude. For below the observer, the latitude is simply the inverse of the observer's latitude. For the right ascension, the [antipode](https://en.wikipedia.org/wiki/Antipodes) longitude is found and then similarly added to the mean sidereal time at Greenwich.

If for some reason the repository returns an empty list of star candidates, the service will return null for that star.

## Optimal Star Service
This service uses a simple algorithm to determine what star to pick since the star repository often will return a multitude of stars in a given region. First the stars are sorted according to how close they are to the right ascension, declination of the zenith/nadir (closer the star, the higher the index). Each star then starts off with a score at its index in the list. More points are awarded for the star such as whether it is a binary system, or whether it is visible to the naked eye. The star with the highest score is selected. Note that any named star (only about 147 out of 100,000 stars) is going to automatically be picked.